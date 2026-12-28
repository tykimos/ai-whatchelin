---
title: "연말 카운트다운 D-2 — Copilot 과금 변경 이틀 앞, Jules 삼일 남았다"
date: 2026-12-28
lang: ko
categories: [news]
tags: [copilot, jules, antigravity, claude, grok-build, cursor, codex-cli, year-end]
excerpt: "Copilot 코드 리뷰 과금 전환까지 이틀, Jules 완전 종료까지 사흘. 연말 데드라인이 임박한 가운데 Grok Build는 59점으로 회복 20일차를 기록했다."
---

2026년의 마지막 주말이다. 화요일(12/30) Copilot 코드 리뷰 과금 변경, 수요일(12/31) Jules 완전 종료, 그리고 새해 첫 주 토요일(1/3) Claude 2x 부스트 종료까지 — AI 코딩 도구의 연말 카운트다운이 본격적으로 시작됐다.

## GitHub Copilot: 코드 리뷰 과금 전환 D-2

12월 30일부터 Copilot 코드 리뷰가 조직(Organization) 과금으로 기본 전환된다([GitHub Blog](https://github.blog/changelog/2026-11-25-copilot-code-review-billing-will-default-to-the-organization)). 별도 설정을 저장하지 않은 Business·Enterprise 조직은 자동으로 조직 과금이 적용되며, AI Credits 유료 사용이 활성화된 경우 비용이 증가할 수 있다. 관리자라면 주말이 지나기 전에 과금 설정을 확인해야 한다. 한편 코드 리뷰 Max·Adaptive 30% 할인도 12월 31일 종료 예정이라([GitHub Blog](https://github.blog/changelog/2026-10-08-copilot-code-review-new-organization-billing-options-and-controls)), 1월부터 비용 구조가 달라진다.

## Jules: D-3, 사실상 마지막 주말

Google Jules가 12월 31일 완전 종료된다([TechRadar](https://techradar.com/pro/google-kills-off-jules-its-ai-coding-agent-which-promised-to-do-all-the-jobs-you-didnt-want-to)). 11월 11일부터 이미 읽기 전용 상태였지만, 12월 31일 이후에는 API·CLI 호출 자체가 중단된다. CI/CD 파이프라인에서 Jules를 호출하는 스크립트가 남아 있다면 이번 주말이 마지막 점검 기회다. Google은 Antigravity CLI를 통한 데이터 내보내기를 안내하고 있으나 자동 마이그레이션은 제공하지 않는다([magica.com](https://magica.com/news/google-jules-coding-agent-shutdown-december-2026)).

## Claude: 2x 부스트 8일차, 잔여 6일

Anthropic의 2x 사용량 부스트가 8일차에 접어들었다. 1월 3일 오후 4시(PT) 종료까지 6일이 남았다([smartscope.blog](https://smartscope.blog/en/blog/claude-2x-usage-limit-ends-january-3-2027-2026/)). 웹·데스크톱·모바일·Claude Code 모든 채널에 적용 중이며, Opus 5.6·Sonnet 5.6이 기본 모델로 작동한 지 7일째다([MacRumors](https://www.macrumors.com/2026/12/21/anthropic-claude-opus-5-6/)). Claude Code는 npm 기준 v2.1.358이 최신이며, 12월 한 달간 19개 릴리스를 기록해 높은 배포 주기를 유지하고 있다([havoptic.com](https://www.havoptic.com/r/claude-code-2.1.354)).

## Grok Build(구 Cursor): 59점, 회복 20일차

Grok Build가 59점을 기록하며 회복 20일차를 맞았다([thenewstack](https://thenewstack.io/spacex-cursor-grok-build/)). 리브랜딩 이후 하루 평균 약 +2포인트 추세가 꾸준히 유지되고 있다. Grok 4.5 기본 모델과 Agents Window 오픈 베타가 사용자 복귀를 이끌고 있으며([distillintelligence](https://www.distillintelligence.com/news/grok-build)), 60점 돌파가 내일 예상된다.

## Antigravity: CLI v1.6.1, Jules 이후를 준비 중

Antigravity CLI가 12월 18일 v1.6.1을 출시해 Agent Plugin 훅과 이미지 전용 프롬프트를 지원하게 됐다([testingcatalog](https://www.testingcatalog.com/cloud-execution-is-coming-to-antigravity-soon/)). Jules 종료 후 Google의 AI 코딩 에이전트 전략은 Antigravity에 집중되며, 클라우드 실행 기능도 곧 출시 예정이라는 언급이 나왔다.

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | 연말 안정, 사운드 생성 정착 |
| Claude Code | 99 | — | Opus 5.6 기본 7일차, 2x 부스트 8일차 |
| Codex CLI | 99 | — | v0.180.0 안정화 |
| GH Copilot | 99 | — | 과금 변경 D-2 |
| Antigravity | 99 | — | Jules 흡수 D-3, CLI v1.6.1 |
| Claude AI | 99 | — | 2x 부스트 계속 |
| Windsurf | 89 | — | Devin Desktop 안정 |
| Aider | 68 | — | 유지보수 모드 |
| Cursor | 59 | ↑2 | Grok Build 회복 20일차 |
| Gemini CLI | 1 | — | Antigravity CLI로 완전 대체 |

연말 D-2. Copilot 과금(12/30), Jules 종료(12/31), 코드 리뷰 할인 종료(12/31), Claude 부스트 종료(1/3) — 관리자에게 이번 주말은 설정 점검의 마지막 기회다. 2027년은 비용 구조가 달라진 상태에서 시작된다.
