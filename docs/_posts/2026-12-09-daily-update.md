---
title: "ChatGPT Voice Retirement D-2, Copilot Model Cleanup D-5 — The Busiest Deprecation Week of the Year"
date: 2026-12-09
lang: en
categories: [news]
tags: [chatgpt, claude, github-copilot, codex-cli, claude-code, windsurf]
excerpt: "Two days until ChatGPT Voice modes retire, five until Copilot drops six models. Sonnet 4.6 left the selector yesterday, and Claude Code users have a second deadline on December 17."
---

The second week of December kicks off with the AI coding ecosystem entering its busiest deprecation stretch of the year. Two ChatGPT Voice modes disappear this Wednesday, six Copilot models retire on Sunday, and Claude Code's Sonnet 4.6 deadline is just over a week away. This is a week about cleaning up legacy, not shipping new features.

## ChatGPT: Voice Mode Retirement D-2, Composer Predictions Go GA

ChatGPT's Advanced and Standard Voice modes officially retire on December 11 ([TechRepublic](https://www.techrepublic.com/article/news-chatgpt-voice-modes-december-11/)). GPT-Live becomes the default, and conversation history is preserved ([Windows Report](https://windowsreport.com/openai-will-retire-chatgpt-advanced-and-standard-voice-in-december-2026/)). Live video and screen sharing continue on Advanced voice until GPT-Live supports those features ([OpenAI Community](https://community.openai.com/t/concern-retirement-of-standard-voice-leaves-users-without-workable-alternatives/1356696)).

Separately, Composer Predictions graduated from beta on December 4, now available to ChatGPT Pro, Business, and Enterprise users in Codex and ChatGPT Work ([ai-tldr.dev](https://ai-tldr.dev/releases/openai-chatgpt-composer-predictions/)). The feature suggests your next message based on conversation context and doesn't consume credits.

## Claude Sonnet 4.6: D+1, and Claude Code's Second Deadline

Yesterday (December 8), Claude Sonnet 4.6 was officially removed from the model selector on Free, Pro, Max, and Ultra plans ([Anthropic Support](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list)). But Claude Code users have a separate deadline — Sonnet 4.6 remains in the model list until December 17, after which it disappears ([Data Studios](https://www.datastudios.org/post/claude-drops-sonnet-4-6-december-8-claude-code-december-17)). Use `/model` to switch to Sonnet 5.5. Team and Enterprise plans are unaffected, and the API retains access until February 17, 2027 ([Anthropic Platform](https://platform.claude.com/docs/en/models/sonnet-4-6/overview)).

## GitHub Copilot: Model Cleanup D-5

Six models are retiring from Copilot on December 14: Claude Fable 5, Claude Haiku 4.5, Gemini 3.8 Flash, Gemini 4 Argon, Grok 4.6, and Kimi K3 ([GitHub Changelog](https://github.blog/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december)). For Business and Enterprise admins, suggested replacements auto-switch — unless a model was explicitly disabled ([ecorpit](https://ecorpit.com/github-copilot-december-2026-model-deprecations-admin-fixes/)). MAI-Code-1.1-Flash follows separately on December 18.

## Claude Code v2.1.335–336: Quiet Improvements

Version 2.1.335, released December 2, expanded MCP, desktop, sign-in, and file preview features alongside stronger hooks and audit tools ([Releasebot](https://releasebot.io/updates/anthropic/claude-code)). The next day, v2.1.336 added an HTTPS fallback for `claude plugin update` on systems without SSH configured ([Havoptic](https://www.havoptic.com/r/claude-code-2.1.336/index.md)).

## Market Pulse

| Tool | Score | Δ | Signal |
|---|---|---|---|
| ChatGPT | 99 | — | Voice retirement D-2, Composer Predictions GA |
| Claude Code | 99 | — | v2.1.336 stable, Sonnet 4.6 CC deadline D-8 |
| Codex CLI | 99 | — | v0.174.0 `--cloud` option in stable ops |
| GH Copilot | 99 | — | 6 models retiring D-5 |
| Antigravity | 99 | — | Gemini 4 Neon stable |
| Claude AI | 99 | — | Sonnet 4.6 selector removal D+1 |
| Windsurf | 89 | — | Devin Desktop v3.16.11 admin browser restrictions |
| Aider | 68 | — | Maintenance mode |
| Grok Build | 19 | ↑2 | Beta expanding, steady climb |
| Gemini CLI | 1 | — | Replaced by Antigravity CLI |

This week is about cleanup, not builds. Voice mode retirement Wednesday, Copilot model deprecation Sunday, and Claude Code's Sonnet 4.6 deadline next Wednesday — legacy options are shrinking fast, and developers need to finalize their migration plans now.
