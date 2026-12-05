---
title: "OpenAI Token Pool Merge Goes Live as Copilot Accelerates Model Cleanup"
date: 2026-12-05
lang: en
categories: [news]
tags: [openai, codex-cli, github-copilot, anthropic, claude-code, grok-build]
excerpt: "ChatGPT and Codex now share a single usage pool, Copilot removes Claude Opus 4.8 fast and prepares for MAI Code 2 Flash, and Claude Code ships two releases in two days."
---

The theme of the first week of December is cost restructuring. OpenAI's merged usage pool for ChatGPT and Codex is now active ([NewsBytes](https://www.newsbytesapp.com/news/science/openai-merges-chatgpt-codex-limits-for-subscribers-in-december-2026/tldr)), GitHub Copilot is simultaneously ending promotional pricing and retiring models, and the tools themselves are mostly stable — it's the economics that are moving.

## OpenAI: Shared Token Pool and Pro 200 Reversal

Plus, Pro, and Business subscribers now share a single usage allowance across ChatGPT and Codex ([TechRepublic](https://www.techrepublic.com/article/chatgpt-codex-shared-usage-limits/)). Instant chat is exempt, but heavy Codex agent sessions can now eat into ChatGPT budgets. The pool size and reset schedule remain undisclosed. After backlash, OpenAI reversed plans to halve Pro 200 limits ([OpenAI Community](https://community.openai.com/t/codex-rate-limits-discussion-thread/1378553)). GPT-5.6 Sol retires from Chat, Work, and Codex on December 23, though it stays accessible via Daybreak Blue ([Releasebot](https://releasebot.io/updates/openai)).

## Codex CLI v0.173.0: Shared MCP and Cloud Sessions

Released December 2, v0.173.0 adds customizable terminal status lines, richer Markdown rendering, shared MCP connections across sessions, and a flag for cloud-hosted interactive sessions ([Releasebot](https://releasebot.io/updates/openai/chatgpt)). The shared MCP feature stands out — no more spinning up duplicate server connections per session.

## GitHub Copilot: Model Housecleaning — Opus 4.8 Fast Out, MAI Code 2 Flash Incoming

Copilot Fusion's 30% promotional discount expired November 30 ([The Optimist](https://theoptimist.news/github-microsoft-copilot-december-1-billing-changes/)). The same day, Claude Opus 4.8's fast variant was removed from all Copilot experiences ([labmemo](https://labmemo.com/github-copilot-updates-2026-12/)). On December 18, MAI-Code-1.1-Flash retires, replaced by MAI Code 2 Flash ([GitHub Blog](https://github.blog/changelog/2026-11-17-upcoming-deprecation-of-mai-code-1-1-flash-in-december)). The JetBrains plugin also gained an "Automation" preview for scheduling recurring tasks.

## Claude Code v2.1.335: Two Releases in Two Days

Anthropic shipped Claude Code v2.1.334 on December 1 and v2.1.335 on December 2 ([claudekit](https://claudekit.io/en/updates/claude-code-2-1-334/)). v2.1.334 included 283 changes (201 fixes) and adjusted automatic compaction to trigger near 400K tokens on 1M-token models ([changelog](https://blakecrosley.com/guides/claude-code/changelog)). Meanwhile, Anthropic has pushed pretraining of its next frontier model to January 2027 ([AppleScoop](https://applescoop.org/story/anthropic-delays-next-claude-model-opus-5-6-pace-frontier-what-we-know)).

## Grok Build: @Build Cutover in 2 Days

The @Cursor to @Build tag transition fires December 7 across Slack, GitHub, Linear, and Jira ([247 Wall St.](https://247wallst.com/investing/2026/12/01/the-cursor-name-is-gone-spacex-just-renamed-it-grok-build/)). Grok Build continues its slow recovery at score 11, as the platform rebuilds without OpenAI models.

## Market Pulse

| Tool | Score | Δ | Signal |
|---|---|---|---|
| ChatGPT | 99 | — | GPT-6.2 Astra/Sol deployed, token pool merge active |
| Claude Code | 99 | — | v2.1.335 shipped, Coding Agent Index #1 |
| Codex CLI | 99 | — | v0.173.0 released, shared limits controversy |
| Antigravity | 99 | — | Gemini 4 Neon stable |
| Claude AI | 99 | — | Opus 5.5 established, next model training Jan 2027 |
| GH Copilot | 99 | — | Fusion promo ended, Opus 4.8 fast removed, MAI Code 2 transition |
| Windsurf | 89 | — | Devin Desktop stable operations |
| Aider | 68 | — | Maintenance mode |
| Grok Build | 11 | ↑2 | @Build cutover D-2 |
| Gemini CLI | 1 | — | Replaced by Antigravity CLI |

December's wave of model retirements, promo expirations, and usage pool merges is forcing developers to audit their spending more than their tooling. The instruments are stable — it's the billing that's in flux.
