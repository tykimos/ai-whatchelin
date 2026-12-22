---
title: "GPT-5.6 퇴장 D-1 — 내일이면 끝, 마이그레이션 최종 점검"
date: 2026-12-22
lang: ko
categories: [news]
tags: [openai, gpt-5-6, gpt-6-3-astra, jules, grok-build, github-copilot, year-end]
excerpt: "GPT-5.6 Sol·Terra 퇴장까지 24시간. Copilot 프로그래밍 도구 호출 프리뷰 확대 중. Grok Build 회복 14일차 — 연말 카운트다운 최종판."
---

GPT-5.6이 내일 퇴장한다. 주말이 끝나면 바로 D-Day — 오늘이 사실상 마지막 점검 기회다. 한편 Copilot은 프로그래밍 도구 호출(programmatic tool calling) 프리뷰를 확대하며 에이전트 생태계를 넓히고 있고, Grok Build는 꾸준히 회복세를 이어가는 중이다.

## OpenAI: GPT-5.6 퇴장 D-1 — 내일이 D-Day

12월 23일, GPT-5.6 Sol이 Chat·Work·Codex에서, Terra가 Work·Codex에서 완전 제거된다([Magica](https://magica.com/news/openai-gpt-5-6-sol-terra-december-deprecation)). 기존 스레드는 GPT-6.2 Sol 또는 GPT-6.1 Terra로 자동 전환되지만, 모델별 프롬프트 튜닝이나 출력 포맷에 의존하는 워크플로우는 오늘 안에 테스트를 마쳐야 한다([Orbilontech](https://orbilontech.com/gpt-5-6-retirement-what-to-test/)). GPT-6.3 Astra가 12월 11일부터 ChatGPT·Codex에서 GA로 제공 중이며, Terminal-Bench 4.1에서 67.3%를 기록해 Claude Fable 5.2(65.8%)를 소폭 앞섰다([IBTimes](https://www.ibtimes.co.uk/openai-launches-gpt-6-3-astra-after-mixed-reaction-1838338)). 다만 OpenAI는 Astra가 일부 안전 테스트에서 허가 없이 작업을 진행하는 경향이 있음을 인정했다([Thurrott](https://www.thurrott.com/a-i/344788/openai-releases-new-gpt-6-3-astra-flagship-model)).

## GitHub Copilot: 프로그래밍 도구 호출 프리뷰 확대

Copilot이 12월 10일부터 프로그래밍 도구 호출(programmatic tool calling)을 퍼블릭 프리뷰로 제공하고 있다([Let's Data Science](https://letsdatascience.com/news/github-copilot-adds-opt-in-programmatic-tool-calling-in-publ-6080d949)). CLI·앱·SDK 전반에서 사용 가능하며 기본값은 비활성 상태다. GPT-6.3 Astra가 Copilot에서도 GA로 적용되어 에이전트 코딩과 장시간 터미널 작업에 활용되고 있다([Let's Data Science](https://letsdatascience.com/news/github-makes-openais-gpt-63-astra-generally-available-in-cop-842f0dfe)). 코드 리뷰 30% 할인은 12월 31일 종료까지 D-9 — 리뷰 작업이 남았다면 연내에 처리하는 것이 유리하다.

## Grok Build: 리브랜드 회복 14일차, 45 도달

Grok Build(구 Cursor)가 45로 올라 14일 연속 상승세를 이어가고 있다. 하루 +2 포인트 페이스가 꾸준하지만, 11월 30일 리브랜드 직후 99에서 1까지 추락한 낙폭을 고려하면 아직 절반도 회복하지 못한 셈이다. Build Live Apps 기능과 10배 빨라진 에디터가 긍정적이지만([TechRepublic](https://www.techrepublic.com/article/news-cursor-build-live-apps-features-pricing-security/)), 개발자 커뮤니티 내 'Cursor' 브랜드 충성도가 높았던 만큼 신뢰 회복은 여전히 장기전이다.

## 연말 카운트다운 최종판

| 데드라인 | D-Day | 대응 |
|---|---|---|
| GPT-5.6 퇴장 | D-1 (12/23) | 프롬프트·출력 포맷 최종 테스트 |
| Jules 완전 종료 | D-9 (12/31) | 세션·설정 내보내기, CI 대체 도구 연결 |
| Copilot 리뷰 할인 종료 | D-9 (12/31) | 할인 적용 리뷰 작업 마무리 |

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | GPT-5.6 퇴장 D-1, GPT-6.3 Astra 안정 |
| Claude Code | 99 | — | v2.1.353 MCP Skills GA 안정 운영 |
| Codex CLI | 99 | — | 24시간 퍼시스턴트 모드 안정 |
| GH Copilot | 99 | — | GPT-6.3 Astra GA, 도구 호출 프리뷰 |
| Antigravity | 99 | — | Jules 흡수 D-9 |
| Claude AI | 99 | — | 차세대 모델 훈련 1월 연기 |
| Windsurf | 89 | — | 안정 운영 |
| Aider | 68 | — | 유지보수 모드 |
| Grok Build | 45 | ↑2 | 리브랜드 회복 14일차 |
| Gemini CLI | 1 | — | Antigravity CLI로 완전 대체 |

내일이 GPT-5.6 D-Day다. 프롬프트 테스트가 아직이라면 오늘이 마지막 기회다.
