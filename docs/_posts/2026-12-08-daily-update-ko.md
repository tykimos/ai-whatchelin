---
title: "Sonnet 4.6, 오늘부로 모델 선택기에서 퇴장 — 12월 대청소 본격 시작"
date: 2026-12-08
lang: ko
categories: [news]
tags: [anthropic, claude, chatgpt, github-copilot, grok-build]
excerpt: "12월 8일, Claude Sonnet 4.6이 Free·Pro·Max·Ultra 플랜 모델 선택기에서 사라졌다. ChatGPT는 한 주 만에 4가지 소비자 기능을 쏟아냈고, Copilot 모델 대청소까지 6일 남았다."
---

오늘 12월 8일, Anthropic이 예고한 대로 Claude Sonnet 4.6이 Free·Pro·Max·Ultra 플랜의 모델 선택기에서 공식 제거됐다([Anthropic 지원](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list)). Anthropic은 Sonnet 5.5를 대체 모델로 권고하고 있으며, 기존 채팅을 이어갈 경우 자동으로 Sonnet 5.5 또는 사용자 기본 모델로 전환된다. Claude Code에서는 12월 17일까지, API에서는 2027년 2월 17일까지 Sonnet 4.6을 계속 사용할 수 있다([Anthropic 플랫폼](https://platform.claude.com/docs/en/models/sonnet-4-6/overview)).

## ChatGPT: 한 주간 소비자 기능 4종 연타

OpenAI가 이번 주 ChatGPT에 연달아 소비자 기능을 추가했다([ChatGPT 릴리스 노트](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)). 12월 1일에는 영화 상영시간 검색과 기프트카드 직접 구매 기능이, 12월 2일에는 영업·마케팅 담당자를 위한 Sales Cloud와 Marketing Cloud가, 12월 3일에는 세금 신고 준비를 돕는 Tax Checkup이 추가됐다. 또한 12월 11일에는 ChatGPT Voice에서 Advanced·Standard 모드가 퇴역 예정이다([ChatGPT 릴리스 노트](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)).

## GitHub Copilot: 모델 대청소 D-6

12월 14일 Copilot 모델 6종 퇴역까지 6일 남았다. Claude Fable 5·Claude Haiku 4.5·Gemini 3.8 Flash·Gemini 4 Argon·Grok 4.6·Kimi K3이 대상이며, MAI-Code-1.1-Flash는 12월 18일 별도 퇴역 예정이다([GitHub Changelog](https://github.blog/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december)). 대체 모델로는 Claude Fable 5.2·Haiku 5.5·Gemini 4 Hydrogen·Carbon·Grok 4.7이 권고됐다.

## Grok Build: @Build 전환 이후 첫 영업일

어제 @Cursor→@Build 태그 전환이 완료된 후 첫 영업일이다([DEV Community](https://dev.to/jamilxt/cursor-is-now-grok-build-what-actually-changes-before-december-7-235c)). 인기도 점수는 17로 소폭 상승(↑2)했지만, 엔터프라이즈 자동화 스크립트 업데이트가 이번 주 안으로 마무리되어야 하는 상황이다.

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | 소비자 기능 4종 연타, Voice 모드 퇴역 D-3 |
| Claude Code | 99 | — | v2.1.336 안정, Managed Agents Bedrock 프리뷰 |
| Codex CLI | 99 | — | v0.174.0 Agent Command Center |
| GH Copilot | 99 | — | 12/14 모델 6종 퇴역 D-6 |
| Antigravity | 99 | — | Gemini 4 Neon 안정 |
| Claude AI | 99 | — | Sonnet 4.6 모델 선택기 퇴장 D-Day |
| Windsurf | 89 | — | Devin Desktop 안정 운영 |
| Aider | 68 | — | 유지보수 모드 |
| Grok Build | 17 | ↑2 | @Build 전환 후 첫 영업일 |
| Gemini CLI | 1 | — | Antigravity CLI로 대체 완료 |

Sonnet 4.6 퇴장으로 Anthropic의 레거시 정리가 본격 시작됐다. 다음 주 Copilot 모델 대청소(12/14)와 ChatGPT Voice 모드 종료(12/11)까지 연달아 예정되어 있어, 12월 중순까지 AI 코딩 도구 생태계의 모델 라인업이 대폭 간소화될 전망이다.
