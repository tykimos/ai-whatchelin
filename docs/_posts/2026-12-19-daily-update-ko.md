---
title: "GPT-5.6 퇴역 D-4, 연말 대이동 체크리스트"
date: 2026-12-19
lang: ko
categories: [news]
tags: [openai, gpt-5-6, github-copilot, google-jules, grok-build, year-end]
excerpt: "GPT-5.6 Sol·Terra 퇴역까지 4일. Copilot 코드 리뷰 할인 잔여 12일. Jules 완전 종료까지 12일. 연말 마이그레이션 체크리스트를 정리한다."
---

12월 23일 GPT-5.6 Sol·Terra 퇴역이 4일 앞으로 다가왔다. Copilot 코드 리뷰 30% 할인은 12일, Jules 완전 종료는 12일 남았다. 조용한 하루지만, 연말 마이그레이션 대비를 점검하기에 좋은 타이밍이다.

## OpenAI: GPT-5.6 퇴역 D-4 — 지금 확인해야 할 것

12월 23일이면 GPT-5.6 Sol이 Chat·Work·Codex에서, GPT-5.6 Terra가 Work·Codex에서 사라진다([Magica](https://magica.com/news/openai-gpt-5-6-sol-terra-december-deprecation)). 기존 스레드는 GPT-6.2 Sol 또는 GPT-6.1 Terra로 자동 전환되지만, 커스텀 프롬프트나 시스템 메시지에서 모델 특성에 의존하는 워크플로가 있다면 사전 테스트가 필수다([Digital Applied](https://www.digitalapplied.com/blog/codex-gpt-5-6-sol-terra-retired-december-23-switch)). Codex에서는 이미 12월 2일부터 모델 선택기에서 제외된 상태이므로, 아직 전환하지 않은 팀은 주말 전에 새 스레드를 열어 호환성을 확인해야 한다.

## GitHub Copilot: 코드 리뷰 할인 잔여 12일

12월 15일 GA 이후 4일째, 30% 할인은 12월 31일까지 유효하다([OpenTools](https://opentools.ai/news/ai-tool-updates-december-15-pm-copilot-code-review-max-adaptive)). 주의할 점은 프로모션 종료 후에도 자동 리뷰 설정이 꺼지지 않는다는 것이다 — 할인 기간에만 사용하려는 팀은 1월 전에 설정을 되돌려야 한다([DataStudios](https://www.datastudios.org/post/github-copilot-code-review-30-percent-off-adaptive-december-31-default-january-14)). 1월 14일부터는 기본 리뷰 수준이 Balanced에서 Adaptive로 변경되어 AI 크레딧 소비가 늘어날 수 있다.

## Google Jules: 종료 D-12 — 데이터 내보내기 마감 임박

Jules는 11월 11일부터 읽기 전용이며 12월 31일 완전 종료된다([TechRadar](https://techradar.com/pro/google-kills-off-jules-its-ai-coding-agent-which-promised-to-do-all-the-jobs-you-didnt-want-to)). 세션 데이터·설정 내보내기는 종료 전까지만 가능하고, Jules API나 CLI를 호출하는 CI 파이프라인도 함께 끊긴다([LeanOps Tech](https://leanopstech.com/blog/jules-shutdown-export/)). Google은 Antigravity를 후속 플랫폼으로 안내하고 있지만, 코드와 PR은 GitHub에 그대로 남는다.

## 연말 마이그레이션 체크리스트

연말연시 사이에 겹치는 변경 사항이 많아, 한눈에 보는 체크리스트로 정리했다.

| 항목 | 기한 | 조치 |
|---|---|---|
| GPT-5.6 Sol·Terra 퇴역 | 12월 23일 | GPT-6.2 Sol / GPT-6.1 Terra로 전환 테스트 |
| Copilot 코드 리뷰 30% 할인 | 12월 31일 종료 | 프로모션 후 자동 리뷰 설정 해제 여부 결정 |
| Jules 완전 종료 | 12월 31일 | 데이터 내보내기, CI 파이프라인 정리 |
| Copilot 기본 리뷰 → Adaptive | 1월 14일 | 크레딧 소비 증가 대비 |

## Grok Build: 느린 회복세 10일차

Grok Build(구 Cursor)가 39로 소폭 상승하며 리브랜딩 이후 회복세 10일차를 기록했다([TestingCatalog](https://testingcatalog.com/cursor-becomes-grok-build-with-a-rewritten-agents-window)). Build Live Apps 기능으로 프롬프트만으로 웹앱을 배포할 수 있게 됐지만([TechRepublic](https://www.techrepublic.com/article/news-cursor-build-live-apps-features-pricing-security/)), 개발자 커뮤니티의 브랜드 신뢰 회복에는 시간이 더 필요한 모양새다.

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | GPT-5.6 퇴역 D-4 |
| Claude Code | 99 | — | 음성 베타 안정 운영 |
| Codex CLI | 99 | — | 통합 사용량 풀 전환 완료 중 |
| GH Copilot | 99 | — | 코드 리뷰 GA 4일차, 할인 잔여 12일 |
| Antigravity | 99 | — | Jules 흡수 D-12 |
| Claude AI | 99 | — | 안정 운영 |
| Windsurf | 89 | — | 안정 운영 |
| Aider | 68 | — | 유지보수 모드 |
| Cursor | 39 | ↑2 | Grok Build 회복세 10일차 |
| Gemini CLI | 1 | — | Antigravity CLI로 대체 완료 |

조용한 금요일이지만 연말 퇴역·종료 일정이 겹쳐 있다. 주말 전에 마이그레이션 체크리스트를 한 번 훑어볼 타이밍이다.
