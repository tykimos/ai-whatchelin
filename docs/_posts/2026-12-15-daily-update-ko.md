---
title: "Copilot 레거시 모델 퇴역 첫날 — Sonnet 4.6 D-2, 연말 대퇴역 카운트다운 본격화"
date: 2026-12-15
lang: ko
categories: [news]
tags: [github-copilot, claude-code, openai, anthropic, cursor, grok-build]
excerpt: "Copilot 6종 모델 퇴역이 완료된 첫 평일. Sonnet 4.6 Claude Code 제거까지 D-2, MAI-Code-1.1-Flash D-3, GPT-5.6 Sol·Terra D-8. 연말 AI 코딩 도구 판도 재편이 가속화되고 있다."
---

어제(12월 14일) GitHub Copilot에서 Claude Fable 5, Claude Haiku 4.5, Gemini 3.8 Flash, Gemini 4 Argon, Grok 4.6, Kimi K3 등 6종의 모델이 공식 제거됐다([GitHub Blog](https://github.blog/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december)). 오늘은 레거시 모델 없는 첫 번째 평일로, Enterprise·Business 고객은 자동 전환된 대체 모델(Fable 5.2, Haiku 5.5, Gemini 4 Hydrogen 등)로 작업하게 된다. Kimi K3의 대체 모델은 여전히 미정이다([SmartScope](https://smartscope.blog/en/blog/github-copilot-6-models-deprecated-december-14-2026-2026/)).

## GitHub Copilot: 퇴역 후 첫날 + 프로그래매틱 도구 호출 프리뷰 확산

6종 동시 퇴역이라는 초유의 정리 작업이 완료되면서, 이번 주의 초점은 12월 10일에 공개 프리뷰로 출시된 프로그래매틱 도구 호출(programmatic tool calling)로 옮겨가고 있다([GitHub Docs](https://docs.github.com/en/copilot/concepts/prompting-and-context/programmatic-tool-calling)). 짧은 프로그램으로 여러 도구 호출을 묶어 모델 왕복을 줄이는 이 기능은 모든 유료 플랜에서 옵트인 방식으로 사용 가능하다. 다음 퇴역 대상은 12월 18일 MAI-Code-1.1-Flash(D-3)다.

## Anthropic: Sonnet 4.6 Claude Code 제거 D-2

Sonnet 4.6이 12월 17일(D-2) Claude Code의 모델 목록에서 제거될 예정이다([Anthropic Support](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list)). Pro·Max·Ultra 플랜 사용자는 `/model` 명령으로 Sonnet 5.5 등으로 전환해야 한다. 12월 8일에 이미 채팅·Cowork 선택기에서 사라진 상태이므로, Claude Code가 마지막 보루다. API에서의 완전 퇴역은 2027년 2월 17일 이후로 예정돼 있다([Platform Docs](https://platform.claude.com/docs/en/about-claude/model-deprecations)). Opus 5.6·Sonnet 5.6 출시 여부는 미확인이며, Kalshi 시장은 12/25 전 출시 확률을 54%로 보고 있다([qcode](https://qcode.cc/en/claude-sonnet-5-6-release-date)).

## OpenAI: GPT-6.3 Astra 확산 계속, GPT-5.6 D-8

GPT-6.3 Astra가 ChatGPT Plus·Pro·Business·Enterprise·Edu로 순차 배포 중이며([BeInsure](https://beinsure.com/news/openai-updates-codex-with-gpt-6-3-astra/)), $8/$40/MTok 가격과 24시간 지속 모드(Persistent Mode)가 핵심 경쟁력이다([OpenAI](https://openai.com/index/introducing-gpt-6-3-astra/)). GPT-5.6 Sol·Terra는 12월 23일(D-8) 퇴역이 예정돼 있으며, Codex 모델 선택기에서는 이미 12월 2일부터 제거된 상태다([DigitalApplied](https://www.digitalapplied.com/blog/codex-gpt-5-6-sol-terra-retired-december-23-switch)).

## Cursor / Grok Build: 느린 회복세 지속

SpaceXSI의 Cursor→Grok Build 리브랜딩 이후 2주 반이 경과했다([WebProNews](https://www.webpronews.com/spacex-renames-cursor-to-grok-build/)). 에이전트 창 재작성과 3배 반응성 개선에도 불구하고, 인기 점수는 31로 느린 회복세가 이어지고 있다. 리브랜딩 혼란이 가라앉으면서 점진적 반등이 기대되지만, Claude Code·Codex CLI와의 격차는 여전히 크다.

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | GPT-6.3 Astra 전면 확대 |
| Claude Code | 99 | — | 32.2M 설치, 비동기 도구 GA 정착 |
| Codex CLI | 99 | — | GPT-6.3 Astra 기본, 지속 모드 |
| GH Copilot | 99 | — | 6종 퇴역 완료, 도구 호출 프리뷰 |
| Antigravity | 99 | — | Gemini 4 Neon 안정 |
| Claude AI | 99 | — | Opus 5.6 미확인, Kalshi 54% |
| Windsurf | 89 | — | Devin Desktop 안정 운영 |
| Aider | 68 | — | 유지보수 모드 |
| Cursor | 31 | ↑2 | Grok Build 리브랜딩 2.5주차, 느린 회복 |
| Gemini CLI | 1 | — | Antigravity CLI로 대체 완료 |

연말 AI 코딩 도구 대퇴역 카운트다운이 본격화됐다. Sonnet 4.6(D-2), MAI-Code-1.1-Flash(D-3), GPT-5.6 Sol·Terra(D-8)가 연쇄적으로 사라지면서 모델 라인업이 급격히 재편될 전망이다. 이 전환기에 개발자들이 가장 주의해야 할 점은 기존 세션의 자동 마이그레이션 여부를 확인하는 것이다 — 특히 Sonnet 4.6 사용자는 `/model`로 직접 전환하지 않으면 세션이 중단될 수 있다.
