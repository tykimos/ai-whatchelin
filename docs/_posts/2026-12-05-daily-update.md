---
title: "Amazon Drops Ergo, a 1.1T Open-Weight Coding Model, as OpenAI Merges Token Pools"
date: 2026-12-05
lang: en
categories: [news]
tags: [amazon, ergo, openai, codex-cli, github-copilot, anthropic, claude-code, grok-build, filemaker]
excerpt: "Amazon releases Ergo — a 1.1 trillion parameter open-weight coding model — while OpenAI unifies ChatGPT and Codex usage limits. Copilot Fusion's promo discount expires, and the @Build cutover is two days away."
---

The first week of December brought both a new entrant and cost restructuring. Amazon released Ergo, a massive open-weight coding model anyone can download, while OpenAI merged ChatGPT and Codex into a single usage pool ([NewsBytes](https://www.newsbytesapp.com/news/science/openai-merges-chatgpt-codex-limits-for-subscribers-in-december-2026/tldr)). Open-weight model competition and billing overhauls are reshaping the landscape simultaneously.

## Amazon Ergo: 1.1 Trillion Parameter Open-Weight Coding Model

Amazon released Ergo on December 1 ([Decrypt](https://decrypt.co/384382/amazon-unveils-ergo-massive-open-ai-model-agentic-coding)). It's a mixture-of-experts model with 1.1 trillion total parameters and 55 billion active per token. Amazon claims it ranks first among U.S. open-weight models on all seven coding benchmarks it reported ([Analytics India Mag](https://analyticsindiamag.com/ai-news/anthropic-investor-amazon-unveils-ergo-a-11-trillion-parameter-open-weights-model)). Available on Bedrock and SageMaker AI, with weights downloadable from Hugging Face for self-hosting via SGLang or vLLM. API pricing sits at $1/M input tokens and $3/M output tokens ([Neowin](https://neowin.net/news/amazon-releases-ergo-its-first-open-weight-ai-model-with-over-1t-parameters)). It's compatible with Claude Code, Codex, OpenCode, and Kiro.

## OpenAI: Shared Token Pool and Pro 200 Reversal

Plus, Pro, and Business subscribers now share a single usage allowance across ChatGPT and Codex ([TechRepublic](https://www.techrepublic.com/article/chatgpt-codex-shared-usage-limits/)). Instant chat is exempt, but heavy Codex agent sessions can now eat into ChatGPT budgets. After backlash, OpenAI reversed plans to halve Pro 200 limits ([OpenAI Community](https://community.openai.com/t/codex-rate-limits-discussion-thread/1378553)). GPT-5.6 Sol retires from Chat, Work, and Codex on December 23, though it stays accessible via Daybreak Blue ([Releasebot](https://releasebot.io/updates/openai)).

## Codex CLI v0.173.0: Shared MCP and Cloud Sessions

Released December 2, v0.173.0 adds customizable terminal status lines, richer Markdown rendering, shared MCP connections across sessions, and a flag for cloud-hosted interactive sessions ([Releasebot](https://releasebot.io/updates/openai/chatgpt)). The shared MCP feature stands out — no more spinning up duplicate server connections per session.

## GitHub Copilot: Model Housecleaning — Opus 4.8 Fast Out, MAI Code 2 Flash Incoming

Copilot Fusion's 30% promotional discount expired November 30 ([The Optimist](https://theoptimist.news/github-microsoft-copilot-december-1-billing-changes/)). The same day, Claude Opus 4.8's fast variant was removed from all Copilot experiences ([labmemo](https://labmemo.com/github-copilot-updates-2026-12/)). On December 18, MAI-Code-1.1-Flash retires, replaced by MAI Code 2 Flash ([GitHub Blog](https://github.blog/changelog/2026-11-17-upcoming-deprecation-of-mai-code-1-1-flash-in-december)). The JetBrains plugin also gained an "Automation" preview for scheduling recurring tasks.

## Claude Code v2.1.335: Two Releases in Two Days

Anthropic shipped Claude Code v2.1.334 on December 1 and v2.1.335 on December 2 ([claudekit](https://claudekit.io/en/updates/claude-code-2-1-334/)). v2.1.334 included 283 changes (201 fixes) and adjusted automatic compaction to trigger near 400K tokens on 1M-token models ([changelog](https://blakecrosley.com/guides/claude-code/changelog)). Meanwhile, Anthropic has pushed pretraining of its next frontier model to January 2027 ([AppleScoop](https://applescoop.org/story/anthropic-delays-next-claude-model-opus-5-6-pace-frontier-what-we-know)).

## Grok Build: @Build Cutover in 2 Days

The @Cursor to @Build tag transition fires December 7 across Slack, GitHub, Linear, and Jira ([247 Wall St.](https://247wallst.com/investing/2026/12/01/the-cursor-name-is-gone-spacex-just-renamed-it-grok-build/)). SpaceX completed the Cursor acquisition on August 14 and this is the first major brand transition. The platform continues rebuilding without OpenAI models ([The Next Web](https://thenextweb.com/news/grok-build-cursor-rename-spacexsi-agents-window)).

## FileMaker Pro: AI Coding Agents Move Into Low-Code

On December 2, Claris opened early access to an Agentic Development Kit that lets tools like Claude Code, Codex, and Grok Build build and modify custom business apps within FileMaker projects ([9to5Mac](https://9to5mac.com/2026/12/02/you-can-now-build-apps-with-ai-coding-agents-in-filemaker-pro/)). It's a signal that the AI coding agent surface area is expanding beyond traditional IDEs.

## Market Pulse

| Tool | Score | Δ | Signal |
|---|---|---|---|
| ChatGPT | 99 | — | GPT-6.2 Astra/Sol deployed, token pool merge active |
| Claude Code | 99 | — | v2.1.335 shipped, Coding Agent Index #1 |
| Codex CLI | 99 | — | v0.173.0 released, shared limits controversy |
| GH Copilot | 99 | — | Fusion promo ended, Opus 4.8 fast removed |
| Antigravity | 99 | — | Gemini 4 Neon stable |
| Claude AI | 99 | — | Opus 5.5 established, next model training Jan 2027 |
| Windsurf | 89 | — | Devin Desktop stable operations |
| Aider | 68 | — | Maintenance mode |
| Grok Build | 11 | ↑2 | @Build cutover D-2 |
| Gemini CLI | 1 | — | Replaced by Antigravity CLI |

Amazon Ergo's arrival opens a new front in the open-weight coding model race. Combined with billing restructuring across OpenAI and GitHub, developers face an expanding matrix of model choices and cost structures to navigate.
