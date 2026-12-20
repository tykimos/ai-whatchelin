---
title: "GPT-5.6 퇴장 D-3, GPT-6.3 Astra 24시간 퍼시스턴트 모드 가동"
date: 2026-12-20
lang: ko
categories: [news]
tags: [openai, gpt-5-6, gpt-6-3-astra, claude-code, github-copilot, anthropic, grok-build, jules]
excerpt: "GPT-5.6 Sol·Terra 퇴장까지 3일. GPT-6.3 Astra의 24시간 퍼시스턴트 모드가 Codex에서 가동되고, Anthropic은 차세대 프론티어 모델 사전학습을 1월로 연기했다."
---

GPT-5.6 Sol·Terra 퇴장이 사흘 앞으로 다가왔다. 연말 마이그레이션 시계가 빠르게 돌아가는 가운데, GPT-6.3 Astra가 24시간 퍼시스턴트 모드까지 갖추고 Codex의 주력으로 자리잡았고, Anthropic은 차세대 프론티어 모델 훈련 시작을 1월로 연기했다.

## OpenAI: GPT-6.3 Astra — 24시간 퍼시스턴트 모드와 벤치마크

12월 11일 출시된 GPT-6.3 Astra는 단순 모델 교체가 아니다. Codex와 Responses API에서 최대 24시간 동안 하나의 태스크에 연속 작업할 수 있는 퍼시스턴트 모드가 추가됐다([VentureBeat](https://venturebeat.com/ai/openai-launches-gpt-6-3-astra-with-native-audio-video-perception-and-24-hour-persistent-mode)). Terminal-Bench 4.1에서 67.3%를 기록해 Claude Fable 5.2에 이어 2위를 차지했으며([MarkTechPost](https://www.marktechpost.com/2026/12/12/openai-gpt-6-3-astra-release/)), API 가격은 GPT-6.2 Astra와 동일하게 입력 $8/M, 출력 $40/M 토큰, 컨텍스트 윈도우 1.05M을 유지한다([xenospectrum](https://xenospectrum.com/en/gpt-6-3-astra-performance-pricing/)). 오디오·비디오 네이티브 처리를 지원하는 첫 Astra 모델이기도 하다.

## OpenAI: GPT-5.6 Sol·Terra 퇴장 D-3

12월 23일, GPT-5.6 Sol이 Chat·Work·Codex에서, Terra가 Work·Codex에서 제거된다([Magica](https://magica.com/news/openai-gpt-5-6-sol-terra-december-deprecation)). 기존 스레드는 GPT-6.2 Sol 또는 GPT-6.1 Terra로 자동 마이그레이션되지만, 모델별 프롬프트·출력 포맷에 의존하는 워크플로우는 사전 테스트가 필수다([Orbilontech](https://orbilontech.com/gpt-5-6-retirement-what-to-test/)). 주말이 지나면 바로 퇴장일이다 — 금요일 안에 교체 모델로 테스트를 마무리해야 한다.

## Claude Code: MCP Skills 정식 출시

Claude Code v2.1.353이 12월 18일 출시되면서 MCP 서버 기반 Skills가 베타를 졸업하고 정식(GA) 단계에 진입했다([ai-tldr.dev](https://ai-tldr.dev/releases/anthropic-claude-code-2-1-353/)). 11월 v2.1.332에서 베타로 처음 선보인 이후 약 한 달 만이다([fourweekmba.com](https://fourweekmba.com/ai-claude-code-gets-mcp-server-skills-7-days-after-vs-code/)). Pro·Max·Ultra 플랜에서 기본 활성화되며, Bedrock·Vertex·Foundry 환경은 관리자 설정이 필요하다.

## Anthropic: 차세대 프론티어 모델, 1월로 연기

CEO 다리오 아모데이가 11월 30일 에세이 "We Must Pace the Frontier, Part 2"에서 차세대 프론티어 모델 사전학습 시작을 11월에서 1월로 연기했다고 밝혔다([Android Authority](https://androidauthority.com/anthropic-claude-model-delay-six-weeks-3741590)). 모델 가중치 보안 강화를 위한 추가 시간이 필요하다는 이유이며, 1월까지도 충분하지 않으면 추가 연기될 수 있다고 덧붙였다([GCN](https://gcn.com/anthropic-delays-next-claude-model/23710/)). 모델명이나 출시 일정은 공개되지 않았다.

## GitHub Copilot: GPT-6.3 Astra + MAI-Code 모델 교체

Copilot에서 GPT-6.3 Astra가 Pro+·Max·Business·Enterprise 사용자에게 GA 배포됐다([letsdatascience.com](https://letsdatascience.com/news/github-makes-openais-gpt-63-astra-generally-available-in-cop-842f0dfe)). 12월 18일에는 MAI-Code-1.1-Flash가 전면 폐기되고 MAI Code 2 Flash로 교체됐다([labmemo.com](https://labmemo.com/github-copilot-updates-2026-12/)). 코드 리뷰에서는 GPT-6.1 Sol 대비 거의 두 배의 실제 이슈를 포착하며([alphasignal.ai](https://alphasignal.ai/news/github-ships-gpt-6-3-astra-to-copilot-catching-twice-as-many-code-bugs)), 30% 리뷰 할인은 12월 31일까지 11일 남았다.

## Google Jules: D-11 — 완전 종료 카운트다운

Jules는 11월 11일부터 읽기 전용이며 12월 31일에 완전히 종료된다([TechRadar](https://techradar.com/pro/google-kills-off-jules-its-ai-coding-agent-which-promised-to-do-all-the-jobs-you-didnt-want-to)). 세션 데이터와 설정은 종료 전까지만 내보낼 수 있고, Jules API·CLI를 호출하는 CI 파이프라인도 함께 중단된다([LeanOps Tech](https://leanopstech.com/blog/jules-shutdown-export/)). Google은 후속 플랫폼으로 Antigravity를 안내하고 있다.

## Grok Build: 리브랜드 회복 12일차

Grok Build(구 Cursor)가 41로 올라 12일 연속 상승세를 이어가고 있다([TestingCatalog](https://testingcatalog.com/cursor-becomes-grok-build-with-a-rewritten-agents-window)). Build Live Apps 기능으로 프롬프트만으로 웹 앱 배포가 가능해졌지만([TechRepublic](https://www.techrepublic.com/article/news-cursor-build-live-apps-features-pricing-security/)), 개발자 커뮤니티의 신뢰 회복은 여전히 과제로 남아 있다.

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | GPT-6.3 Astra 출시, GPT-5.6 퇴장 D-3 |
| Claude Code | 99 | — | v2.1.353 MCP Skills GA |
| Codex CLI | 99 | — | 24시간 퍼시스턴트 모드 가동 |
| GH Copilot | 99 | — | GPT-6.3 Astra GA, MAI-Code 교체 완료 |
| Antigravity | 99 | — | Jules 흡수 D-11 |
| Claude AI | 99 | — | 차세대 모델 훈련 1월 연기 |
| Windsurf | 89 | — | 안정 운영 |
| Aider | 68 | — | 유지보수 모드 |
| Cursor | 41 | ↑2 | Grok Build 회복 12일차 |
| Gemini CLI | 1 | — | Antigravity CLI로 완전 대체 |

연말 마이그레이션 데드라인이 겹치는 주말이다. GPT-5.6 워크플로우 전환과 Jules 데이터 내보내기를 금요일 안에 마무리하자.
