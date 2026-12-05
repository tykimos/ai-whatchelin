---
title: "OpenAI 토큰 풀 통합 시행, Copilot 모델 정리 가속 — 12월 비용 대개편"
date: 2026-12-05
lang: ko
categories: [news]
tags: [openai, codex-cli, github-copilot, anthropic, claude-code, grok-build]
excerpt: "ChatGPT·Codex 한도 통합이 시작됐고, Copilot은 Claude Opus 4.8 fast를 제거하며 MAI Code 2 Flash 전환을 준비한다. Claude Code는 v2.1.335까지 빠르게 갱신 중."
---

12월 첫째 주, AI 코딩 도구 시장의 화두는 '비용 구조 재편'이다. OpenAI가 ChatGPT와 Codex의 사용 한도를 하나의 토큰 풀로 통합했고([NewsBytes](https://www.newsbytesapp.com/news/science/openai-merges-chatgpt-codex-limits-for-subscribers-in-december-2026/tldr)), GitHub Copilot은 프로모션 할인 종료와 모델 정리를 동시에 진행하고 있다. 도구 자체는 크게 바뀌지 않았지만, 쓰는 비용은 확실히 달라지고 있다.

## OpenAI: ChatGPT·Codex 한도 통합과 Pro 200 한도 유지

Plus, Pro, Business 구독자의 ChatGPT와 Codex가 이제 하나의 사용량 풀을 공유한다([TechRepublic](https://www.techrepublic.com/article/chatgpt-codex-shared-usage-limits/)). 인스턴트 채팅은 제외되지만, Codex 에이전트 세션이 ChatGPT 예산을 잠식할 수 있다는 우려가 커지고 있다. 풀 크기와 리셋 주기는 여전히 미공개다. Pro 200 한도 절반 삭감 계획은 사용자 반발 후 철회됐다([OpenAI Community](https://community.openai.com/t/codex-rate-limits-discussion-thread/1378553)). GPT-5.6 Sol은 12월 23일 Chat·Work·Codex에서 퇴역 예정이며, Daybreak Blue에서는 유지된다([Releasebot](https://releasebot.io/updates/openai)).

## Codex CLI v0.173.0: 공유 MCP와 클라우드 세션

12월 2일 출시된 v0.173.0은 커스텀 상태 라인, 마크다운 렌더링 개선, 세션 간 MCP 연결 공유, 클라우드 대화형 세션 플래그를 추가했다([Releasebot](https://releasebot.io/updates/openai/chatgpt)). 세션마다 MCP 서버를 중복 기동하지 않아도 되는 점이 실용적이다.

## GitHub Copilot: 모델 대정리 — Opus 4.8 fast 제거, MAI Code 2 Flash 예고

Copilot Fusion의 30% 프로모션 할인이 11월 30일 만료됐고([The Optimist](https://theoptimist.news/github-microsoft-copilot-december-1-billing-changes/)), 같은 날 Claude Opus 4.8의 fast 변형도 모든 Copilot 경험에서 제거됐다([labmemo](https://labmemo.com/github-copilot-updates-2026-12/)). 12월 18일에는 MAI-Code-1.1-Flash가 퇴역하고 MAI Code 2 Flash로 교체된다([GitHub Blog](https://github.blog/changelog/2026-11-17-upcoming-deprecation-of-mai-code-1-1-flash-in-december)). JetBrains 플러그인에는 반복 작업 예약 기능인 'Automation' 프리뷰가 추가됐다.

## Claude Code v2.1.335: 빠른 릴리스 행진

Anthropic의 Claude Code가 12월 1일 v2.1.334, 12월 2일 v2.1.335를 연달아 출시했다([claudekit](https://claudekit.io/en/updates/claude-code-2-1-334/)). v2.1.334는 283개 변경사항(수정 201건)을 담았고, 자동 컴팩션이 1M 토큰 모델에서 약 400K 지점에서 발동하도록 조정됐다([changelog](https://blakecrosley.com/guides/claude-code/changelog)). 차기 프론티어 모델 훈련은 2027년 1월로 연기된 상태다([AppleScoop](https://applescoop.org/story/anthropic-delays-next-claude-model-opus-5-6-pace-frontier-what-we-know)).

## Grok Build: @Build 전환 D-2

12월 7일 @Build 태그 전환을 이틀 앞두고 있다([247 Wall St.](https://247wallst.com/investing/2026/12/01/the-cursor-name-is-gone-spacex-just-renamed-it-grok-build/)). Slack·GitHub·Linear·Jira 전반에서 @Cursor가 @Build로 바뀌며, OpenAI 모델 없이 재편한 생태계의 실전 성능이 시험대에 오른다.

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | GPT-6.2 Astra/Sol 배포, 토큰 풀 통합 시행 |
| Claude Code | 99 | — | v2.1.335 출시, 에이전트 지수 1위 유지 |
| Codex CLI | 99 | — | v0.173.0 출시, 공유 한도 논란 |
| Antigravity | 99 | — | Gemini 4 Neon 안정 |
| Claude AI | 99 | — | Opus 5.5 정착, 차기 모델 1월 |
| GH Copilot | 99 | — | Fusion 프로모 종료, Opus 4.8 fast 제거, MAI Code 2 전환 중 |
| Windsurf | 89 | — | Devin Desktop 안정 운영 |
| Aider | 68 | — | 유지보수 모드 |
| Grok Build | 11 | ↑2 | @Build 전환 D-2 |
| Gemini CLI | 1 | — | Antigravity CLI로 대체 완료 |

12월은 모델 퇴역, 프로모 종료, 한도 통합이 겹치는 비용 대격변 시기다. 도구를 바꾸기보다 기존 도구의 과금 구조가 바뀌고 있어, 사용량 패턴 점검이 그 어느 때보다 중요하다.
