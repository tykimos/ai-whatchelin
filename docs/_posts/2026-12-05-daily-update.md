---
title: "OpenAI Merges ChatGPT and Codex Limits — Your Coding Sessions Now Count Against Your Chat Budget"
date: 2026-12-05
lang: en
categories: [news]
tags: [openai, codex-cli, github-copilot, anthropic, grok-build]
excerpt: "OpenAI unifies usage pools for Plus, Pro, and Business subscribers this month. Meanwhile, Copilot's promotional pricing ends, Anthropic delays its next frontier model, and Grok Build's @Build cutover is two days away."
---

The biggest shift this week isn't a new model — it's how you pay for the ones you already use. OpenAI is merging ChatGPT and Codex into a single shared usage allowance for Plus, Pro, and Business subscribers starting this month ([NewsBytes](https://www.newsbytesapp.com/news/science/openai-merges-chatgpt-codex-limits-for-subscribers-in-december-2026/tldr)). Heavy Codex sessions will now eat into your ChatGPT budget and vice versa, though Instant chat remains exempt ([TechRepublic](https://www.techrepublic.com/article/chatgpt-codex-shared-usage-limits/)). OpenAI has not disclosed the combined pool size or reset schedule, leaving developers guessing about real-world impact. After backlash, the company reversed plans to halve Pro 200 limits, stating "We heard your kind feedback and won't be reducing usage limits for Pro 200" ([OpenAI Community](https://community.openai.com/t/codex-rate-limits-discussion-thread/1378553)).

## Codex CLI v0.173.0: Terminal Gets a Facelift

OpenAI shipped Codex CLI v0.173.0 on December 2, bringing customizable terminal status lines, richer Markdown rendering in the TUI, shared MCP connections across sessions, and a new flag to launch interactive sessions in the cloud ([Releasebot](https://releasebot.io/updates/openai/chatgpt)). The shared MCP feature is particularly notable — developers can now reuse server connections instead of spinning up duplicates per session.

## Copilot Fusion Promo Ends — Standard Rates Apply

GitHub's 30% promotional discount on Copilot Fusion model costs expired on November 30. Starting December 1, all paid Copilot plans are billed at standard per-token AI Credit rates ([The Optimist](https://theoptimist.news/github-microsoft-copilot-december-1-billing-changes/)). The timing is notable: MAI-Code-1.1-Flash retires December 18, pushing teams toward MAI Code 2 at full price.

## Anthropic Pushes Next Model Training to January 2027

Dario Amodei's November 30 essay confirmed that Anthropic is delaying pretraining of its next frontier model to January 2027 ([AppleScoop](https://applescoop.org/story/anthropic-delays-next-claude-model-opus-5-6-pace-frontier-what-we-know)). Speculation sites predict Opus 5.6 as early as December 21, but Anthropic has named no model and given no launch date. The delay covers training a new, more powerful generation — existing Claude models (Fable 5.2, Opus 5.5) remain unaffected.

## GPT-5.6 Sol Retirement: December 23

OpenAI is targeting December 23 to remove GPT-5.6 Sol from Chat, Work, and Codex ([Releasebot](https://releasebot.io/updates/openai)). The model will remain available through Daybreak Blue for users who need continued access. Teams still running Sol-dependent workflows should begin migration to GPT-6.2 Sol now.

## Grok Build: @Build Cutover in 2 Days

The @Cursor to @Build tag transition fires December 7 across Slack, GitHub, Linear, and Jira. Grok Build's slow recovery continues at 11, up 2 points from yesterday, as the platform rebuilds its model ecosystem without OpenAI.

## Market Pulse

| Tool | Score | Δ | Signal |
|---|---|---|---|
| ChatGPT | 99 | — | GPT-6.2 Astra/Sol deployed, token pool merge active |
| Claude Code | 99 | — | Coding Agent Index #1, next model training pushed to Jan |
| Codex CLI | 99 | — | v0.173.0 released, shared limits controversy |
| Antigravity | 99 | — | Gemini 4 Neon stable |
| Claude AI | 99 | — | Opus 5.5 established, ANT stock stabilizing |
| GH Copilot | 99 | — | Fusion promo ended, standard rates apply, MAI Code 2 transition |
| Windsurf | 89 | — | Devin Desktop in-app browser added |
| Aider | 68 | — | Maintenance mode |
| Grok Build | 11 | ↑2 | @Build cutover D-2 |
| Gemini CLI | 1 | — | Replaced by Antigravity CLI |

December's billing shake-ups — OpenAI's shared pool, Copilot's promo expiry, GPT-5.6 Sol's retirement — are forcing developers to audit their usage patterns. The tools themselves aren't changing much, but the economics around them are shifting fast.
