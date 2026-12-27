---
title: "Codex CLI, 추론·메모리 제어 탑재 — 연말 카운트다운 D-3"
date: 2026-12-27
lang: ko
categories: [news]
tags: [codex-cli, openai, chatgpt, claude, grok-build, cursor, copilot, jules, year-end]
excerpt: "Codex CLI v0.180.0이 추론 제어·메모리 기능을 추가하며 조용히 진화 중이다. Copilot 과금 변경 D-3, Jules 종료 D-4 — 연말 데드라인이 코앞이다."
---

OpenAI가 연말 연휴 중에도 Codex CLI를 꾸준히 업데이트하고 있다. v0.180.0은 추론 수준 조절, 승인 워크플로우, 웹 검색, 메모리 제어 등 에이전트 운영에 핵심적인 기능들을 한꺼번에 탑재했다([Releasebot](https://releasebot.io/updates/openai/codex)). CLI 도구 경쟁에서 Codex가 Claude Code를 의식하며 기능 격차를 좁히려는 움직임이 뚜렷하다.

## Codex CLI: v0.180.0, 에이전트 제어판 완성

Codex CLI v0.180.0은 추론(reasoning) 수준을 사용자가 직접 조절할 수 있게 했고, 에이전트의 도구 호출에 대한 승인 정책을 세밀하게 설정할 수 있는 기능을 추가했다([Releasebot](https://releasebot.io/updates/openai/codex)). 웹 검색과 메모리 기능도 CLI 환경에서 바로 사용 가능해졌다. 이전 버전 v0.177.0에서는 클라우드 플러그인 검색 기능이 추가된 바 있어, OpenAI가 Codex CLI를 단순 코드 생성 도구에서 종합 개발 에이전트로 격상시키려는 전략이 분명해졌다.

## ChatGPT: GPT-5.6 모델 퇴역 완료, 스테레오 사운드 생성 출시

12월 23일부로 GPT-5.6 Sol과 Terra가 Codex 및 ChatGPT에서 퇴역 처리됐다([Releasebot](https://releasebot.io/updates/openai)). 영향 받는 대화 스레드는 다음 메시지 전송 시 자동으로 지원 모델로 전환된다. 같은 날 ChatGPT와 Codex에 스테레오 사운드 생성 기능이 출시돼 효과음, 음악, 음성을 생성할 수 있게 됐다([Releasebot](https://releasebot.io/updates/openai)). 12월 18일에는 비디오·화면 공유를 지원하는 Live 1.2 음성도 배포됐다.

## Claude: 2x 부스트 7일차, Opus 5.6 기본 모델 6일째

Anthropic의 2x 사용량 부스트가 7일차에 접어들었으며 1월 3일 오후 4시(PT) 종료까지 7일 남았다([smartscope.blog](https://smartscope.blog/en/blog/claude-2x-usage-limit-ends-january-3-2027-2026/)). Opus 5.6과 Sonnet 5.6이 Claude Code 기본 모델로 적용된 지 6일째로, 3D 빌드 아티팩트 등 향상된 비전·공간 추론 능력에 대한 개발자 호평이 이어지고 있다([MacRumors](https://www.macrumors.com/2026/12/21/anthropic-claude-opus-5-6/)). 연휴 기간 부스트를 최대한 활용하려는 개발자들의 사용량이 꾸준히 높은 수준을 유지 중이다.

## Grok Build(구 Cursor): 57점, 회복 19일차

Grok Build가 57점을 기록하며 회복 19일차에 돌입했다([thenewstack](https://thenewstack.io/spacex-cursor-grok-build/)). 리브랜딩 이후 하루 평균 약 2포인트씩 꾸준히 회복하는 추세다. Free·Plus($8)·Premium($30)·Super($100)·Ultra($200)로 재편된 요금제 구조가 안착하고 있으며, Grok 4.5 기본 모델과 Agents Window 오픈 베타가 사용자 복귀에 기여하고 있다([distillintelligence](https://www.distillintelligence.com/news/grok-build)).

## GitHub Copilot: 10일간 4개 모델 추가, Xcode GA 정착 중

GitHub Copilot이 12월 한 달간 공격적으로 모델 라인업을 확장했다. GPT-6.3 Astra(12/11), Kimi K3.1 Pro(12/15), Claude Opus 5.6·Sonnet 5.6(12/21)까지 10일 만에 4개 모델이 추가됐다([Shattered](https://shattered.io/github-copilot-models-four-added-ten-days-astra-kimi-claude-dec-25/)). 12월 16일에는 Xcode 27.3에서 Copilot이 정식 출시돼 베타 없이 모든 유료 플랜에서 사용 가능해졌다([GitHub Blog](https://github.blog/changelog/2026-11-04-github-copilot-is-now-available-in-xcodes-coding-assistant/)). 코드 리뷰 Max·Adaptive 30% 할인은 12월 31일 종료 예정이다.

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | GPT-5.6 퇴역 완료, 사운드 생성 출시 |
| Claude Code | 99 | — | Opus 5.6 기본 6일차, 2x 부스트 7일차 |
| Codex CLI | 99 | — | v0.180.0 추론·메모리 제어 |
| GH Copilot | 99 | — | 과금 변경 D-3 |
| Antigravity | 99 | — | Jules 흡수 D-4, 클라우드 실행 미출시 |
| Claude AI | 99 | — | 2x 부스트 계속 |
| Windsurf | 89 | — | Devin Desktop 안정 |
| Aider | 68 | — | 유지보수 모드 |
| Cursor | 57 | ↑2 | Grok Build 회복 19일차 |
| Gemini CLI | 1 | — | Antigravity CLI로 완전 대체 |

연말 D-3. Copilot 과금(12/30), Jules 종료(12/31), Claude 부스트 종료(1/3) — 남은 사흘이 2027년 비용 구조의 분수령이다. Codex CLI의 공격적 업데이트가 CLI 에이전트 경쟁을 더욱 뜨겁게 달구고 있다.
