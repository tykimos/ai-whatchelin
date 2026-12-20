---
title: "GPT-5.6 퇴장 D-3, Claude Code MCP Skills 정식 출시"
date: 2026-12-20
lang: ko
categories: [news]
tags: [openai, gpt-5-6, claude-code, github-copilot, gpt-6-3-astra, grok-build, jules]
excerpt: "GPT-5.6 Sol·Terra 퇴장까지 3일. Claude Code가 MCP Skills를 정식 출시하고, Copilot에는 GPT-6.3 Astra가 순차 배포 중이다."
---

GPT-5.6 Sol·Terra 퇴장이 사흘 앞으로 다가왔다. 연말 마이그레이션 시계가 빠르게 돌아가는 가운데, Claude Code는 MCP Skills를 정식으로 열었고, GitHub Copilot은 GPT-6.3 Astra 배포를 확대하고 있다.

## Claude Code: MCP Skills 정식 출시

Claude Code v2.1.353이 12월 18일 출시되면서 MCP 서버 기반 Skills가 베타를 졸업하고 정식(GA) 단계에 진입했다([ai-tldr.dev](https://ai-tldr.dev/releases/anthropic-claude-code-2-1-353/)). 11월 v2.1.332에서 베타로 처음 선보인 이후 약 한 달 만이다([fourweekmba.com](https://fourweekmba.com/ai-claude-code-gets-mcp-server-skills-7-days-after-vs-code/)). 차단된 사이트·명령어를 거부하는 단축키, auto mode 차단 규칙 표시 등 편의성 개선도 함께 포함됐다. Pro·Max·Ultra 플랜에서 기본 활성화되며, Bedrock·Vertex·Foundry 환경은 관리자 설정이 필요하다.

## OpenAI: GPT-5.6 Sol·Terra 퇴장 D-3

12월 23일, GPT-5.6 Sol이 Chat·Work·Codex에서, Terra가 Work·Codex에서 제거된다([Magica](https://magica.com/news/openai-gpt-5-6-sol-terra-december-deprecation)). 기존 스레드는 GPT-6.2 Sol 또는 GPT-6.1 Terra로 자동 마이그레이션되지만, 모델별 프롬프트·출력 포맷에 의존하는 워크플로우는 사전 테스트가 필수다([Orbilontech](https://orbilontech.com/gpt-5-6-retirement-what-to-test/)). Daybreak Blue 사용자와 UAE 워크스페이스는 일부 예외가 적용될 수 있다. 주말 전에 교체 모델로 새 스레드를 열어 테스트하는 것을 권장한다.

## GitHub Copilot: GPT-6.3 Astra 순차 배포

12월 11일부터 GPT-6.3 Astra가 Pro+·Max·Business·Enterprise 사용자에게 순차 배포되고 있다([letsdatascience.com](https://letsdatascience.com/news/github-makes-openais-gpt-63-astra-generally-available-in-cop-842f0dfe)). GitHub에 따르면 GPT-6.2 Astra 대비 토큰 소비와 단계 수가 줄었고, 코드 리뷰에서는 GPT-6.1 Sol 대비 거의 두 배의 실제 이슈를 포착한다([alphasignal.ai](https://alphasignal.ai/news/github-ships-gpt-6-3-astra-to-copilot-catching-twice-as-many-code-bugs)). 코드 리뷰 30% 할인은 12월 31일까지 11일 남았으며, 프로모션 종료 후에도 자동 리뷰가 꺼지지 않으므로 필요 시 사전에 설정을 비활성화해야 한다.

## Google Jules: D-11 — 완전 종료 카운트다운

Jules는 11월 11일부터 읽기 전용이며 12월 31일에 완전히 종료된다([TechRadar](https://techradar.com/pro/google-kills-off-jules-its-ai-coding-agent-which-promised-to-do-all-the-jobs-you-didnt-want-to)). 세션 데이터와 설정은 종료 전까지만 내보낼 수 있고, Jules API·CLI를 호출하는 CI 파이프라인도 함께 중단된다([LeanOps Tech](https://leanopstech.com/blog/jules-shutdown-export/)). Google은 후속 플랫폼으로 Antigravity를 안내하고 있다.

## Grok Build: 리브랜드 회복 12일차

Grok Build(구 Cursor)가 41로 올라 12일 연속 상승세를 이어가고 있다([TestingCatalog](https://testingcatalog.com/cursor-becomes-grok-build-with-a-rewritten-agents-window)). Build Live Apps 기능으로 프롬프트만으로 웹 앱 배포가 가능해졌지만([TechRepublic](https://www.techrepublic.com/article/news-cursor-build-live-apps-features-pricing-security/)), 개발자 커뮤니티의 신뢰 회복은 여전히 과제로 남아 있다.

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | GPT-5.6 퇴장 D-3 |
| Claude Code | 99 | — | v2.1.353 MCP Skills GA |
| Codex CLI | 99 | — | 공유 사용량 풀 운영 중 |
| GH Copilot | 99 | — | GPT-6.3 Astra 순차 배포, 리뷰 할인 11일 |
| Antigravity | 99 | — | Jules 흡수 D-11 |
| Claude AI | 99 | — | 안정 운영 |
| Windsurf | 89 | — | 안정 운영 |
| Aider | 68 | — | 유지보수 모드 |
| Cursor | 41 | ↑2 | Grok Build 회복 12일차 |
| Gemini CLI | 1 | — | Antigravity CLI로 완전 대체 |

연말 마이그레이션 데드라인이 겹치는 시기다. 주말을 활용해 GPT-5.6 워크플로우 전환과 Jules 데이터 내보내기를 마무리하자.
