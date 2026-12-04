---
title: "Grok Build, @Build 전환 D-2 — OpenAI 모델 없이 새 출발"
date: 2026-12-05
lang: ko
categories: [news]
tags: [grok-build, github-copilot, openai, mai-code, claris]
excerpt: "SpaceX의 Grok Build가 12월 7일 @Build 전환을 이틀 앞두고 있다. OpenAI 모델 차단 이후 자체 Grok + Anthropic + Google 모델 조합으로 재편하는 가운데, GitHub Copilot은 MAI Code 2 세대교체를 준비 중이다."
---

SpaceX가 Cursor를 Grok Build로 리브랜딩한 지 5일이 지났다. 12월 7일부터 Slack, GitHub, Linear, Jira 전반에서 @Cursor 태그가 @Build로 일괄 전환된다([247 Wall St.](https://247wallst.com/investing/2026/12/01/the-cursor-name-is-gone-spacex-just-renamed-it-grok-build/)). 오픈 베타 중인 새 Agents Window는 기존 대비 3배 빠른 성능을 주장하지만, 아직 세부 벤치마크는 공개되지 않았다([Magica](https://magica.com/news/cursor-grok-build-interface-rewrite)).

## Grok Build: OpenAI 없는 모델 생태계

가장 주목할 점은 모델 구성이다. OpenAI가 SpaceX 인수에 따른 서비스 약관 위반 우려를 이유로 11월 12일 Cursor에 대한 직접 모델 공급을 차단한 이후([TechTimes](https://www.techtimes.com/articles/318495/20260616/grok-v9-medium-arrives-spacex-seals-cursor-developers-face-model-choice-risk.htm)), Grok Build는 자체 Grok 모델과 Anthropic, Google, 오픈소스 모델로 재편됐다. SpaceX는 "개발자가 특정 모델에 종속되지 않을 것"이라고 강조하고 있지만([The New Stack](https://thenewstack.io/spacex-cursor-grok-build/)), 실제 모델 피커에서 OpenAI는 빠져 있다.

## GitHub Copilot: MAI-Code-1.1-Flash 퇴역 D-13

GitHub이 12월 18일부로 MAI-Code-1.1-Flash를 전 Copilot 환경에서 퇴역시킨다([GitHub Changelog](https://github.blog/changelog/2026-11-17-upcoming-deprecation-of-mai-code-1-1-flash-in-december)). 11월 17일 출시된 MAI Code 2와 MAI Code 2 Flash가 대체 모델이다([GitHub Changelog](https://github.blog/changelog/2026-11-17-mai-code-2-and-mai-code-2-flash-in-github-copilot)). Flash는 일상 개발 워크플로에 최적화된 경량 모델로, 도입 가격은 $0.50/$2.50/MTok이다. 워크플로에 MAI-Code-1.1-Flash를 하드코딩한 팀은 사전 마이그레이션이 필요하다.

## Claris FileMaker: AI 에이전트 코딩 프리뷰 확대

Apple 자회사 Claris가 FileMaker용 Agentic Development Kit의 개발자 프리뷰를 확대했다([IT Brief](https://itbrief.co.uk/story/claris-opens-wider-preview-of-agentic-filemaker-development)). Claude Code, Cursor(현 Grok Build), Codex 등의 AI 코딩 에이전트가 FileMaker 파일 내에서 직접 앱을 빌드·수정할 수 있다. FileMaker 2026에서는 테이블과 필드에 어노테이션을 추가해 모델이 스키마 맥락을 파악할 수 있게 됐다([Soliant](https://www.soliantconsulting.com/?p=76439)).

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | GPT-6.2 Astra/Sol 배포 완료, 토큰 풀 통합 시행 중 |
| Claude Code | 99 | — | Coding Agent Index 1위 유지 |
| Codex CLI | 99 | — | 공유 한도 논란 지속 |
| Antigravity | 99 | — | 안정 |
| Claude AI | 99 | — | Opus 5.5 정착, ANT 주가 안정 |
| GH Copilot | 99 | — | MAI Code 2 세대교체 진행 중, 모델 퇴역 D-13 |
| Windsurf | 89 | — | Devin Desktop 안정 |
| Aider | 68 | — | 유지보수 모드 |
| Grok Build | 11 | ↑2 | @Build 전환 D-2, OpenAI 부재 속 모델 재편 |
| Gemini CLI | 1 | — | Antigravity CLI로 대체 완료 |

Grok Build의 @Build 전환이 이틀 앞으로 다가오면서, OpenAI 모델 없이 재출발하는 생태계의 실질적 경쟁력이 시험대에 오르고 있다. 동시에 GitHub Copilot의 MAI Code 2 세대교체와 Claris의 에이전트 코딩 확장은 AI 코딩 도구 시장이 단순 코드 완성을 넘어 플랫폼 수준의 통합으로 이동하고 있음을 보여준다.
