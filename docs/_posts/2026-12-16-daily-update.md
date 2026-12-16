---
title: "OpenAI Unifies ChatGPT and Codex Usage Pools — Claude Duet Goes GA, Sonnet 4.6 D-1, Year-End Retirements Peak"
date: 2026-12-16
lang: en
categories: [news]
tags: [openai, chatgpt, codex-cli, anthropic, claude-code, claude-duet, github-copilot, ai-hulud, decision-models]
excerpt: "OpenAI merges ChatGPT and Codex into a single usage allowance, formalizing the super-app vision. Claude Duet graduates from research preview to 150+ countries, Sonnet 4.6 has one day left in Claude Code, and Copilot shipped programmatic tool calling plus Decision Models in a single week."
---

OpenAI began rolling out a unified usage pool for ChatGPT and Codex today ([OpenAI Release Notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)). Plus, Pro, and Business subscribers now have conversations and coding tasks drawing from the same allowance. Meanwhile, Anthropic's Claude Duet graduated from research preview to general availability across 150+ countries, and Sonnet 4.6 has one day left in Claude Code before removal.

## OpenAI: ChatGPT + Codex Usage Unified — One Step Closer to Super-App

ChatGPT and Codex now share a single usage allowance, rolling out across mobile, web, and desktop on Plus, Pro, and Business tiers ([OpenAI Release Notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)). Codex remains a separate experience inside the ChatGPT desktop app. On December 14, the separate Chat and Work tabs were also removed — ChatGPT now auto-switches from Instant to higher reasoning on complex tasks ([OpenAI Release Notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)). Community pushback continues over coding tasks eating into conversation limits ([OpenAI Community](https://community.openai.com/t/please-reverse-the-shared-usage-limits-between-chatgpt-and-codex/1427111.md)). Codex CLI v0.178.0 also shipped today, making GPT-6.3 Astra the default model for eligible accounts ([Releasebot](https://releasebot.io/updates/openai/codex)).

## Anthropic: Claude Duet Goes GA + Sonnet 4.6 D-1

Claude Duet left research preview on December 10 ([Anthropic Changelog](https://claude.com/changelog/claude-duet-out-of-research-preview)). It is now available to Pro, Max, Ultra, and Team subscribers in 150+ countries with no waitlist, running on Opus 5.5 ([Digital Trends](https://digitaltrends.com/computing/claude-duet-is-out-of-research-preview-and-open-to-anyone-on-a-paid-plan-in-150-countries)). Team plans will switch it on by default on December 17. On December 14, Claude Design also moved from its standalone surface into the main Claude chat interface ([Parikshit Khanna](https://www.parikshitkhanna.com/post/claude-december-2026-duet-design-auto-router)). Today is the last day to select Sonnet 4.6 in Claude Code — it will be removed from the model list on December 17 ([Anthropic Support](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list)). Use `/model` to switch to Sonnet 5.5.

## GitHub Copilot: Programmatic Tool Calling + Decision Models in One Week

Programmatic tool calling went live on December 10 across all paid plans, letting agents write short JavaScript programs that chain dependent tool calls ([GitHub Docs](https://docs.github.com/en/copilot/concepts/prompting-and-context/programmatic-tool-calling)). Two days later, `gpt-6-luna-decisions` and `microsoft-decision-1-1` decision models followed ([FourWeekMBA](https://fourweekmba.com/ai-github-copilot-adds-decision-models-32-questions-per-call/)). On December 14, six models were retired including Claude Fable 5, Claude Haiku 4.5, and Gemini 4 Argon ([GitHub Blog](https://github.blog/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december)). MAI-Code-1.1-Flash D-2 (12/18) and GPT-5.6 Sol/Terra D-7 (12/23) retirements are imminent.

## AI Hulud: Security Crisis Continues

Mandiant reported an attacker hijacked an AI coding assistant session and spread Shai-Hulud malware to approximately 100 internal repositories ([DarkReading](https://darkreading.com/cyberattacks-data-breaches/shai-hulud-returns-targeting-ai-agents)). Audit `.claude/`, `.gemini/`, `.cursor/`, and `.vscode/tasks.json` in all repositories immediately.

## Market Pulse

| Tool | Score | Δ | Signal |
|---|---|---|---|
| ChatGPT | 99 | — | Codex usage merge rolling out, Chat/Work tabs unified |
| Claude Code | 99 | — | Sonnet 4.6 D-1, Duet GA, Design into main chat |
| Codex CLI | 99 | — | v0.178.0 GPT-6.3 Astra default, plugin search |
| GH Copilot | 99 | — | Tool calling + decision models preview, 6-model retirement |
| Antigravity | 99 | — | Gemini 4 Neon stable |
| Claude AI | 99 | — | Duet GA, Design integration, Opus 5.6 unconfirmed |
| Windsurf | 89 | — | Devin Desktop stable ops |
| Aider | 68 | — | Maintenance mode |
| Cursor | 33 | ↑2 | Grok Build settling in |
| Gemini CLI | 1 | — | Fully replaced by Antigravity CLI |

OpenAI's usage unification formalizes the ChatGPT-Codex "super-app" vision, though the shared-limits controversy remains unresolved. Claude Duet's GA and Design integration signal Anthropic expanding beyond coding into proactive AI agents. The year-end model retirement rush (Sonnet 4.6 tomorrow, MAI-Code the day after, GPT-5.6 next week) and the ongoing AI Hulud security crisis demand simultaneous migration, security auditing, and adaptation.
