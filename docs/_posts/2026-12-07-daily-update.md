---
title: "Cursor Is Officially Dead — Grok Build @Build Cutover Complete"
date: 2026-12-07
lang: en
categories: [news]
tags: [grok-build, anthropic, claude-code, github-copilot, openai]
excerpt: "December 7: @Cursor tags switch to @Build across Slack, GitHub, Linear, and Jira. Tomorrow Sonnet 4.6 leaves the Claude model selector, and Copilot's 6-model deprecation hits in one week."
---

Today, December 7, the @Cursor tag is officially gone. Slack, GitHub, Linear, and Jira have all switched to @Build, completing SpaceX's Cursor-to-Grok Build brand transition that began after the August acquisition ([DEV Community](https://dev.to/jamilxt/cursor-is-now-grok-build-what-actually-changes-before-december-7-235c)). The core editor experience and third-party model access remain unchanged, but enterprise teams need to update any automation scripts referencing @Cursor to @Build ([i10x.ai](https://i10x.ai/news/cursor-is-now-grok-build-what-changes-for-teams-december-7)).

## Anthropic: Sonnet 4.6 Model Selector Removal D-1

Tomorrow (December 8), Claude Sonnet 4.6 will be removed from the model selector on Free, Pro, Max, and Ultra plans ([Anthropic Support](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list)). Claude Code users keep access until December 17, and the API won't retire the model before February 17, 2027 ([Anthropic Platform](https://platform.claude.com/docs/en/models/sonnet-4-6/overview)). Anthropic recommends Sonnet 5.5 as the replacement — existing chats, tasks, and scheduled tasks won't auto-switch, so manual migration is required.

## GitHub Copilot: December 14 Model Cleanup D-7

In one week, six models leave Copilot: Claude Fable 5, Claude Haiku 4.5, Gemini 3.8 Flash, Gemini 4 Argon, Grok 4.6, and Kimi K3 ([GitHub Changelog](https://github.blog/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december)). Recommended replacements include Claude Fable 5.2, Haiku 5.5, Gemini 4 Hydrogen, Carbon, and Grok 4.7 — Kimi K3 has no designated successor yet. Claude Haiku 4.5 stays available for individual annual plan subscribers. MAI-Code-1.1-Flash retires separately on December 18.

## December's Theme: Cleanup and Consolidation

This week marks the AI coding ecosystem's "cleanup season." SpaceX has fully absorbed the Cursor brand into Grok Build, Anthropic is phasing legacy models out of the selector, and GitHub has maintained a monthly model deprecation cadence all year. For developers, automation script compatibility and model migration are the key checklist items through December.

## Market Pulse

| Tool | Score | Δ | Signal |
|---|---|---|---|
| ChatGPT | 99 | — | ChatGPT + Codex unified limits active |
| Claude Code | 99 | — | Managed Agents Bedrock preview, v2.1.336 |
| Codex CLI | 99 | — | v0.174.0 Agent Command Center |
| GH Copilot | 99 | — | 6 models retiring 12/14, D-7 |
| Antigravity | 99 | — | Gemini 4 Neon stable |
| Claude AI | 99 | — | Sonnet 4.6 exit D-1 |
| Windsurf | 89 | — | Devin Desktop stable ops |
| Aider | 68 | — | Maintenance mode |
| Grok Build | 15 | ↑2 | @Build cutover D-Day |
| Gemini CLI | 1 | — | Replaced by Antigravity CLI |

Grok Build continues its slow climb after the @Build cutover, but it's still barely in double digits. By mid-December, the Copilot model deprecation and Sonnet 4.6 removal will wrap up, leaving the ecosystem's model lineup noticeably tidier.
