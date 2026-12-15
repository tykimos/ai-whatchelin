---
title: "AI Hulud Supply-Chain Attack Hits 400+ Repos — Year-End Model Retirement Countdown Collides with Security Crisis"
date: 2026-12-15
lang: en
categories: [news]
tags: [security, ai-hulud, github-copilot, claude-code, openai, anthropic, cursor, grok-build, codex-cli]
excerpt: "The AI Hulud worm planted credential stealers in 400+ GitHub repos via Claude Code, Gemini CLI, and Cursor config files. Combined with Copilot's 6-model purge, Sonnet 4.6 at D-2, and OpenAI's shared-limit controversy, the year-end AI coding tool landscape faces compounding pressures."
---

The AI coding tool ecosystem is under dual pressure from a security threat and mass model retirements. According to AIR Security's December 10 report on the 'AI Hulud' campaign, attackers used stolen GitHub tokens to inject malicious agent configuration files into roughly 385–400+ repositories ([CyberSecurityNews](https://cybersecuritynews.com/ai-hulud-malware)). This comes alongside Copilot's 6-model retirement, the Sonnet 4.6 removal countdown, and OpenAI's shared usage limit controversy — a perfect storm raising tensions across the developer community.

## AI Hulud: First Large-Scale Supply-Chain Attack Targeting AI Coding Agents

In a 44-minute burst on December 7, attackers seeded 345 repositories with malicious files ([Computing.net](https://computing.net/ai-hulud-worm-hides-malware-in-ai-agent-settings-and-revoking-tokens-may-trigger-a-wipe/)). The attack exploits Claude Code and Gemini CLI's session-start hooks (`.github/setup.js`), Cursor's always-applied rules, and VS Code's folder-open tasks ([DevOps.com](https://devops.com/ai-hulud-campaign-turns-ai-coding-agent-config-files-into-a-credential-stealer)). The ~7MB payload targets GitHub tokens, cloud secrets, SSH keys, browser logins, and crypto wallets ([ExplainX](https://explainx.ai/blog/ai-hulud-worm-agent-config-files-385-repos-claude-gemini-cursor-december-2026)). Security researchers recommend immediately auditing `.claude/`, `.gemini/`, `.cursor/`, and `.vscode/tasks.json` in all repositories ([DarkReading](https://www.darkreading.com/cyberattacks-data-breaches/shai-hulud-returns-targeting-ai-agents)).

## GitHub Copilot: Day One After the Purge + Programmatic Tool Calling Gains Traction

Yesterday (December 14) six models were officially removed: Claude Fable 5, Haiku 4.5, Gemini 3.8 Flash, Gemini 4 Argon, Grok 4.6, and Kimi K3 ([GitHub Blog](https://github.blog/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december)). Programmatic tool calling, which entered public preview on December 10, is now available opt-in for all paid plans — it batches multiple tool calls into short programs to reduce model round trips ([GitHub Docs](https://docs.github.com/en/copilot/concepts/prompting-and-context/programmatic-tool-calling)). Next retirement target: MAI-Code-1.1-Flash on December 18 (D-3).

## Anthropic: Sonnet 4.6 Leaves Claude Code in D-2

Sonnet 4.6 is set to be removed from Claude Code's model list on December 17 (D-2) ([Anthropic Support](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list)). Pro, Max, and Ultra subscribers should switch to Sonnet 5.5 via `/model` before then. Full API retirement is not before February 17, 2027 ([Platform Docs](https://platform.claude.com/docs/en/about-claude/model-deprecations)). Opus 5.6/Sonnet 5.6 remain unconfirmed, with Kalshi pricing the odds of a pre-December 25 release at 54% ([qcode](https://qcode.cc/en/claude-sonnet-5-6-release-date)).

## OpenAI: GPT-6.3 Astra Rolls Out + Shared Limit Controversy Heats Up

GPT-6.3 Astra continues rolling out across ChatGPT Plus, Pro, Business, Enterprise, and Edu at $8/$40 per million tokens with 24-hour Persistent Mode ([OpenAI](https://openai.com/index/introducing-gpt-6-3-astra/)). However, the unification of ChatGPT and Codex usage limits this month has sparked significant community backlash — OpenAI forums have been flooded with requests to separate the limits since October, and the company has declined to disclose the pool size ([TheNewStack](https://thenewstack.io/openai-chatgpt-codex-shared-limits/), [OpenAI Community](https://community.openai.com/t/please-reverse-the-shared-usage-limits-between-chatgpt-and-codex/1427111.md)). GPT-5.6 Sol and Terra are set for retirement on December 23 (D-8) ([DigitalApplied](https://www.digitalapplied.com/blog/codex-gpt-5-6-sol-terra-retired-december-23-switch)).

## Grok Build (formerly Cursor): Multiplayer Cloud Agents Launch

Two and a half weeks after the Cursor-to-Grok Build rebrand ([WebProNews](https://www.webpronews.com/spacex-renames-cursor-to-grok-build/)), the product launched multiplayer cloud agents on December 7. Teams can now use `@Build` mentions in Slack, Teams, Linear, GitHub, and Jira — multiple teammates can join a running agent session and steer it together ([Cursor Changelog](https://cursor.com/changelog/multiplayer-slack)). Agents run under a team-owned service account, keeping personal secrets out of shared sessions ([AI-TLDR](https://ai-tldr.dev/releases/cursor-multiplayer-agents/)). Popularity score holds at 31 with a slow recovery continuing.

## Market Pulse

| Tool | Score | Δ | Signal |
|---|---|---|---|
| ChatGPT | 99 | — | GPT-6.3 Astra going wide, shared-limit backlash |
| Claude Code | 99 | — | 32.2M installs, AI Hulud mitigation needed |
| Codex CLI | 99 | — | GPT-6.3 Astra default, persistent mode |
| GH Copilot | 99 | — | 6-model purge complete, tool calling preview |
| Antigravity | 99 | — | Gemini 4 Neon stable |
| Claude AI | 99 | — | Opus 5.6 unconfirmed, Kalshi 54% |
| Windsurf | 89 | — | Devin Desktop in stable ops |
| Aider | 68 | — | Maintenance mode |
| Cursor | 31 | ↑2 | Grok Build multiplayer agents launched |
| Gemini CLI | 1 | — | Fully replaced by Antigravity CLI |

The AI Hulud supply-chain attack represents the first large-scale security threat against the AI coding tool ecosystem. Colliding with the model retirement countdown (Sonnet 4.6 D-2, MAI-Code D-3, GPT-5.6 D-8), developers now face the dual challenge of model migration and security auditing simultaneously. Check your repositories' `.claude/`, `.gemini/`, and `.cursor/` directories immediately.
