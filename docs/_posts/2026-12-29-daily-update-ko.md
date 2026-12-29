---
title: "연말 카운트다운 D-1 — Copilot 과금 전환 내일, Grok Build 60점 돌파"
date: 2026-12-29
lang: ko
categories: [news]
tags: [copilot, jules, claude, grok-build, cursor, codex-cli, year-end, antigravity]
excerpt: "Copilot 코드 리뷰 과금 전환까지 하루, Jules 완전 종료까지 이틀. Grok Build가 드디어 60점을 넘어섰고, Codex CLI는 크리스마스에 알파 9연타를 쏟아냈다."
---

2026년의 마지막 월요일이다. 내일(12/30) Copilot 코드 리뷰 과금이 조직 단위로 전환되고, 모레(12/31) Jules가 완전 종료된다. 연말 데드라인의 마지막 직선 구간에 들어선 가운데, Grok Build가 61점을 기록하며 60점 벽을 넘었다.

## GitHub Copilot: 과금 전환 D-1, 관리자 마지막 점검 기회

내일 12월 30일부터 Copilot 코드 리뷰가 조직(Organization) 과금으로 기본 전환된다([GitHub Blog](https://github.blog/changelog/2026-11-25-copilot-code-review-billing-will-default-to-the-organization)). 별도 설정을 저장하지 않은 Business·Enterprise 조직은 자동 적용되며, AI Credits 유료 사용이 활성화된 경우 비용이 증가할 수 있다. 기존 멤버 과금을 유지하려면 Copilot 정책 설정에서 'Member'를 선택해야 한다. 한편 코드 리뷰 Max·Adaptive 30% 할인도 12월 31일 종료라([GitHub Blog](https://github.blog/changelog/2026-10-08-copilot-code-review-new-organization-billing-options-and-controls)), 1월부터는 비용 구조가 완전히 달라진다. 모델 쪽에서는 12월 21일 GPT-Ada 프라이빗 프리뷰가 일부 Business·Enterprise 고객에게 열렸고([letsdatascience](https://letsdatascience.com/news/github-copilot-opens-gpt-ada-private-preview-to-select-custo-a4795b5f)), GPT-6.3 Astra가 11일 GA로 전환된 뒤 에이전틱 코딩 워크플로를 강화하고 있다([letsdatascience](https://letsdatascience.com/news/github-makes-openais-gpt-63-astra-generally-available-in-cop-842f0dfe)). 오늘이 설정을 확인할 수 있는 사실상 마지막 영업일이다.

## Jules: D-2, 내일이 마지막 작업일

Google Jules가 12월 31일 완전 종료된다([TechRadar](https://techradar.com/pro/google-kills-off-jules-its-ai-coding-agent-which-promised-to-do-all-the-jobs-you-didnt-want-to)). 11월 11일부터 읽기 전용이었지만, 12월 31일 이후에는 API·CLI 호출 자체가 불가능해진다. CI/CD 파이프라인에서 Jules를 호출하는 스크립트가 남아 있다면 오늘-내일이 최후의 패치 기회다. Google은 Antigravity CLI를 통한 데이터 내보내기를 안내하지만 자동 마이그레이션은 없다([magica.com](https://magica.com/news/google-jules-coding-agent-shutdown-december-2026)).

## Grok Build(구 Cursor): 61점, 60점 벽 돌파

Grok Build가 61점을 기록하며 리브랜딩 이후 처음으로 60점을 넘었다([thenewstack](https://thenewstack.io/spacex-cursor-grok-build/)). 회복 21일차로, 11월 30일 SpaceX 리브랜딩 직후 1점까지 추락한 뒤 하루 약 +2포인트씩 꾸준히 회복 중이다. Grok 4.5 기본 모델과 Agents Window 오픈 베타가 사용자 복귀를 이끌고 있다([distillintelligence](https://www.distillintelligence.com/news/grok-build)). 60점은 심리적 저항선이었던 만큼, 이 돌파가 회복 가속으로 이어질지 주목된다.

## Codex CLI: 크리스마스 알파 스프린트, 48시간에 9빌드

Codex CLI v0.181.0의 알파 빌드가 크리스마스 연휴 48시간 동안 alpha.14부터 alpha.22까지 9개가 쏟아졌다([codex.danielvaughan.com](https://codex.danielvaughan.com/2026/12/25/codex-v0181-alpha-sprint-christmas-day-alpha14-to-alpha22-nine-builds-48-hours/)). 현재 안정 버전은 v0.180.0으로, exec --effort 플래그와 라이브 MCP 태스크 진행률을 지원한다([ai-tldr.dev](https://ai-tldr.dev/releases/openai-codex-cli-0-180/)). 0.181.0 안정판 출시 시점은 아직 미확인이며, 연말 전 출시 가능성도 열려 있다.

## Claude: 2x 부스트 9일차, 잔여 5일

Anthropic의 2x 사용량 부스트가 9일차에 접어들었다. 1월 3일 오후 4시(PT) 종료까지 5일 남았다([smartscope.blog](https://smartscope.blog/en/blog/claude-2x-usage-limit-ends-january-3-2027-2026/)). Pro·Max·Ultra·Team 플랜에 적용되며, Opus 5.6·Sonnet 5.6이 기본 모델로 작동한 지 8일째다([MacRumors](https://www.macrumors.com/2026/12/21/anthropic-claude-opus-5-6/)). Claude Code는 npm 기준 v2.1.358이 최신이며, 12월에만 19개 릴리스를 기록해 하루 1회 이상의 배포 주기를 유지하고 있다([tech-insider.org](https://tech-insider.org/claude-code-latest-version-2-1-358-codex-cli-0-180-0-gemini-cli-release-pace/)).

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | 연말 안정 |
| Claude Code | 99 | — | Opus 5.6 기본 8일차, 2x 부스트 9일차 |
| Codex CLI | 99 | — | v0.181.0 알파 스프린트 진행 중 |
| GH Copilot | 99 | — | 과금 전환 D-1 |
| Antigravity | 99 | — | Jules 흡수 D-2 |
| Claude AI | 99 | — | 2x 부스트 계속 |
| Windsurf | 89 | — | Devin Desktop 안정 |
| Aider | 68 | — | 유지보수 모드 |
| Cursor | 61 | ↑2 | Grok Build 60점 돌파, 회복 21일차 |
| Gemini CLI | 1 | — | Antigravity CLI로 완전 대체 |

연말 D-1. 내일 Copilot 과금(12/30), 모레 Jules 종료(12/31), 코드 리뷰 할인 종료(12/31), Claude 부스트 종료(1/3) — 오늘이 관리자에게 주어진 마지막 평일이다. Grok Build의 60점 돌파가 2027년 회복 스토리의 첫 장이 될 수 있을지, 새해가 말해줄 것이다.
