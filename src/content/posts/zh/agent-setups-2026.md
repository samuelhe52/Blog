---
title: "2026 年末，我和 Agent 们是怎么干活的"
description: "如题。"
date: 2026-12-31
lang: "zh-CN"
translationSlug: "agent-setups-2026"
author: "konakona"
---

<!-- markdownlint-disable MD013 -->

2026 年结束了，记录下我现在用 Agent 干活的工作流。业界变得太快，过几个月再回头看这篇大概会很感慨吧。

## 终端和 Agent

今年经历了从终端到 GUI（Codex Desktop）再回到终端的过程，还是很享受终端里 keyboard-first 工作流的流畅感，尤其是在 Codex Desktop 逐渐变 sloppy 之后。

- **[Prowl](https://github.com/onevcat/Prowl)**：主力。onevcat 做的原生 macOS 应用，并行跑一堆 coding agent。
- **[Rex](https://superlogical.com/rex)**：Ghostty 团队的新终端，也很有意思。感觉未来会发展得很好。
- **Claude Code、Codex、[OMP](https://omp.sh)**：日常用的三个 harness。

## 自己写的小工具

- **[Offhand](https://github.com/samuelhe52/Offhand)**：Mac 语音输入。和 Agent 打字交流效率还是太低了。
- **[Kasumi](https://github.com/samuelhe52/Kasumi)**：Markdown 阅读器，用来读 Agent 写的东西。
- **[Tidemark](https://github.com/samuelhe52/Tidemark)**：停在屏幕边缘，显示 Claude Code 和 Codex 的剩余额度和用量统计。
- **[thread](https://github.com/samuelhe52/thread)**：读取、搜索和控制本机的 Agent 会话，也能让一个 Agent 给另一个派活。这是我现在核心的 Multi-Agent Orchestration 工具。

## 常用 skill

标 ★ 的是我自己写或改编的，大多在[这个仓库](https://github.com/samuelhe52/skills)里。

**计划和记录**

- **[html-plan](https://github.com/anthropics/claude-plugins-community)**：动手前把方案写成一页可交互的 HTML，来自 [Thariq](https://x.com/trq212)。
- **[docs-ai](https://github.com/samuelhe52/skills/tree/main/skills/docs-ai)** ★：工程项目的决策记录。改编自 Prowl 的 [write-ai-doc](https://github.com/onevcat/Prowl/blob/main/.claude/skills/write-ai-doc/SKILL.md)。个人认为所有中大型工程项目都应该采用这个 skill，它能让人和 Agent 都保持对项目发展的掌控感。

**协作和审查**

- **[thread](https://github.com/samuelhe52/thread)** ★：上面那个 CLI 的配套 skill，用得最多的一个。
- **[review-loop](https://github.com/samuelhe52/skills/tree/main/skills/review-loop)** ★：做最多三轮审查、修复、再审的 loop，直到 clean；如果一直修不好，说明可能是实现的方向问题，Agent 会根据 review 结果提出新的方案。

**写作和展示**

- **[html-slides](https://github.com/samuelhe52/skills/tree/main/skills/html-slides)** ★：做 HTML 幻灯片。
- **[humanizer](https://github.com/blader/humanizer)**：去掉文字里的 AI 味。

**论文和研究**

- **research-depth** ★：定方向、判断新意，灵感来自 [Matt Might 的博士图解](https://matt.might.net/articles/phd-school-in-pictures/)。
- **[paper-summarization](https://github.com/samuelhe52/skills/tree/main/skills/paper-summarization)** ★：论文转成逐节导读和综合分析。
- **[paper-walkthrough-slides](https://github.com/samuelhe52/skills/tree/main/skills/paper-walkthrough-slides)** ★：论文转成幻灯片。
- **zotero-cli**：读写 Zotero 库。查论文另外用 alphaXiv MCP。

另外，给需要发版的仓库单独写一个 release skill 也很有用，省得每次都重新交代一遍流程。

## 验证

- **iOS**：Xcode MCP 负责编译、测试和 Preview，[sim-use](https://github.com/lycorp-jp/sim-use) 让 Agent 接入模拟器。
- **macOS**：用 [tart skill](https://github.com/samuelhe52/agentic-tart) ★ 让 Agent 在虚拟机里跑测试。
- **Web**：Playwright，加上在终端分屏里开浏览器的 [terminal-browser](https://github.com/zenbu-labs/terminal-browser)。

## Always-on Agent: OpenAI dots

[dots](https://techcrunch.com/2026/09/29/openai-launches-dots-its-bubbly-agentic-avatar/) 还是好用的，现在都快把我的 Hermes 替代掉了。经过配置，dots 可以访问我绝大多数的机器，因此能积累很多上下文信息，帮我做很多杂事：

- 通过 `thread` 看各个 Agent 会话的进展，在我要求时纠偏或派活。
- 连到我的 Mac 和 GPU 服务器，查看正在跑的任务，以及干任何我随手扔给它的杂活。
- 每天五次，在后台静默检查各个项目、最近 Agent 的动静，建立 Personal Context。
- 盯邮件、GitHub issue、上游发版和 App Store 审核等等。
- 打理日历和提醒事项。

## 最后

本来想写个正经年终总结的，但是好像又有点嫌麻烦，最后就只写了这篇……26 年已经很疯狂了，27 年应该会更疯狂吧！
