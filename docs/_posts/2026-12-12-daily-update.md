---
title: "Copilot Fusion Goes GA, Azure Resiliency Agent Arrives — December's Big Reset Accelerates"
date: 2026-12-12
lang: en
categories: [news]
tags: [github-copilot, chatgpt, claude-code, codex-cli, azure, grok-build]
excerpt: "Copilot Fusion hits GA across all plans, Microsoft ships the Azure Resiliency Agent, and Codex CLI flips approvals on by default — all ahead of Sunday's 6-model cleanup."
---

Copilot Fusion just went generally available on every plan, Microsoft connected an Azure Resiliency Agent to Copilot, and Codex CLI shipped v0.176.0 with approvals on by default. With Sunday's 6-model deprecation looming, the tools aren't just shedding legacy — they're simultaneously building their next generation.

## GitHub Copilot: Fusion GA — Automatic Model Routing for All

On December 7, Copilot Fusion became generally available across all Copilot plans ([The Daily Scrum News](https://www.thedailyscrumnews.com/github-copilot-fusion-becomes-generally-available-on-all-copilot-plans/)). Fusion automatically routes each agentic coding turn to the optimal model, workflow, and effort level — developers no longer need to pick models manually. After the 30% promotional discount expired November 30, standard AI Credit billing kicked in December 1 ([The Optimist](https://theoptimist.news/github-microsoft-copilot-december-1-billing-changes/)), making Fusion's cost optimization a key selling point.

Notably, GPT-6.3 Astra was added as the designated model for agentic coding and long-running tasks. Combined with Sunday's 6-model retirement (12/14), Copilot users will see their model landscape reshaped within a single week.

## Azure Resiliency Agent: Infrastructure Gap Detection in Copilot

On December 11, Microsoft launched the Azure Resiliency Agent in limited preview for VS Code and Copilot CLI ([Windows Report](https://windowsreport.com/microsoft-brings-the-new-azure-resiliency-agent-to-github-copilot-for-spotting-infrastructure-gaps)). The agent automatically scans Azure infrastructure configurations for resilience gaps — missing availability zones, unconfigured backups, single points of failure — and surfaces warnings directly in Copilot chat. It's another step in Microsoft's "developer platform all-in-one" strategy of bringing infrastructure security into the code editor.

## Codex CLI v0.176.0: Approvals On by Default

Codex CLI flipped approvals to on-by-default in v0.176.0 (December 10), along with archived chat search ([Tech Insider](https://tech-insider.org/codex-cli-0-163-ai-coding-agents-2026/)). Code execution now requires explicit approval unless developers opt out — a meaningful security hardening. This follows v0.175.0 (December 9), which added running cloud tasks from scripts, making it two back-to-back significant releases. OpenAI's personal AI agent framework "Dots" is also being developed for Codex CLI behind a feature flag ([Testing Catalog](https://www.testingcatalog.com/openai-preparing-to-release-dots-support-for-codex-cli/)).

## Claude Code: Enterprise Admin Console Gets Stronger, Sonnet 4.6 D-5

Claude Code's Enterprise Admin Console received consecutive updates during the first week of December. Hooks and status line are now configurable from the admin console, and an org-wide effort level lock was added on December 8 ([Gradually.ai](https://www.gradually.ai/en/changelogs/claude-code/)). The Sonnet 4.6 model selector removal remains five days away on December 17 ([Anthropic Support](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list)).

## Market Pulse

| Tool | Score | Δ | Signal |
|---|---|---|---|
| ChatGPT | 99 | — | Voice + Custom GPT retirement Day 1, GPT-Live sole |
| Claude Code | 99 | — | Enterprise console hardened, Sonnet 4.6 D-5 |
| Codex CLI | 99 | — | v0.176.0 approvals on by default |
| GH Copilot | 99 | — | Fusion GA + 6-model deprecation D-2 |
| Antigravity | 99 | — | Gemini 4 Neon stable |
| Claude AI | 99 | — | Sonnet 4.6 selector removal complete |
| Windsurf | 89 | — | Devin Desktop in stable ops |
| Aider | 68 | — | Maintenance mode, community fork cecli emerges |
| Grok Build | 25 | ↑2 | 12-day post-rebrand climb |
| Gemini CLI | 1 | — | Replaced by Antigravity, CVE-2026-85259 warning |

Copilot Fusion GA and the Azure Resiliency Agent push GitHub's agentic coding ecosystem up a level. This weekend's 6-model cleanup, followed by Sonnet 4.6 and MAI-Code-1.1-Flash deadlines next week, means December's third week marks the biggest reset the AI coding landscape has seen in months.
