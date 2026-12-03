---
title: "12월의 세 가지 데드라인 — Copilot 모델 퇴역, @Build 전환, 토큰 풀 통합이 동시에 몰려온다"
date: 2026-12-03
lang: ko
categories: [news]
tags: [github-copilot, grok-build, openai, codex, claude-code, anthropic]
excerpt: "12월 7일 @Build 전환, 12월 14일 Copilot 6개 모델 퇴역, 12월 18일 MAI-Code-1.1-Flash 퇴역 — 15일 안에 세 가지 대형 마이그레이션이 겹친다. 한편 OpenAI의 ChatGPT-Codex 토큰 풀 통합도 이달 시행되며 개발자 반발이 계속된다."
---

12월 첫째 주, AI 코딩 도구 생태계에 조용하지만 긴장감 넘치는 카운트다운이 시작됐다. 향후 15일 안에 세 가지 대형 마이그레이션 데드라인이 겹치며, 엔터프라이즈 팀과 개인 개발자 모두 준비에 나서야 한다.

## 12월 7일: @Cursor → @Build 전환

SpaceX가 11월 30일 Cursor를 Grok Build로 리브랜딩한 데 이어, 12월 7일부터 Slack, GitHub, Linear, Jira 등에서 @Cursor 태그가 @Build로 전환된다([9to5Mac](https://9to5mac.com/2026/11/30/spacex-gives-cursor-a-new-name-and-faster-interface/)). 아직 @Cursor를 사용 중인 팀은 4일 안에 워크플로를 업데이트해야 한다. Grok Build 점수는 리브랜딩 버즈로 5→7로 소폭 상승했지만, OpenAI 모델 부재와 Grok 락인 우려가 개발자 복귀를 가로막고 있다([Yahoo Finance](https://finance.yahoo.com/technology/ai/articles/cursor-name-gone-spacex-just-180245367.html)).

## 12월 14일: GitHub Copilot 6개 모델 대량 퇴역

GitHub가 12월 14일 Copilot 전 환경에서 Claude Fable 5, Claude Haiku 4.5, Gemini 3.8 Flash, Gemini 4 Argon, Grok 4.6, Kimi K3를 퇴역시킨다([GitHub Changelog](https://github.blog/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december)). 대체 모델(Claude Fable 5.2, Claude Haiku 5.5, Gemini 4 Hydrogen 등)은 Business/Enterprise 고객에게 자동 활성화되지만, 관리자가 글로벌 디폴트를 비활성화한 경우 수동 설정이 필요하다([SmartScope](https://smartscope.blog/en/blog/github-copilot-6-models-deprecated-december-14-2026-2026/)). 연간 개인 구독자는 Claude Haiku 4.5를 계속 사용할 수 있다. 또한 12월 18일에는 MAI-Code-1.1-Flash도 별도로 퇴역되며 MAI Code 2 Flash로 대체된다.

## OpenAI: ChatGPT-Codex 토큰 풀 통합, 반발 지속

12월부터 Plus, Pro, Business 구독자의 ChatGPT와 Codex 사용량이 단일 토큰 예산에서 차감된다([TechRepublic](https://www.techrepublic.com/article/news-chatgpt-codex-shared-usage-limits/)). OpenAI 커뮤니티 포럼에서는 "풀 크기도 공개하지 않으면서 한도를 합치는 건 불합리하다"는 항의가 이어지고 있다([community.openai.com](https://community.openai.com/t/codex-limits-spark-frustration-among-subscribers/1390408)). 무거운 Codex 세션이 ChatGPT 예산을 잠식할 수 있어, 두 도구를 병행하는 개발자에게 실질적 한도 감소가 우려된다.

## 도구 업데이트: Claude Code v2.1.332, Codex CLI v0.172.0

Claude Code는 v2.1.332에서 MCP 서버 스킬 베타와 PreSkillShellCommand 훅을 도입했다([havoptic.com](https://www.havoptic.com/r/claude-code-2.1.332)). Codex CLI는 v0.172.0에서 lazy MCP 시작(첫 사용 시 활성화)과 슬래시 탭 자동완성을 추가했다([codex.danielvaughan.com](https://codex.danielvaughan.com/2026/11/25/codex-cli-v0172-stable-lazy-mcp-startup-slash-tab-complete-bedrock-cross-platform-remote/)).

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | 토큰 풀 통합 시행 임박, 풀 크기 미공개 |
| Claude Code | 99 | — | v2.1.332 MCP 스킬 베타, Managed Agents 베타 |
| Codex CLI | 99 | — | v0.172.0, 공유 한도 논란 지속 |
| Antigravity | 99 | — | 안정 |
| Claude AI | 99 | — | Opus 5.6 연기, ANT IPO 거래 중 |
| GH Copilot | 99 | — | 12/14 퇴역 D-11, 12/18 MAI-Code 퇴역 D-15 |
| Windsurf | 89 | — | Devin Desktop 안정 |
| Aider | 68 | — | 유지보수 모드 |
| Cursor/Grok Build | 7 | ↑2 | @Build 전환 D-4, 리브랜딩 버즈 소폭 상승 |
| Gemini CLI | 1 | — | Antigravity CLI로 대체 완료 |

Grok Build 점수가 소폭 오르고 있지만 여전히 한 자릿수다. 12월의 진짜 관전 포인트는 Copilot 모델 퇴역과 OpenAI 토큰 통합 — 두 거대 플랫폼의 사용자 경험이 동시에 바뀌는 달이다.
