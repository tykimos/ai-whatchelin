---
title: "ChatGPT Voice 퇴역 하루 뒤, Copilot 모델 대청소까지 48시간 — 12월 최대 고비 임박"
date: 2026-12-12
lang: ko
categories: [news]
tags: [chatgpt, github-copilot, claude-code, cursor, grok-build]
excerpt: "ChatGPT Voice·커스텀 GPT가 사라진 지 하루. 일요일 Copilot 모델 6종 제거까지 단 이틀 — 관리자는 이번 주말이 마지막 점검 기회다."
---

ChatGPT의 Advanced Voice와 커스텀 GPT가 어제(12월 11일) 공식 퇴역한 뒤, 오늘은 그 여파를 점검하는 날이다. 하지만 숨 돌릴 틈이 없다 — 이틀 뒤인 일요일(12/14) Copilot 모델 6종 대청소가 대기 중이고, 그 뒤로 Claude Code와 MAI-Code-1.1-Flash 퇴역까지 줄줄이 이어진다.

## ChatGPT: Voice·커스텀 GPT 퇴역 1일 차 — 조용한 전환

어제 Advanced·Standard Voice가 공식 중단되면서 GPT-Live가 유일한 음성 모드가 됐다([OpenAI Help Center](https://help.openai.com/articles/20001638)). OpenAI에 따르면 대부분의 사용자가 이미 GPT-Live를 쓰고 있어 혼란은 최소화된 상황이지만, 라이브 비디오·화면 공유 기능은 아직 GPT-Live에 미구현 상태로 일부 고급 사용자에게 공백이 남아 있다([OpenAI Community](https://community.openai.com/t/concern-retirement-of-standard-voice-leaves-users-without-workable-alternatives/1356696)). 커스텀 GPT 역시 실행이 중단됐으며, 플러그인 전환이 필요한 사용자는 수동 재설정을 완료해야 한다([OpenAI Help Center](https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq)). Enterprise FedRAMP 워크스페이스의 유예 기간은 2027년 2월 11일까지다.

## GitHub Copilot: 모델 6종 퇴역 D-2 — 주말 전 마지막 점검 기회

일요일(12/14) Copilot에서 6개 모델이 제거된다([GitHub Blog](https://github.blog/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december)). Claude Fable 5 → Fable 5.2, Claude Haiku 4.5 → Haiku 5.5, Gemini 3.8 Flash → Gemini 4 Hydrogen, Gemini 4 Argon → Gemini 4 Carbon, Grok 4.6 → Grok 4.7, Kimi K3 → 대체 모델 미정으로 전환된다. Business·Enterprise 관리자는 오늘과 내일이 대체 모델 정책을 미리 활성화할 수 있는 마지막 영업일이다. 연간 구독 개인 사용자는 Haiku 4.5가 예외적으로 유지된다.

12월 18일에는 MAI-Code-1.1-Flash도 퇴역 예정이며, 대체 모델인 MAI Code 2 Flash의 프로모션 가격은 2027년 5월 17일까지 적용된다([GitHub Blog](https://github.blog/changelog/2026-11-17-upcoming-deprecation-of-mai-code-1-1-flash-in-december)).

## Claude Code: Sonnet 4.6 마감 D-5

Claude Code의 Sonnet 4.6 모델 선택기 제거가 12월 17일로 5일 앞이다([Anthropic Support](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list)). `/model` 명령으로 Sonnet 5.5 전환이 아직이라면 이번 주 내로 마무리해야 한다. Claude Code v2.1.336이 SSH 미설정 환경에서 GitHub 플러그인 업데이트 시 HTTPS로 폴백하는 수정사항을 포함해 안정적 운영 중이다([Havoptic](https://www.havoptic.com/r/claude-code-2.1.336/index.md)).

## Cursor: SpaceXAI 시대 상승세 11일째

Cursor의 인기도 점수가 25까지 올라 11일 연속 상승세를 이어가고 있다. SpaceXAI 인수 이후 재정비를 거쳐 Cursor 2.6(MCP Apps), Background Agents, 코드 리뷰어 등 주요 기능이 안착하면서 커뮤니티 관심이 서서히 회복 중이다([Cursor Forum](https://forum.cursor.com/c/announcements/11?page=1)).

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | Voice·커스텀 GPT 퇴역 1일 차 |
| Claude Code | 99 | — | Sonnet 4.6 마감 D-5, v2.1.336 안정 |
| Codex CLI | 99 | — | 클라우드 스크립팅 안정 |
| GH Copilot | 99 | — | 모델 6종 퇴역 D-2 (12/14) |
| Antigravity | 99 | — | Gemini 4 Neon 안정 |
| Claude AI | 99 | — | Sonnet 4.6 선택기 퇴장 완료 |
| Windsurf | 89 | — | Devin Desktop 안정 운영 |
| Aider | 68 | — | 유지보수 모드 |
| Grok Build | 25 | ↑2 | 리브랜딩 후 12일 연속 상승 |
| Cursor | 25 | ↑2 | SpaceXAI 시대 11일 연속 회복 |
| Gemini CLI | 1 | — | Antigravity CLI로 대체 완료 |

12월 둘째 주 금요일, AI 코딩 도구 생태계는 역대 가장 밀도 높은 레거시 정리를 통과 중이다. 이번 주말 Copilot 6종 모델 퇴역을 넘기면, 다음 주 초 Claude Code Sonnet 4.6과 MAI-Code-1.1-Flash까지 연달아 마감된다. 관리자와 개발자 모두에게 긴장의 주말이 될 전망이다.
