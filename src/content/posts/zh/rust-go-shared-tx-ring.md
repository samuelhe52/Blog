---
title: "减少 Concord 中 Tailscale 集成的唤醒次数"
description: "在少量 Tailscale 流量下，Concord 的唤醒次数是 mihomo 的两倍多。我查了查原因，并改进了 Rust 向 Go 交接数据包的方式。"
date: 2026-12-30
lang: "zh-CN"
translationSlug: "rust-go-shared-tx-ring"
author: "konakona"
---

> **本文由 AI 翻译。**

[Concord](https://github.com/concord-net/concord) 是一个用 Rust 编写的代理核心，目标是成为 mihomo 和 sing-box 更快、更轻量的替代品。它还内嵌了 Tailscale 的 Go 网络栈，可以直接访问 tailnet 里的设备。

FlClash 是同一作者开发的客户端。我在把它移植到 iOS 时发现，只要有活跃的 Tailscale 连接，Concord 的唤醒次数就远高于我的预期。这篇文章会讲这些唤醒从哪里来，以及我在[自己的 fork](https://github.com/samuelhe52/concord) 里是怎么减少它们的。测量数据也写在了[提给上游的 issue](https://github.com/concord-net/concord/issues/56) 里。

<link rel="stylesheet" href="/lab/tx-ring.css">

## 与 mihomo 和原生 Tailscale 对比

mihomo 也集成了 Tailscale，所以我拿它和 Concord 做了对比，另外还加了一个小客户端：它直接使用 Tailscale 官方的 Go 库 `tsnet`，不带任何代理核心。每个客户端每隔 25 ms 向另一台设备发送 4 KiB 数据，再等对方原样发回来。也就是每秒 40 次请求，负载很轻，和交互式 SSH 会话差不多。

下面是在 Mac（M5 Pro）上测得的各客户端进程的中断唤醒次数：

| 客户端 | 每秒唤醒次数 |
|---|---:|
| Tailscale `tsnet` | 1,054 |
| mihomo | 1,106 |
| Concord | 2,629 |

Concord 平均每次请求要唤醒约 66 次，**接近另外两者的 2.5 倍**。它每次请求消耗的 CPU 时间和 mihomo 差不多，所以只测吞吐和 CPU 是看不出这个问题的。但频繁唤醒会让处理器难以保持空闲，这在手机上就有影响了。

## 为什么 Concord 唤醒得这么频繁

mihomo 和 `tsnet` 都完全用 Go 编写。而在 Concord 里，代理部分是 Rust，只有 Tailscale 部分是 Go，所以每个发出去的包都要从 Rust 交到 Go 手里。原来的做法是，Rust 把包攒成一批，每批调用一次 Go 导出的函数 `cts_send`，由 Go 把包复制到自己的队列里再返回。

调用本身很短，但它会**给 Go 运行时留下一些后续工作**。线程要运行 Go 代码，必须先拿到一个 P，可以把它理解为 Go 调度器发放的许可证。Rust 线程调用 Go 时会拿到一个 P；调用返回后，调度器不会马上把它收回，因为这个线程可能很快又要调用 Go。

负责回收的是 Go 运行时里的监控线程 `sysmon`。如果没有别的任务在等这个 P，`sysmon` 会先放着它 10 ms 不管。在此期间它不能进入深度睡眠，只能反复短暂 sleep，醒来再检查一次。每次 sleep 从 20 µs 开始，连续约 50 次检查都无事可做之后，时长才开始翻倍。按源码推算，这 10 ms 里要 sleep 将近 60 次。等下一个请求到来，这个过程又会重来一遍。

为了验证这一点，我在 Go 运行时里加了计数器，并做了一个原型：Rust 不再调用 `cts_send`，而是通过 socketpair 通知 Go。

<figure class="tx tx-bars">
  <figcaption>改用原型前后，平均每次请求的次数 <small>iOS 模拟器，每秒 40 次请求</small></figcaption>
  <dl>
    <div>
      <dt><code>sysmon</code> sleep</dt>
      <dd><span>原来</span><div class="tx-track"><i style="--w:87.0%"></i><b>60.89</b></div></dd>
      <dd class="tx-after"><span>改后</span><div class="tx-track"><i style="--w:24.3%"></i><b>16.98</b><span class="tx-saved" style="--d:62.7%"><span>−43.9</span></span></div></dd>
    </div>
    <div>
      <dt>整个进程的中断唤醒</dt>
      <dd><span>原来</span><div class="tx-track"><i style="--w:94.3%"></i><b>66.01</b></div></dd>
      <dd class="tx-after"><span>改后</span><div class="tx-track"><i style="--w:31.5%"></i><b>22.06</b><span class="tx-saved" style="--d:62.8%"><span>−44.0</span></span></div></dd>
    </div>
  </dl>
</figure>

平均每次请求中，`sysmon` 的 sleep 从约 61 次降到了 17 次，整个进程的唤醒次数也减少了同样多，都是 44 次左右。

不过，这还不是全部原因。Concord 用的是 SagerNet 维护的 Tailscale fork，而我基于这个 fork 写了一个纯 Go 客户端，每秒同样会唤醒 2,725 次。可能 fork 本身的改动或构建选项也有影响，这一点我还没有查清。但这个原型至少说明，只要不必每批包都调用一次 Go，Concord 就能避免大部分唤醒。

## 用共享队列发送数据包

对于从 Tailscale 收到的包，Concord 原本就有一个放在共享内存里的队列，由 Go 写、Rust 读。我给发送方向也加了一个。

这是一个有 8 个 slot 的 ring buffer，放在由 C 分配的内存里，两边都能直接访问，每个 slot 存放一批包。Rust 先把包的内容和长度写进 slot，再把 `tail` 加一，这批包就算发布了。Go 读取 `tail` 之前的 slot，每读完一个就把 `head` 加一。

<figure class="tx tx-ring">
  <figcaption>ring buffer 的四个状态 <small>外圈是 slot 编号，slot 里是它存放的批次编号。</small></figcaption>
  <fieldset class="tx-tabs"><legend class="sr-only">步骤</legend>
    <input class="t1" type="radio" id="tx-ring-1" name="tx-ring" checked><label for="tx-ring-1">写入</label>
    <input class="t2" type="radio" id="tx-ring-2" name="tx-ring"><label for="tx-ring-2">发布</label>
    <input class="t3" type="radio" id="tx-ring-3" name="tx-ring"><label for="tx-ring-3">读完</label>
    <input class="t4" type="radio" id="tx-ring-4" name="tx-ring"><label for="tx-ring-4">写满</label>
  </fieldset>
  <div class="tx-ring-body">
    <svg viewBox="-142 -142 328 282" aria-hidden="true">
      <path class="slot r1 r2 r3 r4" d="M-41.2 -104.1A112 112 0 0 1 41.2 -104.1L22.7 -59.8A64 64 0 0 0 -22.7 -59.8Z" transform="rotate(0)"/><text class="index" x="0.0" y="-124.0">0</text><text class="batch s1 s2 s3 s4" x="0.0" y="-88.0">8</text>
      <path class="slot w1 r2 r3 r4" d="M-41.2 -104.1A112 112 0 0 1 41.2 -104.1L22.7 -59.8A64 64 0 0 0 -22.7 -59.8Z" transform="rotate(45)"/><text class="index" x="87.7" y="-87.7">1</text><text class="batch s1 s2 s3 s4" x="62.2" y="-62.2">9</text>
      <path class="slot r4" d="M-41.2 -104.1A112 112 0 0 1 41.2 -104.1L22.7 -59.8A64 64 0 0 0 -22.7 -59.8Z" transform="rotate(90)"/><text class="index" x="124.0" y="0.0">2</text><text class="batch s4" x="88.0" y="0.0">10</text>
      <path class="slot r4" d="M-41.2 -104.1A112 112 0 0 1 41.2 -104.1L22.7 -59.8A64 64 0 0 0 -22.7 -59.8Z" transform="rotate(135)"/><text class="index" x="87.7" y="87.7">3</text><text class="batch s4" x="62.2" y="62.2">11</text>
      <path class="slot r4" d="M-41.2 -104.1A112 112 0 0 1 41.2 -104.1L22.7 -59.8A64 64 0 0 0 -22.7 -59.8Z" transform="rotate(180)"/><text class="index" x="0.0" y="124.0">4</text><text class="batch s4" x="0.0" y="88.0">12</text>
      <path class="slot r4" d="M-41.2 -104.1A112 112 0 0 1 41.2 -104.1L22.7 -59.8A64 64 0 0 0 -22.7 -59.8Z" transform="rotate(225)"/><text class="index" x="-87.7" y="87.7">5</text><text class="batch s4" x="-62.2" y="62.2">13</text>
      <path class="slot r1 r2 r4" d="M-41.2 -104.1A112 112 0 0 1 41.2 -104.1L22.7 -59.8A64 64 0 0 0 -22.7 -59.8Z" transform="rotate(270)"/><text class="index" x="-124.0" y="0.0">6</text><text class="batch s1 s2" x="-88.0" y="0.0">6</text><text class="batch s4" x="-88.0" y="0.0">14</text>
      <path class="slot r1 r2 r3 r4" d="M-41.2 -104.1A112 112 0 0 1 41.2 -104.1L22.7 -59.8A64 64 0 0 0 -22.7 -59.8Z" transform="rotate(315)"/><text class="index" x="-87.7" y="-87.7">7</text><text class="batch s1 s2 s3 s4" x="-62.2" y="-62.2">7</text>
      <g class="tx-hand tx-tail"><path d="M0 -134l-7 -12h14z"/><text x="0" y="-167">tail</text></g>
      <g class="tx-hand tx-head"><path d="M0 -58l-7 12h14z"/><text x="0" y="-25">head</text></g>
    </svg>
    <div class="tx-panes">
      <div class="p1"><p>Rust 正在把第 9 批写进 1 号 slot。Go 还看不到它，但可以读第 6、7、8 批。</p><p class="sum"><code>tail − head</code> = 9 − 6 = 3，还有 3 批待读</p></div>
      <div class="p2"><p>Rust 把 <code>tail</code> 加一，第 9 批就发布了，Go 现在也能读到它。</p><p class="sum"><code>tail − head</code> = 10 − 6 = 4，还有 4 批待读</p></div>
      <div class="p3"><p>Go 读完第 6 批，把 <code>head</code> 加一，6 号 slot 又空了出来。</p><p class="sum"><code>tail − head</code> = 10 − 7 = 3，还有 3 批待读</p></div>
      <div class="p4"><p>Rust 又发布了五批，slot 全部占满，只能等 Go 腾出 7 号 slot。</p><p class="sum"><code>tail − head</code> = 15 − 7 = 8，队列已满</p></div>
    </div>
  </div>
  <p class="tx-key"><span><svg viewBox="0 0 16 16" aria-hidden="true"><rect class="slot ready" x="1" y="1" width="14" height="14" rx="3"/></svg>Go 可以读</span><span><svg viewBox="0 0 16 16" aria-hidden="true"><rect class="slot writing" x="1" y="1" width="14" height="14" rx="3"/></svg>Rust 正在写</span><span><svg viewBox="0 0 16 16" aria-hidden="true"><rect class="slot " x="1" y="1" width="14" height="14" rx="3"/></svg>空闲</span></p>
</figure>

`head` 和 `tail` 会一直往上加，只有在定位 slot 时才对 8 取模，所以第 8 批会放进 0 号 slot。两者相等，说明队列是空的；相差 8，说明队列已满，Rust 需要等待。Go 读完一批里的最后一个包才会推进 `head`，所以 Rust 不会覆盖还在使用的 slot。

这样一来，只要 Go 醒着，**Rust 完全不用进入 Go 就能把包发出去**。

## 唤醒 Go

队列空了，Go 就会去睡觉，等有新的包时再由 Rust 叫醒。睡之前，Go 会在共享内存里设置一个标记 `go_parked`。Rust 每发布一批包就检查一下这个标记，只有标记已设置时才发通知。

通知有两种发法：

- **pipe**：Go 在 pipe 的一端等着读，Rust 往另一端写一个字节。这种方式不进入 Go，但要经过内核。
- **直接调用**：Rust 调用一个很小的 Go 函数，由它向 channel 发信号。这种方式不走 pipe，但要进入 Go，也就会带来前面说的 `sysmon` 开销。

早期原型每次通知都要经过内核。它在少量流量下效果很好，但连续发送请求时，CPU 占用反而高了 16%。于是我又在 Mac 上用同一个可执行文件，对比了几种方式在不同请求频率下的表现。表中的“连续”是指一收到回复就立刻发送下一个请求；“切换”是我最终采用的方案：流量少时用 pipe，包持续到来时用直接调用。以下是测得的每秒唤醒次数：

| 请求间隔 | 原来的做法 | 只用 pipe | 只用直接调用 | 切换 |
|---|---:|---:|---:|---:|
| 25 ms | 2,681 | 941 | 2,882 | 950 |
| 5 ms | 3,352 | 3,801 | 3,367 | 3,405 |
| 连续 | 13,618 | 40,623 | 13,725 | 13,649 |

每 25 ms 发一次请求时，**pipe 消除了大部分唤醒，直接调用却一次也没减少**，尽管这时的调用已经不再传递任何数据包。而在连续流量下，pipe 的唤醒次数约是原来的三倍。

所以我让它在两者之间切换。Go 每次回来读取时都会选择一种方式，并记录在 `go_parked` 里：1 表示 pipe，2 表示直接调用。一开始用 pipe；如果包持续到来满 10 ms，期间没有出现过 10 ms 或更长的间隔，就改用直接调用。一旦出现这样的间隔，再换回 pipe。

10 ms 这个值取自 `sysmon` 单次 sleep 的最长时间。包来得比这更频繁时，`sysmon` 本来就没什么机会休息，直接调用 Go 也就没有多少额外损失。

我还单独跑了一轮，统计 Rust 实际用了哪种方式：

<figure class="tx tx-counts">
  <figcaption>每发布一批后，Rust 如何通知 Go <small>数字为批数，横条为该行中的占比。</small></figcaption>
  <table>
    <thead><tr><th scope="col">请求间隔</th><th scope="col">pipe</th><th scope="col">直接调用</th><th scope="col">无需通知</th></tr></thead>
    <tbody>
      <tr><th scope="row">25 ms</th><td>349<i style="--w:99.71%"></i></td><td class="zero">0<i style="--w:0.00%"></i></td><td>1<i style="--w:0.29%"></i></td></tr>
      <tr><th scope="row">5 ms</th><td>11<i style="--w:0.92%"></i></td><td>1,189<i style="--w:99.08%"></i></td><td class="zero">0<i style="--w:0.00%"></i></td></tr>
      <tr><th scope="row">连续</th><td class="zero">0<i style="--w:0.00%"></i></td><td>27,193<i style="--w:99.71%"></i></td><td>79<i style="--w:0.29%"></i></td></tr>
    </tbody>
  </table>
</figure>

间隔 25 ms 时，350 批里仍有 349 批需要通知 Go，因为 Go 早就读空队列睡着了。所以在少量流量下，省下来的并不是通知的次数，而是发通知时**不再需要进入 Go**。

## 结果

加上共享队列之后，再和 mihomo 对比一次：

| Mac 上的结果 | mihomo | Concord | Concord + 共享队列 |
|---|---:|---:|---:|
| 每秒唤醒次数（少量流量） | 1,106 | 2,629 | 840 |
| 每次请求的 CPU 时间（少量流量） | 1,168 µs | 1,139 µs | 1,011 µs |
| 每秒请求数（连续流量） | 4,215 | 4,828 | 4,750 |

在每秒 40 次请求的负载下，Concord 的唤醒次数从 mihomo 的两倍多，变成了比 mihomo 少约 24%，每次请求消耗的 CPU 时间也更少。在连续流量下，它处理的请求仍然比 mihomo 多。从 4,828 到 4,750 的小幅下降在误差范围内，不过也不能完全排除有轻微损失。

在 iOS 模拟器上，唤醒次数的降幅也差不多，从每秒 2,660 次降到了 864 次。在 iPhone 16 Pro 上，Instruments 显示的空闲唤醒从每秒 340 次降到了 108 次。

实现上还有一些细节没有展开，比如 Go 在入睡前的最后一刻，怎样避免漏掉刚好到来的一批包。感兴趣的话可以看这两个提交：[共享队列](https://github.com/samuelhe52/concord/commit/3e2102f35579b4b8a44ba8ed3befdbbde0925450)和[后来的一处简化](https://github.com/samuelhe52/concord/commit/c0ab622f480e52547b275f1b44d1c7e5261c8660)。
