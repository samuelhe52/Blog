---
title: "Reducing wakeups in Concord's Tailscale integration"
description: "Concord woke up more than twice as often as mihomo under light Tailscale traffic. I looked into why, and changed how its Rust side hands packets to Go."
date: 2026-12-30
lang: "en"
translationSlug: "rust-go-shared-tx-ring"
author: "konakona"
---

[Concord](https://github.com/concord-net/concord) is a proxy core written in Rust, intended as a faster and lighter replacement for mihomo and sing-box. It also embeds Tailscale's Go network stack, so it can reach devices on a tailnet directly.

While porting FlClash, a client by the same author, to iOS, I noticed that Concord woke up far more often than I expected whenever a Tailscale connection was active. This post covers where those wakeups came from and how I reduced them in [my fork](https://github.com/samuelhe52/concord). The measurements are also in [an upstream issue](https://github.com/concord-net/concord/issues/56).

<link rel="stylesheet" href="/lab/tx-ring.css">

## Comparing with mihomo and plain Tailscale

mihomo has a Tailscale integration too, so I compared the two, and added a small client that uses Tailscale's own Go library, `tsnet`, with no proxy core around it. Each client sent 4 KiB to another device every 25 ms and waited for it to be echoed back. That is 40 requests per second, a light load similar to an interactive SSH session.

These are the interrupt wakeups of each client process on a Mac (M5 Pro):

| Client | Wakeups per second |
|---|---:|
| Tailscale `tsnet` | 1,054 |
| mihomo | 1,106 |
| Concord | 2,629 |

Concord was waking up about 66 times per request, **nearly 2.5 times as often** as the other two. Its CPU time per request was about the same as mihomo's, so throughput and CPU benchmarks wouldn't have shown this. But frequent wakeups keep a processor from staying idle, which matters on a phone.

## Why Concord woke up so often

Both mihomo and `tsnet` are written entirely in Go. In Concord, the proxy is in Rust and only the Tailscale part is in Go, so every outgoing packet has to cross from one to the other. Rust collected packets into batches and called an exported Go function, `cts_send`, for each batch. Go copied the packets into its own queue and returned.

The call itself is short, but it **leaves some work behind for the Go runtime**. To run Go code, a thread needs a P, the Go scheduler's permit to execute Go code. When a Rust thread calls into Go, it gets a P, and when the call returns, the scheduler doesn't take that P back right away, because the thread may be about to call again.

Taking it back is the job of `sysmon`, a monitoring thread in the Go runtime. If no other work needs the P, `sysmon` leaves it alone for 10 ms. During that time it can't go into a deep sleep, so it takes short naps and keeps checking. The naps start at 20 µs, and only begin to double after about 50 checks in a row have found nothing to do. According to the source, that adds up to just under 60 naps in 10 ms. Then the next request arrives, and it starts again.

To check this, I added counters to the Go runtime and built a prototype in which Rust notified Go through a socketpair instead of calling `cts_send`:

<figure class="tx tx-bars">
  <figcaption>Average per request, before and after the prototype <small>iOS simulator, 40 requests per second</small></figcaption>
  <dl>
    <div>
      <dt><code>sysmon</code> naps</dt>
      <dd><span>Before</span><div class="tx-track"><i style="--w:87.0%"></i><b>60.89</b></div></dd>
      <dd class="tx-after"><span>After</span><div class="tx-track"><i style="--w:24.3%"></i><b>16.98</b><span class="tx-saved" style="--d:62.7%"><span>−43.9</span></span></div></dd>
    </div>
    <div>
      <dt>Interrupt wakeups, whole process</dt>
      <dd><span>Before</span><div class="tx-track"><i style="--w:94.3%"></i><b>66.01</b></div></dd>
      <dd class="tx-after"><span>After</span><div class="tx-track"><i style="--w:31.5%"></i><b>22.06</b><span class="tx-saved" style="--d:62.8%"><span>−44.0</span></span></div></dd>
    </div>
  </dl>
</figure>

`sysmon` went from about 61 naps per request to 17, and the wakeups of the whole process fell by the same amount, about 44.

This isn't the full explanation, though. Concord uses SagerNet's fork of Tailscale, and when I built a client in pure Go on top of that fork, it also woke up 2,725 times per second. Something in the fork or its build options may play a part, and I haven't tracked that down. What the prototype does show is that Concord can avoid most of these wakeups by not calling into Go for every batch.

## A shared queue for outgoing packets

For packets coming in from Tailscale, Concord already had a queue in shared memory that Go writes and Rust reads. I added one for the other direction.

It is a ring of 8 slots in memory allocated by C, which both sides can access directly. Each slot holds one batch. Rust writes the packets and their lengths into a slot, then increments `tail` to publish it. Go reads the slots before `tail`, and increments `head` when it has finished with one.

<figure class="tx tx-ring">
  <figcaption>The ring in use <small>Outside: slot numbers. Inside each slot: the batch it holds.</small></figcaption>
  <fieldset class="tx-tabs"><legend class="sr-only">Step</legend>
    <input class="t1" type="radio" id="tx-ring-1" name="tx-ring" checked><label for="tx-ring-1">Writing</label>
    <input class="t2" type="radio" id="tx-ring-2" name="tx-ring"><label for="tx-ring-2">Published</label>
    <input class="t3" type="radio" id="tx-ring-3" name="tx-ring"><label for="tx-ring-3">Read</label>
    <input class="t4" type="radio" id="tx-ring-4" name="tx-ring"><label for="tx-ring-4">Full</label>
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
      <div class="p1"><p>Rust is writing batch 9 into slot 1. Go can’t see it yet, but it can read batches 6, 7 and 8.</p><p class="sum"><code>tail − head</code> = 9 − 6 = 3 waiting</p></div>
      <div class="p2"><p>Rust increments <code>tail</code>, which publishes batch 9. Go can now read it too.</p><p class="sum"><code>tail − head</code> = 10 − 6 = 4 waiting</p></div>
      <div class="p3"><p>Go has finished with batch 6 and increments <code>head</code>. Slot 6 is free again.</p><p class="sum"><code>tail − head</code> = 10 − 7 = 3 waiting</p></div>
      <div class="p4"><p>Rust has published five more batches, and every slot is in use. It has to wait until Go frees slot 7.</p><p class="sum"><code>tail − head</code> = 15 − 7 = 8 waiting (full)</p></div>
    </div>
  </div>
  <p class="tx-key"><span><svg viewBox="0 0 16 16" aria-hidden="true"><rect class="slot ready" x="1" y="1" width="14" height="14" rx="3"/></svg>Ready for Go</span><span><svg viewBox="0 0 16 16" aria-hidden="true"><rect class="slot writing" x="1" y="1" width="14" height="14" rx="3"/></svg>Being written by Rust</span><span><svg viewBox="0 0 16 16" aria-hidden="true"><rect class="slot " x="1" y="1" width="14" height="14" rx="3"/></svg>Free</span></p>
</figure>

`head` and `tail` keep counting up, and are only taken modulo 8 to find a slot, so batch 8 goes into slot 0. If they are equal, the ring is empty. If they differ by 8, it is full, and Rust has to wait. Go only advances `head` after reading the last packet in a batch, so Rust can't overwrite a slot that is still in use.

With this, **Rust can send packets without entering Go at all**, as long as Go is awake to read them.

## Waking the Go reader

When the ring is empty, Go goes to sleep, and Rust has to wake it when there is something to read. Before sleeping, Go sets a flag in shared memory called `go_parked`. After publishing a batch, Rust checks the flag, and only sends a notification if it is set.

There are two ways to send the notification:

- **Pipe:** Rust writes a byte to a pipe that Go is reading from. This never enters Go, but goes through the kernel.
- **Direct call:** Rust calls a small Go function that signals a channel. This skips the pipe, but enters Go, so it has the `sysmon` cost described above.

The early prototype always went through the kernel. It worked well for light traffic, but used 16% more CPU when requests were sent continuously. So I compared the options at different request rates, again on the Mac, using the same executable for all of them. "Continuous" means that the next request is sent as soon as the previous reply arrives. "Switching" is what I ended up with: the pipe for light traffic, and the direct call when packets keep coming. These are the recorded wakeups per second:

| Request interval | Original | Pipe only | Direct call only | Switching |
|---|---:|---:|---:|---:|
| 25 ms | 2,681 | 941 | 2,882 | 950 |
| 5 ms | 3,352 | 3,801 | 3,367 | 3,405 |
| Continuous | 13,618 | 40,623 | 13,725 | 13,649 |

With a request every 25 ms, **the pipe removes most of the wakeups, while the direct call removes none**, even though the call no longer carries any packets. Under continuous traffic, the pipe causes about three times as many wakeups as the original.

So I switch between them. Go chooses each time it comes back to read, and stores its choice in `go_parked`: 1 for the pipe, 2 for the direct call. It starts with the pipe, and switches to the direct call once batches have kept arriving for 10 ms with no gap of 10 ms or more. After such a gap, it goes back to the pipe.

I took the 10 ms from the longest nap `sysmon` takes. When packets arrive more often than that, `sysmon` hardly gets to rest anyway, so there is little to lose by calling into Go.

In a separate run, I counted which path Rust actually took:

<figure class="tx tx-counts">
  <figcaption>How Rust notified Go after each batch <small>Number of batches. Bars show the share of each row.</small></figcaption>
  <table>
    <thead><tr><th scope="col">Request interval</th><th scope="col">Pipe</th><th scope="col">Direct call</th><th scope="col">Not needed</th></tr></thead>
    <tbody>
      <tr><th scope="row">25 ms</th><td>349<i style="--w:99.71%"></i></td><td class="zero">0<i style="--w:0.00%"></i></td><td>1<i style="--w:0.29%"></i></td></tr>
      <tr><th scope="row">5 ms</th><td>11<i style="--w:0.92%"></i></td><td>1,189<i style="--w:99.08%"></i></td><td class="zero">0<i style="--w:0.00%"></i></td></tr>
      <tr><th scope="row">Continuous</th><td class="zero">0<i style="--w:0.00%"></i></td><td>27,193<i style="--w:99.71%"></i></td><td>79<i style="--w:0.29%"></i></td></tr>
    </tbody>
  </table>
</figure>

At 25 ms, Rust still had to notify Go for 349 of 350 batches, because Go had long since emptied the ring and gone to sleep. So under light traffic, the saving doesn't come from sending fewer notifications. It comes from sending them **without entering Go**.

## Results

Here is the comparison with mihomo again, this time with the shared queue.

| On the Mac | mihomo | Concord | Concord + shared queue |
|---|---:|---:|---:|
| Wakeups per second, light traffic | 1,106 | 2,629 | 840 |
| CPU time per request, light traffic | 1,168 µs | 1,139 µs | 1,011 µs |
| Requests per second, continuous | 4,215 | 4,828 | 4,750 |

With 40 requests per second, Concord went from waking up more than twice as often as mihomo to about 24% less often, and also used less CPU time per request. Under continuous traffic, it still handled more requests than mihomo. The small drop from 4,828 to 4,750 is within the noise, although I can't rule out a slight loss.

In the iOS simulator, wakeups fell by about the same proportion, from 2,660 to 864 per second. On an iPhone 16 Pro, Instruments showed idle wakeups going from 340 to 108 per second.

I've left out some details of the implementation, such as how Go goes to sleep without missing a batch that arrives at the last moment. If you're interested, the code is in two commits: [the shared queue](https://github.com/samuelhe52/concord/commit/3e2102f35579b4b8a44ba8ed3befdbbde0925450) and [a later simplification](https://github.com/samuelhe52/concord/commit/c0ab622f480e52547b275f1b44d1c7e5261c8660).
