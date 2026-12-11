---
title: "D-Day: ChatGPT Voice·커스텀 GPT 동시 퇴역, 12월 대청소 본격 시작"
date: 2026-12-11
lang: ko
categories: [news]
tags: [chatgpt, openai, github-copilot, claude-code, grok-build]
excerpt: "오늘 ChatGPT의 Advanced·Standard Voice와 커스텀 GPT가 동시에 역사 속으로 사라진다. 일요일에는 Copilot 모델 6종 대청소, 다음 주엔 Claude Code Sonnet 4.6 마감까지 — 12월 퇴역 행렬이 본격화됐다."
---

12월 11일, OpenAI가 예고한 두 가지 퇴역이 동시에 실행된다. 오랜 ChatGPT 사용자에게 익숙했던 Voice 모드와 커스텀 GPT가 오늘부로 역사 속으로 사라지며, 뒤이어 Copilot과 Claude Code의 모델 정리까지 줄줄이 대기 중이다. 도구들이 레거시를 걷어내고 차세대 아키텍처로 전환하는 12월 대청소가 본격 시작됐다.

## ChatGPT: Advanced·Standard Voice 퇴역 D-Day

오늘(12월 11일) ChatGPT의 Advanced Voice와 Standard Voice가 공식 퇴역한다([OpenAI Help Center](https://help.openai.com/articles/20001638)). GPT-Live가 기본 모드로 자동 전환되며, 기존 대화 기록은 그대로 보존된다([TechRepublic](https://www.techrepublic.com/article/news-chatgpt-voice-modes-december-11/)). OpenAI에 따르면 Voice 사용자의 거의 전부가 이미 GPT-Live를 쓰고 있어 실질적 혼란은 제한적이지만, 라이브 비디오·화면 공유는 GPT-Live가 지원할 때까지 Advanced 모드에서만 유지되는 점에 유의해야 한다([OpenAI Community](https://community.openai.com/t/concern-retirement-of-standard-voice-leaves-users-without-workable-alternatives/1356696)). 7월 8일 출시된 GPT-Live가 5개월 만에 레거시 2종을 대체하며, OpenAI 보이스 전략의 세대교체가 완료된다.

## 커스텀 GPT: 오늘부터 실행 중단, 플러그인 전환 필수

같은 날 커스텀 GPT도 퇴역한다([OpenAI Help Center](https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq)). 오늘부터 커스텀 GPT는 실행이 중단되며, 기존 대화 기록은 열람 가능하지만 새 대화는 불가능하다. OpenAI는 플러그인으로의 마이그레이션을 권장하고 있으며, 커스텀 액션은 자동 이전되지 않으므로 수동 재설정이 필요하다. FedRAMP 및 승인된 Enterprise 워크스페이스는 2027년 2월 11일까지 유예 기간이 적용된다.

## GitHub Copilot: 모델 6종 퇴역 D-3, MAI-Code-1.1-Flash는 D-7

12월 14일(일요일) Copilot에서 6개 모델이 제거된다([GitHub Blog](https://github.blog/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december)). Claude Fable 5 → Fable 5.2, Claude Haiku 4.5 → Haiku 5.5, Gemini 3.8 Flash → Gemini 4 Hydrogen, Gemini 4 Argon → Gemini 4 Carbon, Grok 4.6 → Grok 4.7, Kimi K3 → 대체 모델 미정으로 전환된다. 연간 구독 개인 사용자의 경우 Haiku 4.5는 예외적으로 유지된다. Enterprise·Business 고객은 관리자가 대체 모델 정책을 미리 활성화해 두는 것이 권장된다.

여기서 끝이 아니다. 12월 18일에는 MAI-Code-1.1-Flash도 모든 Copilot 경험에서 퇴역한다([GitHub Blog](https://github.blog/changelog/2026-11-17-upcoming-deprecation-of-mai-code-1-1-flash-in-december)). 대체 모델은 MAI Code 2 Flash이며, 프로모션 가격은 2027년 5월 17일까지 유지된다. 12월 셋째 주까지 Copilot에서만 총 7개 모델이 사라지는 셈이다.

## Claude Code: Sonnet 4.6 마감 D-6

Claude Code의 Sonnet 4.6 모델 선택기 제거가 12월 17일로 6일 앞으로 다가왔다([Anthropic Support](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list)). `/model` 명령으로 Sonnet 5.5 전환이 아직이라면 이번 주 내로 완료해야 한다.

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | Voice·커스텀 GPT 동시 퇴역 D-Day |
| Claude Code | 99 | — | Sonnet 4.6 마감 D-6, v2.1.337 안정 |
| Codex CLI | 99 | — | v0.175.0 클라우드 스크립팅 안정 |
| GH Copilot | 99 | — | 모델 6종 퇴역 D-3 (12/14) |
| Antigravity | 99 | — | Gemini 4 Neon 안정 |
| Claude AI | 99 | — | Sonnet 4.6 선택기 퇴장 완료 |
| Windsurf | 89 | — | Devin Desktop 안정 운영 |
| Aider | 68 | — | 유지보수 모드 |
| Grok Build | 23 | ↑2 | 리브랜딩 후 10일 연속 상승 |
| Gemini CLI | 1 | — | Antigravity CLI로 대체 완료 |

오늘 하루에만 ChatGPT에서 Voice 2종과 커스텀 GPT가 동시에 퇴역하며, 3일 뒤 Copilot 모델 6종 대청소(12/14), 6일 뒤 Claude Code Sonnet 4.6 마감(12/17), 7일 뒤 Copilot MAI-Code-1.1-Flash 추가 퇴역(12/18)까지 — 12월 둘째·셋째 주는 AI 코딩 도구 역사상 가장 밀도 높은 레거시 정리 기간이 되고 있다.
