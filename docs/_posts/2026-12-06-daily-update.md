---
title: "Grok Build @Build Cutover D-1 — Tomorrow Cursor Disappears for Good"
date: 2026-12-06
lang: en
categories: [news]
tags: [grok-build, github-copilot, claude-code, anthropic, openai, codex-cli]
excerpt: "SpaceX's Cursor-to-Grok Build brand transition completes tomorrow. Copilot adds security scans to code review, and Claude Managed Agents lands on Bedrock."
---

Tomorrow the @Cursor tag vanishes. On December 7, Slack, GitHub, Linear, and Jira all switch to @Build, completing SpaceX's first major brand transition since its August acquisition ([TechRepublic](https://www.techrepublic.com/article/news-cursor-grok-build-changes-existing-users/)). Existing agent sessions and third-party models carry over unchanged, but enterprise teams are watching their automation scripts closely for compatibility ([letsdatascience](https://letsdatascience.com/news/spacexsi-renames-cursor-as-grok-build-rewrites-agents-window-3a1a7912)).

## GitHub Copilot: Two Security Scans Join Code Review

On December 3, Copilot code review gained dependency vulnerability and license compliance scans in public preview ([CostGoat](https://costgoat.com/pricing/github-copilot)). Both are off by default and must be enabled per repository or organization by an admin. They consume additional AI credits. Separately, code review billing switches to organization-default on December 30 ([The Optimist](https://theoptimist.news/github-microsoft-copilot-december-1-billing-changes/)).

## Claude Managed Agents: Live on Bedrock

Claude Managed Agents launched on Amazon Bedrock as a public preview on December 1 ([claude.com](https://claude.com/blog/claude-managed-agents-for-amazon-bedrock)). Prompts, outputs, and session history stay within AWS. There's no separate agent service fee — you pay existing Bedrock Claude model rates. IAM controls access, EventBridge handles scheduling, and AgentCore Gateway connects MCP tools, making enterprise workflow integration significantly easier.

## Anthropic: Sonnet 4.6 Exits D-2, Next Frontier Model in January

Claude Sonnet 4.6 leaves the model selector for Free, Pro, Max, and Ultra plans on December 8 ([noder.ai](https://noder.ai/blog/claude-releases-2026/)). Anthropic has pushed pretraining of its next frontier model to January 2027, citing misuse classifier improvements as a prerequisite ([AppleScoop](https://applescoop.org/story/anthropic-delays-next-claude-model-opus-5-6-pace-frontier-what-we-know)).

## Claude Code v2.1.336: Enterprise Admin Console Integration

Claude Code v2.1.336 shipped December 3 with Enterprise Admin Console hooks and status line integration, Bedrock sign-in, and faster subagent starts ([claudekit](https://claudekit.io/en/updates/claude-code-2-1-336/)). Context percentage display and the base URL passed to managed hooks have changed — existing hook users should verify. Separately, Apple subsidiary Claris released early access to a FileMaker Pro Agentic Development Kit on December 2, enabling Claude Code, Codex, and Grok Build to build and modify FileMaker apps ([9to5Mac](https://9to5mac.com/2026/12/02/you-can-now-build-apps-with-ai-coding-agents-in-filemaker-pro/)).

## Copilot Fusion: Tops the Coding Agent Index

Artificial Analysis's Coding Agent Index v2.0 puts Copilot Fusion Max at 60 points and $5.59 per task — first place by cost-efficiency ([Artificial Analysis](https://artificialanalysis.ai/articles/github-copilot-fusion-orchestrates-anthropic-and-openai-models-to-balance-performance-and-cost)). Claude Code with Opus 5.5 Max scored 62 but costs $11.42 per task. The index equally weights Terminal-Bench 4.0, FrontierCode, and SWE-Atlas-QnA-AA. Worth noting: GitHub funded the evaluation. On Terminal-Bench 4.1 specifically, Copilot Fusion Max achieved a 71.2% resolution rate, 5.4 percentage points ahead of leading frontier models Opus 5.5 and Fable 5.2 ([GitHub Blog](https://github.blog/changelog/2026-11-17-github-copilot-fusion-updates-more-availability-benchmarks-and-models)).

## Market Pulse

| Tool | Score | Δ | Signal |
|---|---|---|---|
| ChatGPT | 99 | — | Token pool merge stable, Sol retirement 12/23 |
| Claude Code | 99 | — | Managed Agents Bedrock preview |
| Codex CLI | 99 | — | v0.173.0 stable |
| GH Copilot | 99 | — | Code review security scans added, Fusion index #1 |
| Antigravity | 99 | — | Gemini 4 Neon stable |
| Claude AI | 99 | — | Sonnet 4.6 exits D-2, next model Jan 2027 |
| Windsurf | 89 | — | Devin Desktop stable ops |
| Aider | 68 | — | Maintenance mode |
| Grok Build | 13 | ↑2 | @Build cutover D-1 |
| Gemini CLI | 1 | — | Replaced by Antigravity CLI |

The eve of the @Build cutover — after tomorrow, Cursor exists only in coding tool history. Meanwhile, Copilot expands into security review and Anthropic deepens its Bedrock agent footprint.
