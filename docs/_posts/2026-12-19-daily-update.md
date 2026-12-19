---
title: "GPT-5.6 Retirement D-4: Your Year-End Migration Checklist"
date: 2026-12-19
lang: en
categories: [news]
tags: [openai, gpt-5-6, github-copilot, google-jules, grok-build, year-end]
excerpt: "GPT-5.6 Sol and Terra retire in 4 days. Copilot code review discount has 12 days left. Jules shuts down in 12 days. Here's your year-end migration checklist."
---

GPT-5.6 Sol and Terra retire on December 23 — just four days out. The Copilot code review 30% discount runs for 12 more days, and Jules hits its final shutdown in 12. A quiet Friday, but a good time to audit your year-end migration checklist.

## OpenAI: GPT-5.6 Retirement D-4 — What to Check Now

On December 23, GPT-5.6 Sol leaves Chat, Work, and Codex, while GPT-5.6 Terra exits Work and Codex ([Magica](https://magica.com/news/openai-gpt-5-6-sol-terra-december-deprecation)). Existing threads auto-migrate to GPT-6.2 Sol or GPT-6.1 Terra, but any workflows relying on model-specific behavior — custom prompts, system messages, output formatting — need pre-migration testing ([Digital Applied](https://www.digitalapplied.com/blog/codex-gpt-5-6-sol-terra-retired-december-23-switch)). Codex already removed both models from the picker on December 2, so teams that haven't switched should open new threads on the replacement models before the weekend.

## GitHub Copilot: Code Review Discount — 12 Days Left

Four days into the GA launch, the 30% automatic review discount runs through December 31 ([OpenTools](https://opentools.ai/news/ai-tool-updates-december-15-pm-copilot-code-review-max-adaptive)). The catch: automatic reviews don't turn off when the promotion ends — teams that only want the discounted trial should plan to disable the setting before January ([DataStudios](https://www.datastudios.org/post/github-copilot-code-review-30-percent-off-adaptive-december-31-default-january-14)). The default review effort also shifts from Balanced to Adaptive on January 14, which will increase AI credit consumption for organizations that don't opt out.

## Google Jules: D-12 — Export Deadline Approaching

Jules has been read-only since November 11 and shuts down completely on December 31 ([TechRadar](https://techradar.com/pro/google-kills-off-jules-its-ai-coding-agent-which-promised-to-do-all-the-jobs-you-didnt-want-to)). Session data and settings can only be exported before the shutdown, and any CI pipelines calling the Jules API or CLI will also break ([LeanOps Tech](https://leanopstech.com/blog/jules-shutdown-export/)). Google points users to Antigravity as the successor platform, though code and PRs remain in GitHub.

## Year-End Migration Checklist

With overlapping deadlines through the holidays, here's everything in one view:

| Item | Deadline | Action |
|---|---|---|
| GPT-5.6 Sol & Terra retirement | Dec 23 | Test workflows on GPT-6.2 Sol / GPT-6.1 Terra |
| Copilot code review 30% discount | Dec 31 end | Decide whether to keep auto-reviews after promo |
| Jules full shutdown | Dec 31 | Export data, clean up CI pipelines |
| Copilot default review → Adaptive | Jan 14 | Plan for increased credit consumption |

## Grok Build: Slow Recovery Day 10

Grok Build (formerly Cursor) edged up to 39, marking its tenth consecutive day of post-rebrand recovery ([TestingCatalog](https://testingcatalog.com/cursor-becomes-grok-build-with-a-rewritten-agents-window)). The Build Live Apps feature lets users deploy web apps from a prompt ([TechRepublic](https://www.techrepublic.com/article/news-cursor-build-live-apps-features-pricing-security/)), but rebuilding developer community trust after the brand switch is proving to be a longer road.

## Market Pulse

| Tool | Score | Δ | Signal |
|---|---|---|---|
| ChatGPT | 99 | — | GPT-5.6 retirement D-4 |
| Claude Code | 99 | — | Voice beta steady ops |
| Codex CLI | 99 | — | Shared usage pool rollout continuing |
| GH Copilot | 99 | — | Code review GA day 4, discount 12 days left |
| Antigravity | 99 | — | Absorbing Jules, D-12 |
| Claude AI | 99 | — | Steady ops |
| Windsurf | 89 | — | Steady ops |
| Aider | 68 | — | Maintenance mode |
| Cursor | 39 | ↑2 | Grok Build recovery day 10 |
| Gemini CLI | 1 | — | Fully replaced by Antigravity CLI |

A quiet Friday, but year-end retirements and shutdowns are stacking up. Good time to run through the migration checklist before the weekend.
