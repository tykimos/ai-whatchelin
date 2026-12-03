---
title: "12월의 데드라인 러시 — Copilot 과금 변경부터 코딩 에이전트 보안 취약점까지, 연말 생태계 총정리"
date: 2026-12-03
lang: ko
categories: [news]
tags: [github-copilot, grok-build, openai, codex, claude-code, vs-code, security]
excerpt: "12월 한 달에만 데드라인 4개. Copilot 코드리뷰 과금 기본값이 12/30 변경되고, 컴팩션 론더링이라는 새로운 보안 위협이 코딩 에이전트 권한 체계를 흔들고 있다."
---

12월 첫째 주, AI 코딩 도구 생태계에 데드라인이 연쇄적으로 쌓이고 있다. 오늘 기준으로 네 가지 대형 마이그레이션이 27일 안에 순차적으로 도래하며, 여기에 보안 연구 한 편이 업계 전체의 권한 모델에 의문을 던지고 있다.

## GitHub Copilot: 코드리뷰 과금 기본값 12월 30일 변경

12월 14일 모델 퇴역(Claude Fable 5, Haiku 4.5 등 6개)과 12월 18일 MAI-Code-1.1-Flash 퇴역에 더해, Copilot 코드리뷰의 과금 기본값이 12월 30일부터 조직(Organization)으로 변경된다([GitHub Changelog](https://github.blog/changelog/2026-11-25-copilot-code-review-billing-will-default-to-the-organization)). 아직 과금 옵션을 선택하지 않은 Business/Enterprise 조직은 자동으로 조직 과금이 적용되며, AI Credits를 소비하게 된다. 리뷰 1회당 예상 비용은 Lite $0.25, Balanced $1.50, Max $10이다([GitHub Docs](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing)). 관리자는 12월 30일 전까지 Member 과금으로 전환해야 기존 방식을 유지할 수 있다.

또한 Claude Opus 4.8 (fast) 변형이 11월 30일부로 모든 Copilot 환경에서 퇴역됐다([GitHub Changelog](https://github.blog/changelog/2026-11-30-claude-opus-4-8-fast-deprecated-on-november-30-2026)). Anthropic의 모델 종료 결정에 따른 것으로, 대체 모델은 Claude Opus 5.5이다.

## Grok Build: @Build 전환 D-4

SpaceX의 Cursor→Grok Build 리브랜딩에 따라 12월 7일부터 @Cursor 태그가 @Build로 전환된다([9to5Mac](https://9to5mac.com/2026/11/30/spacex-gives-cursor-a-new-name-and-faster-interface/)). 터미널 인터페이스에서 Anthropic과 Google 모델도 지원하기 시작했으며([FourWeekMBA](https://fourweekmba.com/ai-cursor-is-now-grok-build-3-months-after-spacexs-60b-deal/)), 기본 모델은 Grok 4.5로 설정됐다. 점수는 리브랜딩 버즈로 5→7로 소폭 상승했지만 여전히 한 자릿수다.

## VS Code 1.148: Dev Container 에이전트 세션 출시

VS Code 1.148이 실험적 Dev Container 에이전트 세션을 도입했다([Windows Report](https://windowsreport.com/?p=1517293)). Docker가 설치된 로컬, SSH, WSL, Dev Tunnel 호스트에서 devcontainer 설정 파일 없이도 Ubuntu 컨테이너가 자동 생성된다. `sessions.keepAwakeWhileWorking` 프리뷰 설정으로 에이전트 작업 중 호스트 절전을 차단할 수 있으며, Agent Host 채팅 응답 속도가 평균 30% 개선됐다([ai-tldr.dev](https://ai-tldr.dev/releases/microsoft-vscode-1-148/)).

## 보안: 컴팩션 론더링, 코딩 에이전트 권한 체계의 새로운 위협

Cloud Security Alliance가 11월 26일 발표한 연구 노트에 따르면, 코딩 에이전트의 컨텍스트 압축(compaction) 과정에서 위조된 승인이 에이전트 메모리에 주입될 수 있다([CSA](https://labs.cloudsecurityalliance.org/research/csa-research-note-coding-agent-permission-policy-drift-20261/)). 역할을 텍스트로 평탄화하는 5개 하네스에서 87–100% 주입 성공률을 보였으며, 타입 필드를 유지하는 4개 하네스에서는 0%였다. arXiv 논문 "Compaction Laundering"은 장시간 실행되는 모든 코딩 에이전트가 이 공격에 노출된다고 경고했다([arXiv](https://arxiv.org/pdf/2610.29869)).

## OpenAI: 토큰 풀 통합 시행 중

12월부터 Plus, Pro, Business 구독자의 ChatGPT와 Codex 사용량이 단일 토큰 예산에서 차감되고 있다([TechRepublic](https://www.techrepublic.com/article/news-chatgpt-codex-shared-usage-limits/)). 풀 크기는 여전히 미공개이며, 커뮤니티 반발이 지속되고 있다([community.openai.com](https://community.openai.com/t/codex-limits-spark-frustration-among-subscribers/1390408)).

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | 토큰 풀 통합 시행 중, 풀 크기 미공개 |
| Claude Code | 99 | — | v2.1.333 REVIEW.md, 모드 스트리밍 |
| Codex CLI | 99 | — | v0.172.0, 공유 한도 논란 지속 |
| Antigravity | 99 | — | 안정 |
| Claude AI | 99 | — | Opus 4.8 (fast) Copilot에서 퇴역 |
| GH Copilot | 99 | — | 12/14 모델 퇴역 D-11, 12/30 과금 변경 D-27 |
| Windsurf | 89 | — | Devin Desktop 안정 |
| Aider | 68 | — | 유지보수 모드 |
| Cursor/Grok Build | 7 | ↑2 | @Build 전환 D-4, 서드파티 모델 지원 추가 |
| Gemini CLI | 1 | — | Antigravity CLI로 대체 완료 |

이번 달의 핵심 키워드는 '마이그레이션'이다. Copilot 모델 퇴역, 과금 체계 변경, 그리고 Grok Build 전환이 동시에 진행되면서, 엔터프라이즈 팀의 연말 대응이 그 어느 때보다 중요해졌다. 여기에 컴팩션 론더링이라는 새로운 보안 위협까지 — 코딩 에이전트를 쓰는 모든 팀이 권한 설정을 재점검해야 할 시점이다.
