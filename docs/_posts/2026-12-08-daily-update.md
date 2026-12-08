---
title: "Claude Code v2.1.337 Brings Git Plugin Installs; AWS Kiro Crew Enters the Multi-Agent Race"
date: 2026-12-08
lang: en
categories: [news]
tags: [anthropic, claude, claude-code, chatgpt, github-copilot, grok-build, aws, kiro]
excerpt: "Claude Code v2.1.337 ships git-based plugin installs and background skills, AWS unveils Kiro Crew for team-level multi-agent coding, and Sonnet 4.6 officially exits the model selector today."
---

Anthropic released Claude Code v2.1.337 on December 4, adding direct git address support to `/plugin install` — `git@`, `https://`, and `owner/repo` forms all work, with plugins usable immediately after install ([Classmethod](https://dev.classmethod.jp/en/articles/20261205-cc-updates-v2-1-337/)). Skills can now continue running in the background, and the release includes 120 changes with two breaking ones affecting `claude -p` exit codes and `allowedMcpServers` ([ai-tldr.dev](https://ai-tldr.dev/releases/anthropic-claude-code-2-1-337/)).

## Claude Sonnet 4.6: Model Selector Exit Day

December 8 is the day Anthropic removes Claude Sonnet 4.6 from the model selector on Free, Pro, Max, and Ultra plans ([Anthropic Support](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list)). Sonnet 5.5 is the recommended replacement. Claude Code retains access until December 17, and the API won't retire the model before February 17, 2027 ([Anthropic Platform](https://platform.claude.com/docs/en/models/sonnet-4-6/overview)). Active Sonnet 4.6 sessions in Claude Code won't auto-switch — use `/model` to migrate to Sonnet 5.5 before the cutoff ([Anthropic Support](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list)).

## AWS Kiro Crew: Multi-Agent Coding Workspace Goes Team-Level

At AWS re:Invent, Amazon unveiled the shared version of Kiro Crew, where one developer's corrections automatically become skills for the entire team's agents ([About Amazon](https://www.aboutamazon.com/md/news/aws/kiro-crew-shared-ai-agent-enterprise)). The platform coordinates agents via the Agent Client Protocol, with an Activity view showing each agent's plan, tool calls, and approval gates ([InfoQ](https://infoq.com/news/2026/08/kiro-crew-coding-agents)). Over 39,000 Amazon builders adopted it internally within six months, and each crew gets its own identity and inference budget ([TechRepublic](https://techrepublic.com/article/news-aws-shared-kiro-crew)). The main caveat: it runs on the proprietary Kiro CLI, so connecting external agents like Claude Code or Codex requires custom connectors ([InfoWorld](https://www.infoworld.com/article/4204961/awss-kiro-crew-aims-to-turn-ai-coding-agents-into-autonomous-engineering-teams.html)).

## ChatGPT: Voice Mode Retirement D-3

Advanced and Standard voice modes retire from ChatGPT Voice on December 11 ([OpenAI Help](https://help.openai.com/articles/20001638)). GPT-Live becomes the default, and conversation history is preserved ([Windows Report](https://windowsreport.com/openai-will-retire-chatgpt-advanced-and-standard-voice-in-december-2026/)). Live video and screen sharing continue on Advanced voice until GPT-Live supports those features.

## GitHub Copilot: Model Cleanup D-6

Six days until Copilot's December 14 deprecation of Claude Fable 5, Haiku 4.5, Gemini 3.8 Flash, Gemini 4 Argon, Grok 4.6, and Kimi K3. MAI-Code-1.1-Flash follows on December 18 ([GitHub Changelog](https://github.blog/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december)).

## Market Pulse

| Tool | Score | Δ | Signal |
|---|---|---|---|
| ChatGPT | 99 | — | Voice mode retirement D-3, 4 consumer features this week |
| Claude Code | 99 | — | v2.1.337 git plugins + background skills |
| Codex CLI | 99 | — | v0.174.0 `--cloud` option added |
| GH Copilot | 99 | — | 6 models retiring 12/14, D-6 |
| Antigravity | 99 | — | Gemini 4 Neon stable |
| Claude AI | 99 | — | Sonnet 4.6 selector removal D-Day |
| Windsurf | 89 | — | Devin Desktop stable ops |
| Aider | 68 | — | Maintenance mode |
| Grok Build | 17 | ↑2 | First business day post-@Build cutover |
| Gemini CLI | 1 | — | Replaced by Antigravity CLI |

As the first week of December wraps up, cleanup season is in full swing. Sonnet 4.6's exit today, ChatGPT Voice mode retirement (Dec 11), and Copilot's model deprecation (Dec 14) will trim legacy options across the board — while Kiro Crew's arrival signals that multi-agent team workflows are becoming the next frontier in AI-assisted development.
