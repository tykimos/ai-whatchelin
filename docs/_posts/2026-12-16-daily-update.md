---
title: "Copilot Ships Programmatic Tool Calling and Decision Models in One Week — Sonnet 4.6 D-1, Year-End Retirements Peak"
date: 2026-12-16
lang: en
categories: [news]
tags: [github-copilot, anthropic, claude-code, openai, codex-cli, ai-hulud, decision-models, programmatic-tool-calling]
excerpt: "GitHub Copilot shipped programmatic tool calling and Decision Models in the same week, expanding AI coding tools into tool chaining and programmatic judgment simultaneously. Sonnet 4.6 has one day left in Claude Code, Codex CLI has fully switched to GPT-6.3 Astra as default, and Mandiant confirmed AI Hulud spread to 100 internal repositories via a hijacked coding assistant session."
---

GitHub Copilot shipped two major public previews in a single week. On December 10, programmatic tool calling went live across all paid plans, letting the model write short JavaScript programs that chain dependent tool calls, loop over items, and filter large outputs ([GitHub Docs](https://docs.github.com/en/copilot/concepts/prompting-and-context/programmatic-tool-calling)). Two days later, Decision Models followed, enabling yes/no, multiple-choice, and scoring judgments that return probability values in a single pass ([Let's Data Science](https://letsdatascience.com/news/github-copilot-adds-decision-models-in-public-preview-0ecde84f)). AI coding tools are expanding beyond code generation into tool chaining and programmatic judgment simultaneously. Meanwhile, Sonnet 4.6 has one day left in Claude Code, and Codex CLI completed its switch to GPT-6.3 Astra as the default model.

## GitHub Copilot: Programmatic Tool Calling + Decision Models — Two Paradigm Shifts in One Week

Programmatic tool calling, released December 10, lets Copilot write and execute short JavaScript programs that chain multiple tool calls, loop over items, and filter large outputs in a single pass ([GitHub Docs](https://docs.github.com/en/copilot/concepts/prompting-and-context/programmatic-tool-calling)). It is available in the Copilot app, CLI, VS Code, and SDK-built apps, off by default on all paid plans ([GCN](https://gcn.com/github-copilot-lets-write-code-instead/23930/)). Two days later on December 12, GitHub released `gpt-6-luna-decisions` and `microsoft-decision-1-1` decision models across all paid Copilot plans ([FourWeekMBA](https://fourweekmba.com/ai-github-copilot-adds-decision-models-32-questions-per-call/)). The SDK route accepts up to 32 questions per request, while the CLI route has no such cap ([Neoteo](https://neoteo.com/en/github-announces-copilot-decision-models-in-public-preview)). Both features are programmatic-only and do not appear in interactive model pickers. The MAI-Code-1.1-Flash retirement on December 18 (D-2) is also two days away ([GitHub Blog](https://github.blog/changelog/2026-11-17-upcoming-deprecation-of-mai-code-1-1-flash-in-december)).

## Anthropic: Sonnet 4.6 D-1 — Last Day in Claude Code

Today is the last day to select Sonnet 4.6 in Claude Code. On December 17, it will be removed from the model list for Pro, Max, and Ultra plan users, and sessions already running on it may not auto-switch ([Anthropic Support](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list)). Use `/model` to switch to Sonnet 5.5. Full API retirement is not before February 17, 2027, and Team/Enterprise plans retain access for now ([Platform Docs](https://platform.claude.com/docs/en/about-claude/model-deprecations)). Claude Code v2.1.341 (Dec 9) shipped 90 changes including 56 bug fixes — the sandbox now blocks access to saved SSH and cloud logins by default ([Claudekit](https://claudekit.io/en/updates/claude-code-2-1-341/)). Opus 5.6/Sonnet 5.6 remain unconfirmed, with Kalshi pricing pre-December 25 release odds at 54% ([qcode](https://qcode.cc/en/claude-sonnet-5-6-release-date)).

## OpenAI: Codex CLI Defaults to GPT-6.3 Astra

Codex CLI v0.177.3 made GPT-6.3 Astra the default model and added availability on Amazon Bedrock and Google Vertex AI ([Havoptic](https://www.havoptic.com/r/openai-codex-rust-v0.177.3)). Users signing in via ChatGPT need CLI version 0.177.1 or later ([OpenAI Docs](https://learn.chatgpt.com/docs/whats-new/gpt-63-astra)). The GPT-5.6 Sol and Terra retirement on December 23 (D-7) is one week away, and the shared ChatGPT-Codex usage limit controversy remains unresolved ([OpenAI Community](https://community.openai.com/t/please-reverse-the-shared-usage-limits-between-chatgpt-and-codex/1427111.md)).

## AI Hulud: Mandiant Confirms 100 Internal Repos Compromised

The AI Hulud supply-chain attack scope continues to grow. Mandiant reported that an attacker hijacked an active AI coding assistant session and spread Shai-Hulud malware to approximately 100 internal repositories ([DarkReading](https://darkreading.com/cyberattacks-data-breaches/shai-hulud-returns-targeting-ai-agents)). CrowdStrike identified a related campaign, Sandworm_Mode, using 19 malicious npm packages targeting AI coding assistants and CI pipelines. Agent activity looks like normal developer work, making detection with conventional monitoring difficult. Audit `.claude/`, `.gemini/`, `.cursor/`, and `.vscode/tasks.json` in all repositories immediately.

## Market Pulse

| Tool | Score | Δ | Signal |
|---|---|---|---|
| ChatGPT | 99 | — | GPT-6.3 Astra stable, shared limits unresolved |
| Claude Code | 99 | — | Sonnet 4.6 D-1, v2.1.341 sandbox hardening |
| Codex CLI | 99 | — | GPT-6.3 Astra default, Bedrock/Vertex available |
| GH Copilot | 99 | — | Tool calling + decision models preview, MAI-Code D-2 |
| Antigravity | 99 | — | Gemini 4 Neon stable |
| Claude AI | 99 | — | Opus 5.6 unconfirmed, Kalshi 54% |
| Windsurf | 89 | — | Devin Desktop stable ops |
| Aider | 68 | — | Maintenance mode |
| Cursor | 33 | ↑2 | Grok Build multiplayer settling in |
| Gemini CLI | 1 | — | Fully replaced by Antigravity CLI |

Copilot shipping programmatic tool calling and Decision Models in the same week signals AI coding tools expanding beyond code generation into both tool chaining and programmatic judgment simultaneously. Combined with the model retirement rush (Sonnet 4.6 tomorrow, MAI-Code the day after, GPT-5.6 next week) and the ongoing AI Hulud security crisis, developers face a year-end that demands simultaneous migration, security auditing, and adaptation to entirely new tool capabilities.
