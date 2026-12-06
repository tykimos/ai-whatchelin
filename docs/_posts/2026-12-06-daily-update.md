---
title: "Grok Build @Build Cutover D-1 — Tomorrow Cursor Disappears for Good"
date: 2026-12-06
lang: en
categories: [news]
tags: [grok-build, github-copilot, claude-code, anthropic, openai, codex-cli]
excerpt: "SpaceX's Cursor-to-Grok Build brand transition completes tomorrow. Copilot retires 6 models on Dec 14 and adds 17 MCP connectors. OpenAI merges ChatGPT and Codex usage limits."
---

Tomorrow the @Cursor tag vanishes. On December 7, Slack, GitHub, Linear, and Jira all switch to @Build, completing SpaceX's first major brand transition since its August acquisition ([TechRepublic](https://www.techrepublic.com/article/news-cursor-grok-build-changes-existing-users/)). Existing agent sessions and third-party models carry over unchanged, but enterprise teams are watching their automation scripts closely for compatibility ([letsdatascience](https://letsdatascience.com/blog/cursor-is-now-grok-build-openai-models-on-a-countdown)).

## GitHub Copilot: Six Models Retiring December 14

GitHub is deprecating six Copilot models on December 14, including Claude Fable 5, Gemini 3.8 Flash, Grok 4.6, and Kimi K3 ([GitHub Changelog](https://blog.github.com/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december/)). Replacement recommendations are provided for each. Claude Haiku 4.5 is exempt for individual annual plan subscribers ([CASRAI](https://casrai.org/news/github-copilot-december-model-deprecations-2026)). MAI-Code-1.1-Flash retires separately on December 18.

## GitHub Copilot: 17 New MCP Connectors and Security Scans

On December 3, Copilot added 17 more GitHub-verified MCP servers in public preview, including Azure DevOps, Cypress, Trello, and Semgrep ([shattered.io](https://shattered.io/github-copilot-mcp-connectors-eight-added-public-preview-acp-dec-4)). The same day, code review gained dependency vulnerability and license compliance scans in public preview ([CostGoat](https://costgoat.com/pricing/github-copilot)). Server-to-server authentication also went GA, enabling Copilot SDK-built services to use short-lived GitHub App tokens for org-level requests. Code review billing defaults to the organization starting December 30 ([The Optimist](https://theoptimist.news/github-microsoft-copilot-december-1-billing-changes/)).

## OpenAI: ChatGPT and Codex Usage Limits Merge

Starting December 2026, Plus, Pro, and Business subscribers get a single usage limit covering both ChatGPT and Codex ([NewsBytes](https://www.newsbytesapp.com/news/science/openai-merges-chatgpt-codex-limits-for-subscribers-in-december-2026/tldr)). Instant-model chats are excluded from the cap. Codex CLI updated to v0.174.0 (Dec 3) with cloud chat controls, a dockable Agent Command Center, and configurable reasoning summaries ([Releasebot](https://releasebot.io/updates/openai/codex)).

## Claude Managed Agents: Live on Bedrock

Claude Managed Agents launched on Amazon Bedrock as a public preview on December 1 ([claude.com](https://claude.com/blog/claude-managed-agents-for-amazon-bedrock)). Prompts, outputs, and session history stay within AWS. There's no separate agent service fee — you pay existing Bedrock Claude model rates.

## Anthropic: Sonnet 4.6 Exits D-2, Next Frontier Model in January

Claude Sonnet 4.6 leaves the model selector for Free, Pro, Max, and Ultra plans on December 8 ([noder.ai](https://noder.ai/blog/claude-releases-2026/)). Anthropic has pushed pretraining of its next frontier model to January 2027, citing misuse classifier improvements as a prerequisite ([AppleScoop](https://applescoop.org/story/anthropic-delays-next-claude-model-opus-5-6-pace-frontier-what-we-know)). Claude Code v2.1.336 (Dec 3) shipped Enterprise Admin Console hooks, Bedrock sign-in, and faster subagent starts ([claudekit](https://claudekit.io/en/updates/claude-code-2-1-336/)).

## Copilot Fusion: Tops the Coding Agent Index

Artificial Analysis's Coding Agent Index v2.0 puts Copilot Fusion Max at 60 points and $5.59 per task — first place by cost-efficiency ([Artificial Analysis](https://artificialanalysis.ai/articles/github-copilot-fusion-orchestrates-anthropic-and-openai-models-to-balance-performance-and-cost)). Claude Code with Opus 5.5 Max scored 62 but costs $11.42 per task. Worth noting: GitHub funded the evaluation.

## Market Pulse

| Tool | Score | Δ | Signal |
|---|---|---|---|
| ChatGPT | 99 | — | ChatGPT + Codex usage limits merging |
| Claude Code | 99 | — | Managed Agents Bedrock preview, v2.1.336 |
| Codex CLI | 99 | — | v0.174.0 Agent Command Center added |
| GH Copilot | 99 | — | 6 models retiring 12/14, 17 MCP connectors, Fusion index #1 |
| Antigravity | 99 | — | Gemini 4 Neon stable |
| Claude AI | 99 | — | Sonnet 4.6 exits D-2, next model Jan 2027 |
| Windsurf | 89 | — | Devin Desktop stable ops |
| Aider | 68 | — | Maintenance mode |
| Grok Build | 13 | ↑2 | @Build cutover D-1 |
| Gemini CLI | 1 | — | Replaced by Antigravity CLI |

The eve of the @Build cutover — after tomorrow, Cursor exists only in coding tool history. Copilot is running a model cleanup and MCP expansion simultaneously this December, while OpenAI blurs the line between ChatGPT and Codex.
