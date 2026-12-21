---
title: "GPT-5.6 Retirement D-2 — The Last Weekend Before Year-End Migration Deadlines"
date: 2026-12-21
lang: en
categories: [news]
tags: [openai, gpt-5-6, gpt-6-3-astra, jules, grok-build, github-copilot, year-end]
excerpt: "48 hours until GPT-5.6 goes dark. Jules shutdown at D-10. Three year-end migration deadlines converge on one weekend — time for a final checklist."
---

GPT-5.6 Sol and Terra retire the day after tomorrow. Jules shuts down in ten days, and the Copilot code review 30% discount expires in eleven. Three year-end deadlines have entered their final countdown this weekend.

## OpenAI: GPT-5.6 Retirement D-2 — Final Checklist

On December 23, GPT-5.6 Sol leaves Chat, Work, and Codex, while Terra exits Work and Codex ([Magica](https://magica.com/news/openai-gpt-5-6-sol-terra-december-deprecation)). Existing threads auto-migrate to GPT-6.2 Sol or GPT-6.1 Terra, but workflows depending on model-specific prompt tuning or output formatting need pre-migration testing ([Orbilontech](https://orbilontech.com/gpt-5-6-retirement-what-to-test/)). The models were already removed from the Codex model picker on December 2, so focus on app-level dependencies rather than API calls ([Digital Applied](https://www.digitalapplied.com/blog/codex-gpt-5-6-sol-terra-retired-december-23-switch)). Monday is D-Day — today and tomorrow are the last testing window.

## Google Jules: D-10 — Export Deadline Approaching

Jules went read-only on November 11 and shuts down completely on December 31, now just ten days away ([TechRadar](https://techradar.com/pro/google-kills-off-jules-its-ai-coding-agent-which-promised-to-do-all-the-jobs-you-didnt-want-to)). Session data, settings, and repository connections can only be exported via the `Jules Tools` CLI before the shutdown ([LeanOps Tech](https://leanopstech.com/blog/jules-shutdown-export/)). Any CI pipelines calling the Jules API or CLI need to be switched to Antigravity or another tool before year-end.

## Grok Build: Rebrand Recovery Day 13

Grok Build (formerly Cursor) climbed to 43, marking its thirteenth consecutive day of post-rebrand recovery. The steady +2 points per day is encouraging, but given the drop from 99 to 1 after the November 30 rebrand, there's still a long way to go. Build Live Apps lets users deploy web apps from a prompt ([TechRepublic](https://www.techrepublic.com/article/news-cursor-build-live-apps-features-pricing-security/)), but rebuilding the developer community's trust in the brand remains a long-term challenge.

## Year-End Migration Checklist

This weekend is the last working window before three deadlines hit:

1. **GPT-5.6 → GPT-6.x transition (D-2)**: Test prompts, verify output formats, confirm behavior after auto-migration
2. **Jules data export (D-10)**: Back up sessions and settings, reconnect CI pipelines to replacement tools
3. **Copilot code review discount (D-11)**: Ship review-heavy work before the 30% discount expires December 31 ([alphasignal.ai](https://alphasignal.ai/news/github-ships-gpt-6-3-astra-to-copilot-catching-twice-as-many-code-bugs))

## Market Pulse

| Tool | Score | Δ | Signal |
|---|---|---|---|
| ChatGPT | 99 | — | GPT-5.6 retirement D-2, GPT-6.3 Astra stable |
| Claude Code | 99 | — | v2.1.353 MCP Skills GA, steady ops |
| Codex CLI | 99 | — | 24-hour persistent mode stable |
| GH Copilot | 99 | — | GPT-6.3 Astra GA, review discount D-11 |
| Antigravity | 99 | — | Absorbing Jules, D-10 |
| Claude AI | 99 | — | Next frontier model training delayed to Jan |
| Windsurf | 89 | — | Steady ops |
| Aider | 68 | — | Maintenance mode |
| Grok Build | 43 | ↑2 | Rebrand recovery day 13 |
| Gemini CLI | 1 | — | Fully replaced by Antigravity CLI |

A quiet weekend with converging deadlines. Finish your migration checklists before Monday.
