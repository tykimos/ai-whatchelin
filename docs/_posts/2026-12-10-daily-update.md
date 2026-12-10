---
title: "ChatGPT Voice Retirement D-1, Codex CLI Opens the Cloud Scripting Era"
date: 2026-12-10
lang: en
categories: [news]
tags: [chatgpt, codex-cli, github-copilot, claude-code, grok-build]
excerpt: "Two ChatGPT Voice modes disappear tomorrow. Codex CLI v0.175.0 lets scripts run Cloud tasks, and Copilot code review now scans for dependency vulnerabilities."
---

In the middle of December's deprecation parade, new features are stacking up just as fast. Tomorrow, ChatGPT's legacy Voice modes become history. Codex CLI just introduced a new paradigm for running Cloud tasks from scripts. And Copilot is layering security scanning into code review as it accelerates its platform expansion.

## ChatGPT: Voice Mode Retirement D-1

Tomorrow (December 11), ChatGPT's Advanced and Standard Voice modes officially retire ([OpenAI Help Center](https://help.openai.com/articles/20001638)). GPT-Live becomes the default automatically, and existing conversation history is preserved ([TechRepublic](https://www.techrepublic.com/article/news-chatgpt-voice-modes-december-11/)). OpenAI says virtually all voice users already use GPT-Live, so the practical impact is limited — but live video and screen sharing remain on Advanced mode only until GPT-Live supports them ([OpenAI Community](https://community.openai.com/t/concern-retirement-of-standard-voice-leaves-users-without-workable-alternatives/1356696)). Custom GPTs also follow a separate retirement process on the same day.

## Codex CLI v0.175.0: `codex exec --cloud` for Scripted Cloud Execution

The headline feature of Codex CLI v0.175.0, released December 9, is `codex exec --cloud` ([Releasebot](https://releasebot.io/updates/openai/codex)). Scripts can now start Cloud tasks, resume existing Cloud threads, and stream results as JSON. Where last week's v0.174.0 opened the door to Cloud chats from the terminal with `codex --cloud`, this release takes the next step: programmatic Cloud task execution for CI/CD pipelines and automation scripts ([BigHatGroup](https://www.bighatgroup.com/blog/codex-weekly-2026-12-07/)).

## GitHub Copilot: Security Scans in Code Review, 17 New MCP Connectors

Copilot code review began offering dependency vulnerability and license compliance scans in public preview on December 3 ([Help Net Security](https://helpnetsecurity.com/2026/12/03/github-pull-request-security-checks)). When a PR adds or updates a package, Copilot checks it against the GitHub Advisory Database and flags risky dependencies. Severity filters were added on December 9 ([GitHub Changelog](https://github.blog/changelog/label/copilot/)). The same week, 17 new services — including Azure DevOps, Trello, and Cypress — became available through GitHub-verified MCP servers in public preview ([GitHub Changelog](https://blog.github.com/changelog/2026-12-03-connect-azure-devops-trello-cypress-and-more-to-copilot/)). Meanwhile, Copilot CLI 1.0.122 landed with mandatory sandbox enforcement for allow-all mode and faster MCP tool availability ([Releasebot](https://releasebot.io/updates/github)). The 6-model deprecation is now D-4 (December 14).

## Claude Code: Sonnet 4.6 Deadline D-7

Claude Code users have one week left before Sonnet 4.6 disappears from the model list on December 17. Use `/model` to switch to Sonnet 5.5 now ([Anthropic Support](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list)). Version 2.1.337 introduced plugin installation by pasting a git URL and background skill execution ([Havoptic](https://www.havoptic.com/r/claude-code-2.1.337)).

## Market Pulse

| Tool | Score | Δ | Signal |
|---|---|---|---|
| ChatGPT | 99 | — | Voice retirement D-1, GPT-Live transition imminent |
| Claude Code | 99 | — | v2.1.337 stable, Sonnet 4.6 CC deadline D-7 |
| Codex CLI | 99 | — | v0.175.0 `exec --cloud` scripted execution |
| GH Copilot | 99 | — | Code review security scans, 6 models retiring D-4 |
| Antigravity | 99 | — | Gemini 4 Neon stable |
| Claude AI | 99 | — | Sonnet 4.6 selector removal D+2 |
| Windsurf | 89 | — | Devin Desktop in stable ops |
| Aider | 68 | — | Maintenance mode |
| Grok Build | 21 | ↑2 | Post-rebrand steady climb, @Build cutover complete |
| Gemini CLI | 1 | — | Replaced by Antigravity CLI |

Deprecations and new features are colliding in the second week of December. Voice retirement tomorrow, Copilot model cleanup Sunday, Claude Code's Sonnet 4.6 deadline next Wednesday — meanwhile, Codex CLI's cloud scripting and Copilot's security scan expansion show these tools evolving into full agent platforms.
