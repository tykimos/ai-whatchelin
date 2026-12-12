---
title: "One Day After ChatGPT Voice Retired, Copilot's 6-Model Cleanup Is 48 Hours Away"
date: 2026-12-12
lang: en
categories: [news]
tags: [chatgpt, github-copilot, claude-code, cursor, grok-build]
excerpt: "ChatGPT Voice and Custom GPTs disappeared yesterday. Copilot's 6-model removal hits Sunday — admins have this weekend as their last window to prepare."
---

ChatGPT's Advanced Voice and Custom GPTs officially retired yesterday (December 11), and today the ecosystem is absorbing the aftermath. But there's no time to rest — Copilot's 6-model cleanup arrives Sunday (12/14), followed by Claude Code's Sonnet 4.6 and MAI-Code-1.1-Flash deadlines next week.

## ChatGPT: Voice and Custom GPT Retirement Day 1 — A Quiet Transition

Yesterday's retirement of Advanced and Standard Voice modes made GPT-Live the sole voice option in ChatGPT ([OpenAI Help Center](https://help.openai.com/articles/20001638)). OpenAI reports most users had already switched, keeping disruption minimal, though live video and screen sharing remain unavailable in GPT-Live, leaving a gap for power users ([OpenAI Community](https://community.openai.com/t/concern-retirement-of-standard-voice-leaves-users-without-workable-alternatives/1356696)). Custom GPTs also stopped executing — users who relied on them must manually reconfigure their workflows as plugins ([OpenAI Help Center](https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq)). FedRAMP Enterprise workspaces have a grace period until February 11, 2027.

## GitHub Copilot: 6-Model Deprecation D-2 — Last Business Day to Prepare

Six models leave all Copilot experiences on Sunday, December 14 ([GitHub Blog](https://github.blog/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december)). The migration map: Claude Fable 5 → Fable 5.2, Claude Haiku 4.5 → Haiku 5.5, Gemini 3.8 Flash → Gemini 4 Hydrogen, Gemini 4 Argon → Gemini 4 Carbon, Grok 4.6 → Grok 4.7, Kimi K3 → replacement TBA. Today and tomorrow are the last business days for Business and Enterprise admins to verify their replacement model policies. Annual individual subscribers retain Haiku 4.5 access as an exception.

On December 18, MAI-Code-1.1-Flash also retires, with MAI Code 2 Flash as its successor at promotional pricing until May 17, 2027 ([GitHub Blog](https://github.blog/changelog/2026-11-17-upcoming-deprecation-of-mai-code-1-1-flash-in-december)).

## Claude Code: Sonnet 4.6 Deadline D-5

Claude Code's Sonnet 4.6 removal from the model selector is now five days away (December 17) ([Anthropic Support](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list)). Users who haven't switched to Sonnet 5.5 via `/model` should do so this week. Claude Code v2.1.336 continues stable operations, including an HTTPS fallback fix for GitHub plugin updates when SSH isn't configured ([Havoptic](https://www.havoptic.com/r/claude-code-2.1.336/index.md)).

## Cursor: SpaceXAI-Era Climb Hits Day 11

Cursor's popularity score rose to 25, marking its 11th consecutive day of recovery. Post-SpaceXAI acquisition, features like Cursor 2.6 (MCP Apps), Background Agents, and the in-editor code reviewer have settled in, gradually rebuilding community interest ([Cursor Forum](https://forum.cursor.com/c/announcements/11?page=1)).

## Market Pulse

| Tool | Score | Δ | Signal |
|---|---|---|---|
| ChatGPT | 99 | — | Voice + Custom GPT retirement Day 1 |
| Claude Code | 99 | — | Sonnet 4.6 deadline D-5, v2.1.336 stable |
| Codex CLI | 99 | — | Cloud scripting stable |
| GH Copilot | 99 | — | 6-model deprecation D-2 (12/14) |
| Antigravity | 99 | — | Gemini 4 Neon stable |
| Claude AI | 99 | — | Sonnet 4.6 selector removal complete |
| Windsurf | 89 | — | Devin Desktop in stable ops |
| Aider | 68 | — | Maintenance mode |
| Grok Build | 25 | ↑2 | 12-day post-rebrand climb |
| Cursor | 25 | ↑2 | 11-day SpaceXAI-era recovery |
| Gemini CLI | 1 | — | Replaced by Antigravity CLI |

On the second Friday of December, the AI coding tool ecosystem is navigating its densest legacy cleanup period ever. After this weekend's Copilot 6-model removal, Claude Code's Sonnet 4.6 and MAI-Code-1.1-Flash deadlines follow early next week. It's a tense weekend for admins and developers alike.
