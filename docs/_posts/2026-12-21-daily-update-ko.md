---
title: "GPT-5.6 퇴장 D-2 — 연말 마이그레이션 최종 점검 주말"
date: 2026-12-21
lang: ko
categories: [news]
tags: [openai, gpt-5-6, gpt-6-3-astra, jules, grok-build, github-copilot, year-end]
excerpt: "GPT-5.6 퇴장까지 48시간. Jules 종료 D-10. 연말 세 개의 마이그레이션 데드라인이 한 주말에 겹친다 — 체크리스트 점검 타이밍이다."
---

GPT-5.6 Sol·Terra가 모레 퇴장한다. Jules 완전 종료까지 열흘, Copilot 코드 리뷰 30% 할인 종료까지 열하루. 세 개의 연말 데드라인이 이번 주말에 한꺼번에 카운트다운에 들어갔다.

## OpenAI: GPT-5.6 퇴장 D-2 — 최종 체크리스트

12월 23일, GPT-5.6 Sol이 Chat·Work·Codex에서, Terra가 Work·Codex에서 완전 제거된다([Magica](https://magica.com/news/openai-gpt-5-6-sol-terra-december-deprecation)). 기존 스레드는 GPT-6.2 Sol 또는 GPT-6.1 Terra로 자동 전환되지만, 모델별 프롬프트 튜닝이나 출력 포맷에 의존하는 워크플로우는 사전 테스트가 필수다([Orbilontech](https://orbilontech.com/gpt-5-6-retirement-what-to-test/)). Codex 모델 선택기에서는 이미 12월 2일부터 제거된 상태이므로, API가 아닌 앱 레벨 의존성 위주로 점검해야 한다([Digital Applied](https://www.digitalapplied.com/blog/codex-gpt-5-6-sol-terra-retired-december-23-switch)). 주말이 지나면 바로 월요일이 D-Day — 오늘·내일이 마지막 테스트 기회다.

## Google Jules: D-10 — 데이터 내보내기 마감 임박

Jules가 11월 11일부터 읽기 전용으로 전환된 뒤, 12월 31일 완전 종료까지 열흘 남았다([TechRadar](https://techradar.com/pro/google-kills-off-jules-its-ai-coding-agent-which-promised-to-do-all-the-jobs-you-didnt-want-to)). 세션 데이터·설정·리포지터리 연결은 종료 전까지만 `Jules Tools` CLI로 내보낼 수 있다([LeanOps Tech](https://leanopstech.com/blog/jules-shutdown-export/)). Jules API·CLI를 호출하는 CI 파이프라인이 있다면 연말 전에 Antigravity 또는 다른 도구로 전환을 완료해야 한다.

## Grok Build: 리브랜드 회복 13일차

Grok Build(구 Cursor)가 43으로 올라 13일 연속 상승세를 이어가고 있다. 하루 +2 포인트의 꾸준한 회복세지만, 리브랜드 전 99에서 1까지 떨어졌던 낙폭을 고려하면 아직 갈 길이 멀다. Build Live Apps 기능이 프롬프트 기반 웹 앱 배포를 가능하게 했지만([TechRepublic](https://www.techrepublic.com/article/news-cursor-build-live-apps-features-pricing-security/)), 개발자 커뮤니티 내 'Cursor' 브랜드 충성도가 높았던 만큼 신뢰 회복은 장기전이 될 전망이다.

## 연말 마이그레이션 체크리스트

이번 주말이 연말 세 가지 마감 전 마지막 작업일이다:

1. **GPT-5.6 → GPT-6.x 전환 (D-2)**: 프롬프트 테스트, 출력 포맷 검증, 자동 전환 후 동작 확인
2. **Jules 데이터 내보내기 (D-10)**: 세션·설정 백업, CI 파이프라인 대체 도구 연결
3. **Copilot 코드 리뷰 할인 활용 (D-11)**: 12월 31일까지 30% 할인이 적용되는 리뷰 작업 처리([alphasignal.ai](https://alphasignal.ai/news/github-ships-gpt-6-3-astra-to-copilot-catching-twice-as-many-code-bugs))

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | GPT-5.6 퇴장 D-2, GPT-6.3 Astra 안정 |
| Claude Code | 99 | — | v2.1.353 MCP Skills GA 안정 운영 |
| Codex CLI | 99 | — | 24시간 퍼시스턴트 모드 안정 |
| GH Copilot | 99 | — | GPT-6.3 Astra GA, 리뷰 할인 D-11 |
| Antigravity | 99 | — | Jules 흡수 D-10 |
| Claude AI | 99 | — | 차세대 모델 훈련 1월 연기 |
| Windsurf | 89 | — | 안정 운영 |
| Aider | 68 | — | 유지보수 모드 |
| Grok Build | 43 | ↑2 | 리브랜드 회복 13일차 |
| Gemini CLI | 1 | — | Antigravity CLI로 완전 대체 |

연말 데드라인이 겹치는 조용한 주말이다. 월요일이 오기 전에 마이그레이션 체크리스트를 완료하자.
