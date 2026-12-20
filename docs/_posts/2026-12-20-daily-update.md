---
title: "GPT-5.6 Retirement D-3, GPT-6.3 Astra's 24-Hour Persistent Mode Goes Live"
date: 2026-12-20
lang: en
categories: [news]
tags: [openai, gpt-5-6, gpt-6-3-astra, claude-code, github-copilot, anthropic, grok-build, jules]
excerpt: "GPT-5.6 Sol and Terra retire in 3 days. GPT-6.3 Astra brings 24-hour persistent mode to Codex, and Anthropic delays next frontier model pretraining to January."
---

GPT-5.6 Sol and Terra retire in just three days. As year-end migration deadlines converge, GPT-6.3 Astra has established itself as Codex's workhorse with a 24-hour persistent mode, and Anthropic has pushed its next frontier model's pretraining start to January.

## OpenAI: GPT-6.3 Astra — 24-Hour Persistent Mode and Benchmarks

GPT-6.3 Astra, released December 11, is more than a model swap. It introduces persistent mode in Codex and the Responses API, letting it work on a single task for up to 24 hours continuously ([VentureBeat](https://venturebeat.com/ai/openai-launches-gpt-6-3-astra-with-native-audio-video-perception-and-24-hour-persistent-mode)). It scored 67.3% on Terminal-Bench 4.1, ranking second behind Claude Fable 5.2 ([MarkTechPost](https://www.marktechpost.com/2026/12/12/openai-gpt-6-3-astra-release/)). API pricing holds steady at $8/M input and $40/M output tokens with a 1.05M-token context window ([xenospectrum](https://xenospectrum.com/en/gpt-6-3-astra-performance-pricing/)). It's also the first Astra model with native audio and video processing.

## OpenAI: GPT-5.6 Sol and Terra — D-3

On December 23, GPT-5.6 Sol leaves Chat, Work, and Codex while Terra exits Work and Codex ([Magica](https://magica.com/news/openai-gpt-5-6-sol-terra-december-deprecation)). Existing threads auto-migrate to GPT-6.2 Sol or GPT-6.1 Terra, but workflows relying on model-specific behavior need pre-migration testing ([Orbilontech](https://orbilontech.com/gpt-5-6-retirement-what-to-test/)). The weekend passes and retirement day arrives — finish testing replacement models by Friday.

## Claude Code: MCP Skills Go GA

Claude Code v2.1.353, released December 18, promotes MCP server-based Skills from beta to general availability ([ai-tldr.dev](https://ai-tldr.dev/releases/anthropic-claude-code-2-1-353/)). The feature first appeared in v2.1.332 in November as a beta ([fourweekmba.com](https://fourweekmba.com/ai-claude-code-gets-mcp-server-skills-7-days-after-vs-code/)). Skills are on by default for Pro, Max, and Ultra plans; Bedrock, Vertex, and Foundry deployments require admin enablement.

## Anthropic: Next Frontier Model Delayed to January

CEO Dario Amodei's November 30 essay "We Must Pace the Frontier, Part 2" revealed that pretraining of Anthropic's next frontier model has been pushed from November to January ([Android Authority](https://androidauthority.com/anthropic-claude-model-delay-six-weeks-3741590)). The reason: more time needed to harden model weight security. Amodei added the delay could extend further if progress isn't satisfactory by January ([GCN](https://gcn.com/anthropic-delays-next-claude-model/23710/)). No model name or launch date was disclosed.

## GitHub Copilot: GPT-6.3 Astra + MAI-Code Model Swap

Copilot has GPT-6.3 Astra in GA for Pro+, Max, Business, and Enterprise users ([letsdatascience.com](https://letsdatascience.com/news/github-makes-openais-gpt-63-astra-generally-available-in-cop-842f0dfe)). On December 18, MAI-Code-1.1-Flash was fully deprecated and replaced by MAI Code 2 Flash ([labmemo.com](https://labmemo.com/github-copilot-updates-2026-12/)). Code review catches nearly twice as many real issues as GPT-6.1 Sol ([alphasignal.ai](https://alphasignal.ai/news/github-ships-gpt-6-3-astra-to-copilot-catching-twice-as-many-code-bugs)), and the 30% review discount has 11 days left through December 31.

## Google Jules: D-11 — Full Shutdown Countdown

Jules has been read-only since November 11 and shuts down completely on December 31 ([TechRadar](https://techradar.com/pro/google-kills-off-jules-its-ai-coding-agent-which-promised-to-do-all-the-jobs-you-didnt-want-to)). Session data and settings can only be exported before the shutdown, and CI pipelines calling the Jules API or CLI will also break ([LeanOps Tech](https://leanopstech.com/blog/jules-shutdown-export/)). Google points users to Antigravity as the successor platform.

## Grok Build: Rebrand Recovery Day 12

Grok Build (formerly Cursor) edged up to 41, marking its twelfth consecutive day of post-rebrand recovery ([TestingCatalog](https://testingcatalog.com/cursor-becomes-grok-build-with-a-rewritten-agents-window)). The Build Live Apps feature lets users deploy web apps from a prompt ([TechRepublic](https://www.techrepublic.com/article/news-cursor-build-live-apps-features-pricing-security/)), but rebuilding developer community trust after the brand switch remains a longer road.

## Market Pulse

| Tool | Score | Δ | Signal |
|---|---|---|---|
| ChatGPT | 99 | — | GPT-6.3 Astra launched, GPT-5.6 retirement D-3 |
| Claude Code | 99 | — | v2.1.353 MCP Skills GA |
| Codex CLI | 99 | — | 24-hour persistent mode live |
| GH Copilot | 99 | — | GPT-6.3 Astra GA, MAI-Code swap complete |
| Antigravity | 99 | — | Absorbing Jules, D-11 |
| Claude AI | 99 | — | Next frontier model training delayed to Jan |
| Windsurf | 89 | — | Steady ops |
| Aider | 68 | — | Maintenance mode |
| Cursor | 41 | ↑2 | Grok Build recovery day 12 |
| Gemini CLI | 1 | — | Fully replaced by Antigravity CLI |

Year-end migration deadlines converge this weekend. Finish GPT-5.6 workflow replacements and Jules data exports by Friday.
