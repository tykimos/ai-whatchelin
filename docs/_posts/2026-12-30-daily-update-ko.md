---
title: "D-Day — Copilot 조직 과금 전환 오늘 발효, Jules 종료까지 24시간"
date: 2026-12-30
lang: ko
categories: [news]
tags: [copilot, jules, claude, grok-build, codex-cli, year-end]
excerpt: "Copilot 코드 리뷰 조직 과금이 오늘부터 적용된다. Jules 완전 종료까지 24시간. Claude 2x 부스트 4일 남았고, Grok Build는 63점으로 회복세를 이어간다."
---

2026년 마지막 화요일이다. 며칠 전부터 예고되던 GitHub Copilot 코드 리뷰 조직 과금 전환이 오늘 발효되고, Google Jules는 내일 영구 종료된다. 연말 데드라인이 한꺼번에 몰려든 하루다.

## GitHub Copilot: 코드 리뷰 조직 과금 오늘 전환

오늘 12월 30일부터 Copilot 코드 리뷰가 조직(Organization) 과금으로 기본 전환된다([GitHub Blog](https://github.blog/changelog/2026-11-25-copilot-code-review-billing-will-default-to-the-organization)). 별도 설정을 저장하지 않은 Business·Enterprise 조직은 자동 적용되며, AI Credits 소비가 조직 비용으로 잡힌다. 멤버 과금을 유지하려면 Copilot 정책에서 'Member'를 선택해야 한다. 한편 코드 리뷰 Max·Adaptive 30% 할인도 내일 12월 31일 종료되고, 1월 14일부터 기본 리뷰 수준이 Adaptive로 바뀐다([GitHub Blog](https://github.blog/changelog/2026-10-08-copilot-code-review-new-organization-billing-options-and-controls)). 1월 비용 구조가 오늘의 설정에 달려 있다.

## Jules: D-1, 내일 완전 종료

Google Jules가 내일 12월 31일 완전 종료된다([TechRadar](https://techradar.com/pro/google-kills-off-jules-its-ai-coding-agent-which-promised-to-do-all-the-jobs-you-didnt-want-to)). 11월 11일부터 읽기 전용이었지만, 내일 이후에는 API·CLI 호출 자체가 불가능해진다. CI/CD 파이프라인에 Jules 호출이 남아 있다면 오늘이 절대적 마지막 패치 기회다. Google은 Antigravity CLI를 통한 데이터 내보내기를 안내하고 있으나 자동 마이그레이션은 없다([magica.com](https://magica.com/news/google-jules-coding-agent-shutdown-december-2026)).

## Claude: 2x 부스트 10일차, 잔여 4일

Anthropic의 2x 사용량 부스트가 10일차에 접어들었다. 1월 3일 오후 4시(PT) 종료까지 4일 남았다([smartscope.blog](https://smartscope.blog/en/blog/claude-2x-usage-limit-ends-january-3-2027-2026/)). Pro·Max·Ultra·Team 플랜에 적용되며, Opus 5.6·Sonnet 5.6이 기본 모델로 작동한 지 9일째다([MacRumors](https://www.macrumors.com/2026/12/21/anthropic-claude-opus-5-6/)). API와 Usage Credits에는 적용되지 않는다.

## Grok Build(구 Cursor): 63점, 회복 22일차

Grok Build가 63점을 기록하며 회복 22일차를 이어간다. 11월 30일 SpaceX 리브랜딩 직후 1점까지 추락한 뒤 하루 약 +2포인트씩 꾸준히 올라오고 있다. Grok 4.6 기본 모델과 Agents Window 오픈 베타가 사용자 복귀를 이끌고 있으며([cursor.com](https://cursor.com/grok-4-5)), 60점 돌파 이후 가속이 이어질지 2027년이 판가름할 것이다.

## Codex CLI: v0.181.0 여전히 알파

Codex CLI v0.181.0은 아직 안정 버전이 나오지 않았다. 크리스마스 48시간 동안 alpha.14~alpha.22까지 9빌드를 쏟아냈지만([codex.danielvaughan.com](https://codex.danielvaughan.com/2026/12/25/codex-v0181-alpha-sprint-christmas-day-alpha14-to-alpha22-nine-builds-48-hours/)), 안정판 태그는 아직 미확인이다. 현재 최신 안정 버전은 12월 23일 출시된 v0.180.0이다([codex.danielvaughan.com](https://codex.danielvaughan.com/2026/12/23/codex-v0180-stable-exec-effort-auto-approval-review-mcp-task-progress/)).

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | 연말 안정 |
| Claude Code | 99 | — | Opus 5.6 기본 9일차, 2x 부스트 10일차 |
| Codex CLI | 99 | — | v0.181.0 알파, 안정판 대기 |
| GH Copilot | 99 | — | 조직 과금 D-Day |
| Antigravity | 99 | — | Jules 흡수 D-1 |
| Claude AI | 99 | — | 2x 부스트 계속 |
| Windsurf | 89 | — | Devin Desktop 안정 |
| Aider | 68 | — | 유지보수 모드 |
| Cursor | 63 | ↑2 | Grok Build 회복 22일차 |
| Gemini CLI | 1 | — | Antigravity CLI로 완전 대체 |

연말 D-Day. 오늘 Copilot 과금(12/30), 내일 Jules 종료(12/31), 코드 리뷰 할인 종료(12/31), Claude 부스트 종료(1/3) — 2026년의 마지막 주요 전환점들이 하나씩 실행에 옮겨지고 있다.
