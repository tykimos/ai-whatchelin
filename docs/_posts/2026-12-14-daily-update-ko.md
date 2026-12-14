---
title: "Copilot 모델 6종 퇴역 D-Day — Claude Code 3,220만 설치·비동기 도구 출시, GPT-6.3 Astra 전면 확산"
date: 2026-12-14
lang: ko
categories: [news]
tags: [github-copilot, claude-code, openai, codex, cursor, grok-build, anthropic]
excerpt: "오늘 GitHub Copilot에서 6개 모델이 공식 제거된다. Claude Code는 VS Code 설치 3,220만을 찍었고, Anthropic은 비동기 도구를 GA로 풀었다. GPT-6.3 Astra는 모든 ChatGPT 유료 티어로 확대 중이다."
---

오늘(12월 14일)은 GitHub이 예고한 Copilot 모델 대청소가 실행되는 날이다. Claude Fable 5, Claude Haiku 4.5, Gemini 3.8 Flash, Gemini 4 Argon, Grok 4.6, Kimi K3 — 총 6종이 채팅, 인라인 편집, 에이전트 모드, 코드 완성 전 환경에서 제거된다([GitHub Blog](https://github.blog/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december)). Enterprise·Business 고객에게는 Fable 5.2, Haiku 5.5, Gemini 4 Hydrogen, Gemini 4 Carbon, Grok 4.7이 자동 활성화되지만, Kimi K3의 대체 모델은 아직 미정이다([SmartScope](https://smartscope.blog/en/blog/github-copilot-6-models-deprecated-december-14-2026-2026/)). 개인 연간 구독자는 Haiku 4.5 접근을 유지한다.

## GitHub Copilot: 역대 최대 규모 모델 정리 + 프로그래매틱 도구 호출

한 번에 6종을 제거하는 것은 Copilot 역사상 최대 규모다. 같은 주에 프로그래매틱 도구 호출(programmatic tool calling) 공개 프리뷰(12/10), 이미지 생성 GA(12/10), 코드 리뷰 심각도 필터(12/9), Copilot Evals 공개 프리뷰가 한꺼번에 발표됐다([GitHub Changelog](https://blog.github.com/changelog/?label=copilot)). 프로그래매틱 도구 호출은 Copilot이 짧은 프로그램을 실행해 여러 도구 호출을 한 번에 처리할 수 있게 해 주며, 모든 유료 플랜에서 옵트인 방식으로 사용 가능하다([GitHub Docs](https://docs.github.com/en/copilot/concepts/prompting-and-context/programmatic-tool-calling)). 다음 퇴역 대상은 12월 18일 MAI-Code-1.1-Flash다.

## Claude Code: VS Code 3,220만 설치, Sonnet 4.6 D-3

Claude Code가 VS Code Marketplace에서 3,220만 설치를 기록하며 출시 543일 만에 가장 많이 설치된 AI 코딩 확장 중 하나가 됐다([FourWeekMBA](https://fourweekmba.com/ai-claude-code-reaches-32-2m-vs-code-installs-in-543-days)). Sonnet 4.6의 Claude Code 제거는 12월 17일(D-3)로 예정돼 있으며([Anthropic Support](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list)), Opus 5.6·Sonnet 5.6 출시는 여전히 미확인 상태다 — Kalshi 시장 가격은 12/25 이전 출시 확률을 54%로 보고 있다([qcode](https://qcode.cc/en/claude-sonnet-5-6-release-date)). 현재 라인업은 Fable 5.2, Opus 5.5, Sonnet 5.5, Haiku 5.5로 유지된다.

## Anthropic: 비동기 도구(Async Tools) GA 출시

12월 9일 Anthropic이 Messages API와 Managed Agents에서 비동기 도구를 GA로 풀었다([Anthropic Blog](https://claude.com/blog/async-tools)). 느린 도구 호출(배포, 외부 API 등)이 실행되는 동안 에이전트가 다른 작업을 계속할 수 있어 에이전트 루프 효율이 대폭 개선된다. Claude Opus 4.8 이상 모델에서 사용 가능하며, 세션 생성 시 `async_tools: {"type": "enabled"}`로 활성화한다([Platform Docs](https://platform.claude.com/docs/en/managed-agents/async-tools)). v2.1.337에서는 git URL로 직접 플러그인을 설치하는 기능도 추가됐다([Havoptic](https://www.havoptic.com/r/claude-code-2.1.337)).

## OpenAI: GPT-6.3 Astra 전 티어 확대, 가격 20% 인하

GPT-6.3 Astra가 ChatGPT Plus·Pro·Business·Enterprise·Edu 계정으로 순차 배포 중이다([BeInsure](https://beinsure.com/news/openai-updates-codex-with-gpt-6-3-astra/)). $8/$40/MTok으로 GPT-6.2 Astra 대비 20% 저렴하며, Terminal-Bench 4.1에서 67.3%를 기록해 Claude Fable 5.2(65.8%)를 앞섰다([SD Times](https://sdtimes.com/ai/openai-unveils-gpt-6-3-astra-a-faster-smarter-ai-partner-for-complex-work/)). 24시간 지속 모드(Persistent Mode)가 Codex CLI와 API에 도입돼, 하나의 요청을 수 시간 동안 처리할 수 있다([OpenAI](https://openai.com/index/introducing-gpt-6-3-astra/)). GPT-5.6 Sol·Terra는 12월 23일 퇴역 예정이다([Releasebot](https://releasebot.io/updates/openai)).

## Cursor → Grok Build: 리브랜딩 첫 주 현황

SpaceXSI가 11월 30일 Cursor를 Grok Build로 공식 리브랜딩한 뒤, 12월 7일부터 Slack·GitHub에서 `@Cursor` 대신 `@Build`를 사용하도록 전환됐다([TestingCatalog](https://testingcatalog.com/cursor-becomes-grok-build-with-a-rewritten-agents-window)). 데스크톱 앱의 에이전트 창이 3배 빠르게 재작성됐고, 기존 채팅·접근 권한은 유지된다([WebProNews](https://www.webpronews.com/spacex-renames-cursor-to-grok-build/)). 인기 점수는 29로 느린 회복세가 계속되고 있다.

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | GPT-6.3 Astra 전면 확대 |
| Claude Code | 99 | — | 3,220만 설치, 비동기 도구 GA |
| Codex CLI | 99 | — | GPT-6.3 Astra 기본, v0.177.1 |
| GH Copilot | 99 | — | 모델 6종 퇴역 D-Day, 도구 호출 프리뷰 |
| Antigravity | 99 | — | Gemini 4 Neon 안정 |
| Claude AI | 99 | — | Opus 5.6 지연, Kalshi 54% |
| Windsurf | 89 | — | Devin Desktop 안정 운영 |
| Aider | 68 | — | 유지보수 모드 |
| Cursor | 29 | ↑2 | Grok Build 리브랜딩 첫 주, 느린 회복 |
| Gemini CLI | 1 | — | Antigravity CLI로 대체 완료 |

이번 주는 Copilot 모델 대청소(오늘), Sonnet 4.6(12/17), MAI-Code-1.1-Flash(12/18), GPT-5.6 Sol·Terra(12/23)까지 연쇄 퇴역이 이어지는 올해 가장 밀도 높은 전환기다. Anthropic의 비동기 도구 GA는 에이전트 개발 패러다임을 바꿀 수 있는 조용하지만 중요한 릴리스로, 연말 모델 퇴역 소식에 묻히지 않게 주목할 필요가 있다.
