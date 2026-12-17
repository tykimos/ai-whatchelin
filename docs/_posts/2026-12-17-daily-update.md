---
title: "Sonnet 4.6 Exits Claude Code, Copilot Lands in Xcode, Codex Defaults to GPT-6.3 Astra"
date: 2026-12-17
lang: en
categories: [news]
tags: [anthropic, claude-code, sonnet-4-6, claude-duet, github-copilot, xcode, openai, codex-cli, gpt-6-3-astra, grok-build, eval-builder]
excerpt: "Anthropic removes Sonnet 4.6 from Claude Code and flips Duet on for Team plans, while pushing three Claude Code releases in three days. GitHub Copilot ships in Xcode 27.3, and OpenAI makes GPT-6.3 Astra the default in Codex."
---

Anthropic removed Sonnet 4.6 from the Claude Code model selector today as scheduled ([Anthropic Support](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list)). On the same day, Claude Duet went default on Team plans, GitHub Copilot landed in the Xcode 27.3 final release, and OpenAI switched Codex to GPT-6.3 Astra by default. The year-end deprecation wave is hitting hard, with multiple major tools going through simultaneous changes.

## Anthropic: Sonnet 4.6 Officially Gone from Claude Code

Sonnet 4.6 first disappeared from the chat model selector on December 8, and today it left Claude Code as well ([Notebookcheck](https://notebookcheck.net/Claude-drops-Sonnet-4-6-today-What-happens-to-your-chats-and-tasks.1471613.0.html)). Pro, Max, and Ultra subscribers are affected; Team, Enterprise, and the API are not. Existing sessions may not auto-switch, so run `/model` and select Sonnet 5.5 manually ([Anthropic Support](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list)). Sonnet 4.6 was a workhorse in Claude Code for much of the second half of 2026, so expect some migration friction in the developer community.

## Claude Duet: Default on Team Plans

Claude Duet is now enabled by default on Team plans starting today ([FourWeekMBA](https://fourweekmba.com/ai-claude-duet-leaves-preview-after-50-days-at-no-extra-cost/)). It launched as a research preview on October 21, went GA on December 10, and now reaches full deployment 50 days later. The EEA, UK, and Switzerland remain excluded ([UC Today](https://uctoday.com/in-brief/anthropic-opens-claude-duet-to-team-plans-in-150-countries)). Since the proactive agent automatically checks email, calendars, and connected tools, Team admins should review data access scopes.

## GitHub Copilot: Ships in Xcode 27.3 Final, Fusion Cost Study Released

The Xcode 27.3 final release on December 14 includes GitHub Copilot as a built-in coding assistant ([9to5Mac](https://9to5mac.com/2026/11/03/xcode-27-3-adds-github-copilot-to-its-built-in-coding-assistant/), [GitHub Blog](https://github.blog/changelog/2026-11-04-github-copilot-is-now-available-in-xcodes-coding-assistant/)). It's available on all Copilot plans via Xcode > Settings > Intelligence on macOS Tahoe 26.6 or later. Separately, GitHub published a joint study with Microsoft's AI for Good Lab claiming Copilot Fusion costs 58% less and uses 41% less energy per task than Claude Code running Opus 5.5 ([BigGo Finance](https://finance.biggo.com/news/d20df98c-7d5a-4c75-af78-3d98bad2cffc)). MAI-Code-1.1-Flash retires from all Copilot experiences tomorrow, December 18 ([GitHub Blog](https://github.blog/changelog/2026-11-17-upcoming-deprecation-of-mai-code-1-1-flash-in-december)).

## OpenAI: Codex Defaults to GPT-6.3 Astra

Codex 0.178.0 (December 16) made GPT-6.3 Astra the default model for eligible accounts ([Releasebot](https://releasebot.io/updates/openai/codex)). The same release added Goal mode, Persistent mode, and spending alerts. The merged ChatGPT + Codex usage allowance continues rolling out across mobile, web, and desktop ([OpenAI Release Notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)), though community pushback over coding tasks consuming conversation limits persists. The GPT-5.6 Sol/Terra retirement is set for December 23.

## Claude Code: Three Releases in Three Days

Anthropic shipped Claude Code v2.1.346 through v2.1.348 between December 14 and 16, an unusually dense release cadence ([ai-tldr.dev](https://ai-tldr.dev/releases/anthropic-claude-code-2-1-347/), [ai-tldr.dev](https://ai-tldr.dev/releases/anthropic-claude-code-2-1-348/)). The headline additions are a beta `/eval-builder` command for testing code review against past pull requests (v2.1.347), a guard that blocks destructive `rm` commands before they execute (v2.1.347), and support for attachments in prompt hooks (v2.1.348) ([techbytes.app](https://techbytes.app/posts/claude-code-v21347-adds-eval-builder-and-blocks-destructive-rm/)). Auto mode also got safety tightening in v2.1.348. Breaking changes in both releases affect TLS certificate inspection, self-hosted runners, and Bash permission rules for Agent SDK apps and GitHub Actions ([labmemo.com](https://labmemo.com/claude-code-v2-1-347-breaking-changes-eval-builder-2026-12/), [labmemo.com](https://labmemo.com/claude-code-v2-1-348-breaking-changes-console-api-fork-2026-12/)). Teams running CI pipelines should review upgrade notes before bumping.

## Market Pulse

| Tool | Score | Δ | Signal |
|---|---|---|---|
| ChatGPT | 99 | — | Unified usage pool rolling out |
| Claude Code | 99 | — | Sonnet 4.6 removed today, Sonnet 5.5 switch required |
| Codex CLI | 99 | — | 0.178.0 GPT-6.3 Astra default, Goal/Persistent modes |
| GH Copilot | 99 | — | Xcode 27.3 final, MAI-Code D-1 |
| Antigravity | 99 | — | Gemini 4 Neon stable |
| Claude AI | 99 | — | Duet default on Team plans |
| Windsurf | 89 | — | Devin Desktop stable ops |
| Aider | 68 | — | Maintenance mode |
| Cursor | 35 | ↑2 | Grok Build settling in, live app hosting launched |
| Gemini CLI | 1 | — | Fully replaced by Antigravity CLI |

Sonnet 4.6's exit, Duet's Team default, Copilot's Xcode landing, and Codex's Astra switch all hit within 48 hours. Add tomorrow's MAI-Code retirement and next week's GPT-5.6 retirement, and this shapes up to be the busiest week of the year for AI coding tool changes.
