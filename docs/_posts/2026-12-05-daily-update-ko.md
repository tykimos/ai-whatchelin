---
title: "OpenAI, ChatGPT·Codex 한도 통합 — 토큰 하나로 두 도구 쓰는 시대"
date: 2026-12-05
lang: ko
categories: [news]
tags: [openai, codex-cli, copilot, anthropic, grok-build]
excerpt: "12월부터 ChatGPT와 Codex가 하나의 사용 한도를 공유한다. 풀 크기는 아직 미공개. Copilot Fusion 프로모션은 종료됐고, Anthropic은 차기 모델 훈련을 1월로 연기했다."
---

OpenAI가 12월부터 ChatGPT와 Codex의 사용 한도를 하나의 토큰 풀로 통합한다([NewsBytes](https://www.newsbytesapp.com/news/science/openai-merges-chatgpt-codex-limits-for-subscribers-in-december-2026/tldr)). Plus, Pro, Business 구독자가 대상이며, 인스턴트 채팅은 공유 풀에서 제외된다([TechRepublic](https://www.techrepublic.com/article/chatgpt-codex-shared-usage-limits/)). 문제는 풀 크기와 리셋 주기가 여전히 미공개라는 점이다. 개발자 사이에서는 "Codex 에이전트 세션 한 번이면 ChatGPT 예산 반이 날아간다"는 우려가 번지고 있다. 한편 Pro 200 티어의 한도를 절반으로 삭감하려던 계획은 사용자 반발 후 철회됐다([TechRepublic](https://www.techrepublic.com/article/news-chatgpt-codex-shared-usage-limits/)).

## Codex CLI v0.173.0: 터미널 환경 대폭 개선

Codex CLI가 12월 2일 v0.173.0을 출시했다([Releasebot](https://releasebot.io/updates/openai/chatgpt)). 이번 업데이트의 핵심은 커스터마이징 가능한 터미널 상태 라인, 더 풍부한 마크다운 렌더링, 그리고 공유 MCP 연결이다. 클라우드에서 대화형 세션을 시작하는 플래그도 추가됐다. TUI 워크스페이스 중심으로 진화하는 Codex CLI의 방향성이 더욱 뚜렷해지고 있다.

## Copilot Fusion 프로모션 종료 — 표준 단가 적용

GitHub Copilot의 Fusion 모델 비용에 적용됐던 30% 프로모션 할인이 11월 30일 만료됐다([The Optimist](https://theoptimist.news/github-microsoft-copilot-december-1-billing-changes/)). 12월 1일부터 모든 유료 Copilot 플랜은 기반 모델과 에포트 티어에 따른 표준 AI 크레딧 단가로 과금된다. Fusion이 Terminal-Bench 71점에 Claude Code의 절반 비용이라는 가성비를 자랑했는데, 프로모 종료 후 실질 비용 대비 경쟁력이 어떻게 변할지 주목된다.

## Anthropic, 차기 프론티어 모델 훈련 1월로 연기

Dario Amodei CEO가 11월 30일 에세이에서 차세대 프론티어 모델의 사전학습을 2027년 1월로 미뤘다([AppleScoop](https://applescoop.org/story/anthropic-delays-next-claude-model-opus-5-6-pace-frontier-what-we-know)). 일부 예측 사이트가 Opus 5.6을 12월 21일로 추정하고 있으나 공식 발표는 없다. Fable 5.2와 Mythos 5.2가 현재 최신 모델이며, 안전성 검증 강화가 연기의 배경으로 꼽힌다.

## GPT-5.6 Sol 퇴역 D-18

OpenAI는 12월 23일부로 GPT-5.6 Sol을 Chat, Work, Codex에서 제거할 예정이다([Releasebot](https://releasebot.io/updates/openai)). Daybreak Blue 경로에서는 계속 사용 가능하다. GPT-6.2 Sol이 $2/$10/MTok으로 이미 제공 중이므로 대다수 사용자에게 실질적 영향은 제한적이지만, 레거시 워크플로를 유지하는 팀은 마이그레이션이 필요하다.

## Grok Build: @Build 전환 D-2

SpaceX의 Grok Build가 12월 7일 @Build 전환을 이틀 앞두고 있다([247 Wall St.](https://247wallst.com/investing/2026/12/01/the-cursor-name-is-gone-spacex-just-renamed-it-grok-build/)). OpenAI 모델 없이 Grok + Anthropic + Google 조합으로 재편한 모델 생태계의 실전 경쟁력이 시험대에 오른다.

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | GPT-6.2 Astra/Sol 배포, 토큰 풀 통합 시행 |
| Claude Code | 99 | — | 코딩 에이전트 지수 1위, 차기 모델 훈련 1월 연기 |
| Codex CLI | 99 | — | v0.173.0 출시, 공유 한도 논란 지속 |
| Antigravity | 99 | — | Gemini 4 Neon 안정 |
| Claude AI | 99 | — | Opus 5.5 정착, ANT 주가 안정 |
| GH Copilot | 99 | — | Fusion 프로모 종료, 표준 단가 적용, MAI Code 2 전환 중 |
| Windsurf | 89 | — | Devin Desktop 인앱 브라우저 추가 |
| Aider | 68 | — | 유지보수 모드 |
| Grok Build | 11 | ↑2 | @Build 전환 D-2 |
| Gemini CLI | 1 | — | Antigravity CLI로 대체 완료 |

토큰 풀 통합, Fusion 프로모 종료, 그리고 모델 퇴역 — 12월 첫째 주는 비용 구조가 재편되는 한 주다. 사용량이 많은 개발자라면 월간 크레딧 소진 패턴을 다시 점검할 타이밍이다.
