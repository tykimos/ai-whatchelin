---
title: "오늘부로 Cursor는 없다 — Grok Build @Build 전환 완료"
date: 2026-12-07
lang: ko
categories: [news]
tags: [grok-build, anthropic, claude-code, github-copilot, openai]
excerpt: "12월 7일, Slack·GitHub·Linear·Jira에서 @Cursor가 @Build로 일괄 전환됐다. 내일은 Sonnet 4.6이 Claude 모델 선택기에서 사라지고, 일주일 뒤엔 Copilot 모델 6종이 퇴역한다."
---

오늘 12월 7일, @Cursor 태그가 공식적으로 역사 속으로 사라졌다. Slack·GitHub·Linear·Jira 전반에서 @Build로 일괄 전환이 완료되며, SpaceX의 8월 인수 이후 진행된 Cursor→Grok Build 브랜드 교체가 마무리됐다([DEV Community](https://dev.to/jamilxt/cursor-is-now-grok-build-what-actually-changes-before-december-7-235c)). 코어 에디터 경험과 서드파티 모델 접근은 그대로 유지되지만, 엔터프라이즈 팀은 자동화 스크립트의 @Cursor 참조를 @Build로 변경해야 한다([i10x.ai](https://i10x.ai/news/cursor-is-now-grok-build-what-changes-for-teams-december-7)).

## Anthropic: Sonnet 4.6 모델 선택기 퇴장 D-1

내일(12월 8일) Claude Sonnet 4.6이 Free·Pro·Max·Ultra 플랜의 모델 선택기에서 제거된다([Anthropic 지원](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list)). Claude Code에서는 12월 17일까지 선택 가능하며, API 퇴역은 2027년 2월 17일 이전에는 없다([Anthropic 플랫폼](https://platform.claude.com/docs/en/models/sonnet-4-6/overview)). Anthropic은 Sonnet 5.5를 대체 모델로 권고하고 있으며, 기존 채팅·작업·예약 작업은 자동 전환되지 않으므로 수동 변경이 필요하다.

## GitHub Copilot: 12월 14일 모델 대청소 D-7

일주일 뒤인 12월 14일, Copilot에서 Claude Fable 5·Claude Haiku 4.5·Gemini 3.8 Flash·Gemini 4 Argon·Grok 4.6·Kimi K3 등 6개 모델이 일괄 퇴역한다([GitHub Changelog](https://github.blog/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december)). 대체 모델로는 Claude Fable 5.2·Haiku 5.5·Gemini 4 Hydrogen·Carbon·Grok 4.7이 권고됐으며, Kimi K3는 아직 대체 모델이 지정되지 않았다. Claude Haiku 4.5는 개인 연간 플랜 가입자에 한해 유지된다. 12월 18일에는 MAI-Code-1.1-Flash도 별도 퇴역 예정이다.

## 12월의 테마: 대청소와 통합

이번 주는 AI 코딩 도구 생태계의 "정리의 계절"이다. SpaceX는 Cursor 브랜드를 Grok Build로 완전히 흡수했고, Anthropic은 레거시 모델을 선택기에서 단계적으로 제거하고 있으며, GitHub은 월 단위로 모델을 정리하는 패턴을 올해 내내 반복해 왔다. 사용자 입장에서는 자동화 스크립트 호환성과 모델 마이그레이션이 12월 내내 주요 체크리스트가 될 것이다.

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | ChatGPT·Codex 통합 한도 적용 중 |
| Claude Code | 99 | — | Managed Agents Bedrock 프리뷰, v2.1.336 |
| Codex CLI | 99 | — | v0.174.0 Agent Command Center |
| GH Copilot | 99 | — | 12/14 모델 6종 퇴역 D-7 |
| Antigravity | 99 | — | Gemini 4 Neon 안정 |
| Claude AI | 99 | — | Sonnet 4.6 퇴장 D-1 |
| Windsurf | 89 | — | Devin Desktop 안정 운영 |
| Aider | 68 | — | 유지보수 모드 |
| Grok Build | 15 | ↑2 | @Build 전환 D-Day |
| Gemini CLI | 1 | — | Antigravity CLI로 대체 완료 |

Grok Build가 @Build 전환을 마치며 소폭 상승세를 이어가고 있지만, 여전히 한 자릿수대에서 갓 벗어난 수준이다. 12월 중순까지 Copilot 모델 퇴역과 Sonnet 4.6 제거가 순차적으로 완료되면, 생태계 전반의 모델 라인업이 한층 정리될 전망이다.
