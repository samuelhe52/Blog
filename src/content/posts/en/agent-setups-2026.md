---
title: "How I work with my agents at the end of 2026"
description: "What the title says."
date: 2026-12-31
lang: "en"
translationSlug: "agent-setups-2026"
author: "konakona"
---

<!-- markdownlint-disable MD013 -->

2026 is over, so here's a record of how I work with agents right now. Things move so fast that rereading this in a few months will probably feel strange.

## Terminals and agents

This year I went from the terminal to a GUI (Codex Desktop) and back again. I still love how fluid a keyboard-first terminal workflow feels, especially now that Codex Desktop has been getting sloppier.

- **[Prowl](https://github.com/onevcat/Prowl)**: my main one. A native macOS app by onevcat for running a bunch of coding agents in parallel.
- **[Rex](https://superlogical.com/rex)**: a new terminal from the Ghostty team, also really interesting. I think it has a bright future.
- **Claude Code, Codex and [OMP](https://omp.sh)**: the three harnesses I use day to day.

## Small tools I built

- **[Offhand](https://github.com/samuelhe52/Offhand)**: voice input for the Mac. Typing to agents is just too slow.
- **[Kasumi](https://github.com/samuelhe52/Kasumi)**: a Markdown reader, for reading what agents write.
- **[Tidemark](https://github.com/samuelhe52/Tidemark)**: sits at the edge of the screen and shows my remaining Claude Code and Codex quota, plus usage stats.
- **[thread](https://github.com/samuelhe52/thread)**: reads, searches and controls the agent sessions on my machine, and lets one agent hand work to another. It's now at the core of how I orchestrate multiple agents.

## Skills I use a lot

★ marks the ones I wrote or adapted. Most of them are in [this repo](https://github.com/samuelhe52/skills).

**Planning and records**

- **[html-plan](https://github.com/anthropics/claude-plugins-community)**: writes the plan as an interactive HTML page before any work starts. By [Thariq](https://x.com/trq212).
- **[docs-ai](https://github.com/samuelhe52/skills/tree/main/skills/docs-ai)** ★: decision records for engineering projects, adapted from Prowl's [write-ai-doc](https://github.com/onevcat/Prowl/blob/main/.claude/skills/write-ai-doc/SKILL.md). I think every medium or large engineering project should use this skill. It helps both people and agents keep a grip on where the project is going.

**Collaboration and review**

- **[thread](https://github.com/samuelhe52/thread)** ★: the companion skill for the CLI above, and the one I use most.
- **[review-loop](https://github.com/samuelhe52/skills/tree/main/skills/review-loop)** ★: up to three rounds of review, fix and re-review, until the change comes back clean. If it never does, the approach itself may be wrong, and the agent proposes a new one based on the reviews.

**Writing and presenting**

- **[html-slides](https://github.com/samuelhe52/skills/tree/main/skills/html-slides)** ★: makes HTML slide decks.
- **[humanizer](https://github.com/blader/humanizer)**: takes the AI flavor out of writing.

**Papers and research**

- **research-depth** ★: for choosing a direction and judging novelty, inspired by [Matt Might's illustrated guide to a Ph.D.](https://matt.might.net/articles/phd-school-in-pictures/)
- **[paper-summarization](https://github.com/samuelhe52/skills/tree/main/skills/paper-summarization)** ★: turns a paper into a section-by-section guide and an analytical synthesis.
- **[paper-walkthrough-slides](https://github.com/samuelhe52/skills/tree/main/skills/paper-walkthrough-slides)** ★: turns a paper into slides.
- **zotero-cli**: reads and writes my Zotero library. For finding papers, I use the alphaXiv MCP.

I also find it useful to write a release skill for each repo that needs one, so I don't have to explain the process again every time.

## Verification

- **iOS**: Xcode MCP handles builds, tests and previews, and [sim-use](https://github.com/lycorp-jp/sim-use) gives agents access to the simulator.
- **macOS**: the [tart skill](https://github.com/samuelhe52/agentic-tart) ★ lets agents run tests inside a virtual machine.
- **Web**: Playwright, plus [terminal-browser](https://github.com/zenbu-labs/terminal-browser), which opens a browser in a terminal split.

## Always-on agent: OpenAI dots

[dots](https://techcrunch.com/2026/09/29/openai-launches-dots-its-bubbly-agentic-avatar/) has turned out to be pretty useful, and it has almost replaced my Hermes by now. I've set it up with access to most of my machines, so it builds up a lot of context and can take care of all sorts of chores:

- Checks on my agent sessions through `thread`, and steers them or hands out work when I ask.
- Connects to my Mac and GPU servers to check on running jobs, and does whatever odd jobs I throw at it.
- Quietly looks over my projects and recent agent activity in the background five times a day, building up personal context.
- Watches email, GitHub issues, upstream releases, App Store review and so on.
- Manages my calendar and reminders.

## Closing

I meant to write a proper year-in-review, but that felt like a bit too much work, so this is all you get... 2026 was already crazy, and 2027 will probably be even crazier!
