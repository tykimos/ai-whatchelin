---
title: "GPT-6.3 Astra가 Codex에 착지 — 내일은 Copilot 모델 대청소, AI 앱 빌더 연쇄 폐업"
date: 2026-12-13
lang: ko
categories: [news]
tags: [openai, codex, github-copilot, chatgpt, claude-code, ai-market, cursor]
excerpt: "OpenAI가 GPT-6.3 Astra를 Codex 기본 모델로 밀어넣었다. 내일은 Copilot에서 6종 모델이 사라지고, AI 앱 빌더 두 곳이 같은 주에 문을 닫았다 — 12월 셋째 주가 올해 최대 전환기다."
---

OpenAI가 12월 11일부터 GPT-6.3 Astra를 Codex에 본격 배포하기 시작했다([OpenAI](https://openai.com/index/introducing-gpt-6-3-astra/)). 소프트웨어 엔지니어링, 비주얼 디자인, 에이전트 코딩 역량이 대폭 강화된 이 모델은 Codex 카탈로그 기본값으로 설정됐으며, Amazon Bedrock과 Google Vertex AI를 통한 접근도 열렸다. 벤치마크 성적도 인상적이다 — Terminal-Bench 4.1에서 67.3%를 기록해 Claude Fable 5.2(65.8%)와 Gemini 4 Neon(61.2%)을 모두 앞섰다([SD Times](https://sdtimes.com/ai/openai-unveils-gpt-6-3-astra-a-faster-smarter-ai-partner-for-complex-work/)). 같은 날 GitHub Copilot도 GPT-6.3 Astra를 에이전트 코딩·장기 작업·터미널 환경용으로 도입했다([GitHub Changelog](https://blog.github.com/changelog/?label=copilot)).

## OpenAI Codex: GPT-6.3 Astra 기본 탑재, 가격 프로모션 연장

GPT-6.3 Astra가 12월 12일부터 ChatGPT Plus, Pro, Business, Enterprise, Edu 계정으로 순차 확대되고 있다([BeInsure](https://beinsure.com/news/openai-updates-codex-with-gpt-6-3-astra/)). 가격은 $8/$40/MTok으로 GPT-6.2 Astra 대비 20% 인하됐고, 1.05M 컨텍스트 윈도우를 유지한다([Vercel](https://vercel.com/ai-gateway/models/openai/gpt-6.3-astra.md)). 특히 단일 요청으로 수시간 연속 작업이 가능한 Persistent 모드가 추가됐다([CryptoBriefing](https://cryptobriefing.com/openai-gpt-6-3-astra-chatgpt-codex/)). Business Standard·Premium 구독자는 12월 31일까지 Fast 모드를 표준 사용 요금으로 쓸 수 있다. 한편 GPT-5.6 Sol과 GPT-5.6 Terra는 12월 23일 Codex와 ChatGPT Work에서 퇴역 예정이다([Releasebot](https://releasebot.io/updates/openai)). Codex CLI는 v0.177.0에서 Cloud 플러그인 검색과 Vim 모드, 자동화 리뷰 디스플레이를 추가했다.

## GitHub Copilot: 내일 모델 6종 퇴역 + 신기능 대거 출시

12월 14일, Claude Fable 5, Claude Haiku 4.5, Gemini 3.8 Flash, Gemini 4 Argon, Grok 4.6, Kimi K3가 모든 Copilot 환경에서 제거된다([GitHub Blog](https://github.blog/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december)). 대체 모델이 Enterprise·Business 고객에게 자동 활성화되지만, Kimi K3는 아직 대체 모델이 없다([SmartScope](https://smartscope.blog/en/blog/github-copilot-6-models-deprecated-december-14-2026-2026/)). 같은 주에 프로그래매틱 도구 호출(tool calling) 공개 프리뷰, 이미지 생성 GA(12/10), 코드 리뷰 심각도 필터(12/9), Copilot Evals 공개 프리뷰가 한꺼번에 발표됐다([GitHub Changelog](https://blog.github.com/changelog/?label=copilot)). Copilot 앱이 Word·Excel·PowerPoint 파일을 대화 중 직접 생성·편집할 수 있게 된 점도 눈에 띈다. 12월 1일부터는 Copilot Fusion 모델 30% 프로모 할인이 종료되며 토큰 기반 종량제 과금이 본격 적용됐다([TheOptimist](https://theoptimist.news/github-microsoft-copilot-december-1-billing-changes/)).

## AI 앱 빌더 연쇄 폐업: 직접 판매 시대의 도래

1억 달러 가치를 평가받던 Anything과 2주 전 폐업한 Rocket.new — 같은 주에 AI 앱 빌더 두 곳이 사라졌다([Fortune](https://fortune.com/2026/12/12/anything-rocket-ai-app-builders-shut-down/)). OpenAI가 ChatGPT Pro에 Codex를 번들링하고, Anthropic의 Claude Code가 직접 경쟁하는 $24B 시장에서 독립 플레이어의 생존 여지는 계속 줄고 있다.

## Claude Code: Sonnet 4.6 퇴장 D-4, Opus 5.6는 아직 미출시

Sonnet 4.6이 12월 8일 채팅 모델 선택기에서 제거됐고, Claude Code에서의 제거는 12월 17일(D-4)로 예정이다([Anthropic Support](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list)). Opus 5.6과 Sonnet 5.6은 소문만 무성할 뿐 공식 출시 흔적이 없으며, Dario Amodei CEO가 11월 말 프론티어 모델 일반 출시를 "일시 중단"했다고 밝힌 바 있다([FourWeekMBA](https://fourweekmba.com/?p=335622)). 현재 최신 라인업은 Fable 5.2, Opus 5.5, Sonnet 5.5, Haiku 5.5다.

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | GPT-6.3 Astra 순차 배포, Composer 정식 전환 |
| Claude Code | 99 | — | Sonnet 4.6 D-4, v2.1.336 연속 릴리스 |
| Codex CLI | 99 | — | GPT-6.3 Astra 기본 탑재, v0.177.0 |
| GH Copilot | 99 | — | 모델 6종 퇴역 D-1, 도구 호출·이미지 생성 GA |
| Antigravity | 99 | — | Gemini 4 Neon 안정 운영 |
| Claude AI | 99 | — | Opus 5.6 지연, Sonnet 4.6 선택기 제거 완료 |
| Windsurf | 89 | — | Devin Desktop 안정 운영 |
| Aider | 68 | — | 유지보수 모드, cecli 포크 성장 |
| Cursor | 27 | ↑2 | 느린 회복세, SpaceXAI 인수 후 재편 중 |
| Gemini CLI | 1 | — | Antigravity CLI로 대체 완료 |

GPT-6.3 Astra의 Codex 착지와 내일 Copilot 모델 대청소가 겹치면서, 12월 셋째 주는 올해 가장 밀도 높은 전환기가 되고 있다. Sonnet 4.6(12/17), MAI-Code-1.1-Flash(12/18), GPT-5.6 Sol·Terra(12/23)까지 연쇄 퇴역이 이어지며, 올해가 끝나기 전 AI 코딩 도구의 모델 지형이 근본적으로 바뀔 전망이다.
