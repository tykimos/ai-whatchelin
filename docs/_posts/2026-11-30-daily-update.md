---
title: "D-Day: Sonnet 4.5 Is Gone and Opus 4.8 Fast Mode Dies — Carbon Price Doubles Tomorrow"
date: 2026-11-30
lang: en
categories: [news]
tags: [anthropic, sonnet-4-5, opus-4-8, copilot-carbon, gemini-4-neon, ant-ipo, claude-ship, gpt-6-2, cursor]
excerpt: "Anthropic's double deadline hits today: Sonnet 4.5 is retired and Opus 4.8 fast mode returns errors instead of responses. Tomorrow, Copilot Carbon pricing doubles. Monday morning could be rough for teams that didn't migrate over the weekend."
---

The deadlines that have been counting down all week are here. Sonnet 4.5 stops responding today, Opus 4.8 fast mode breaks with no fallback, and Copilot Carbon's introductory pricing ends tomorrow. Any team that treated the holiday weekend as extra migration time just ran out of it.

## Anthropic D-Day: Sonnet 4.5 Retired, Opus 4.8 Fast Mode Dead

Sonnet 4.5 (`claude-sonnet-4-5-20250929`) is officially retired from the Anthropic API as of today([Anthropic Docs](https://platform.claude.com/docs/en/resources/model-deprecations)). Anthropic gave 61 days' notice — one day above its stated 60-day minimum([Mixed News](https://mixed-news.com/en/anthropic-deprecates-claude-sonnet-4-5-61-days-notice/)). The recommended migration target is Sonnet 5.5, which is 33% cheaper on paper but generates ~30% more tokens due to a new tokenizer, narrowing real savings([CosmicJS](https://www.cosmicjs.com/blog/claude-sonnet-5-5-vs-sonnet-5)).

Separately, Opus 4.8 fast mode is also removed today([Digital Applied](https://www.digitalapplied.com/blog/claude-opus-4-8-fast-mode-ends-november-30)). Unlike previous fast mode removals, requests do not fall back to standard speed — they return errors([Claude Code Docs](https://code.claude.com/docs/en/fast-mode)). Teams relying on fast mode must migrate to Opus 5.5 to keep the speedup([Developers Digest](https://www.developersdigest.tech/blog/claude-opus-4-8-fast-mode-removal-migrate-opus-5-5-2026)). Note: Amazon Bedrock and Google Cloud set their own retirement schedules, so check your platform before assuming the same cutoff applies([Codersera](https://codersera.com/blog/claude-sonnet-4-5-retirement-migration-2026/)).

## Copilot Carbon D-1: Price Doubles Tomorrow

GitHub Copilot's Gemini 4 Carbon introductory pricing ($2/$10 per MTok) doubles to $4/$20 on December 1([eWeek](https://www.eweek.com/news/google-gemini-4-carbon-api-pricing/)). With Gemini 4 Neon now 12 days into GA and optimized for agentic coding, it's emerging as the lower-cost alternative — one analysis estimates Neon at $3 input / $15 output, roughly 25% cheaper than post-hike Carbon([Data Studios](https://www.datastudios.org/post/github-copilot-gemini-4-neon-3-15-per-1m-tokens-not-on-copilot-pro)). The Copilot Fusion 30% model-cost discount also expired today.

## GPT-6.2 Astra Reaches All Paid ChatGPT Users

OpenAI's GPT-6.2 Astra and Sol are now available across ChatGPT Plus, Pro, Business, and Enterprise plans as of November 23([Releasebot](https://releasebot.io/updates/openai/chatgpt)). Astra targets professional work at $8/$40 per MTok while Sol handles everyday tasks at $2/$10. The rollout completes the broader availability that started November 17 in Codex and the API([OpenAI Changelog](https://developers.openai.com/codex/whats-new)).

## Claude Ship Beta: One Week In

Anthropic's Claude Ship, launched November 23, continues its beta rollout — a bundle of AI agents that review, fix, and approve routine pull requests on GitHub([WOWTALE](https://en.wowtale.net/2026/11/25/236159/)). Early adopters are testing it in production repos as Anthropic iterates on the experience during ANT's 11th day trading on the Nasdaq([TechRepublic](https://www.techrepublic.com/article/news-anthropic-ipo-nasdaq-trading-debut/)).

## Market Pulse

| Tool | Score | Δ | Signal |
|---|---|---|---|
| ChatGPT | 99 | — | GPT-6.2 Astra day 13, full rollout complete |
| Claude Code | 99 | — | D-Day Sonnet 4.5 retired, ANT day 11 |
| Codex CLI | 99 | — | v0.171 stable, quiet weekend |
| Antigravity | 99 | — | Google's sole coding agent, steady |
| Claude AI | 99 | — | Sonnet 4.5 D-Day + Opus 4.8 Fast Mode dead |
| GH Copilot | 99 | — | Carbon price doubles D-1, Fusion discount expired |
| Windsurf | 89 | — | Post Devin Desktop transition, stable |
| Aider | 68 | — | Maintenance mode, 44K stars |
| Cursor | 1 | — | OpenAI blackout day 19, 130 days at bottom |
| Gemini CLI | 1 | — | Retired, Antigravity transition done |

Today is the day migration procrastinators have been dreading. Sonnet 4.5 and Opus 4.8 fast mode are gone; Carbon pricing doubles tomorrow. Teams returning from the holiday weekend on Monday face a triple breaking-change Monday if they haven't already updated their configs.
