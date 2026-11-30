---
title: "D-Day: Sonnet 4.5 퇴역 완료, Opus 4.8 Fast Mode도 오늘부로 사라진다"
date: 2026-11-30
lang: ko
categories: [news]
tags: [anthropic, sonnet-4-5, opus-4-8, copilot-carbon, gemini-4-neon, ant-ipo, claude-ship, gpt-6-2-astra, cursor]
excerpt: "Sonnet 4.5와 Opus 4.8 Fast Mode가 오늘 공식 퇴역한다. 미이전 시스템은 즉시 에러를 맞게 되며, 내일은 Copilot Carbon 가격이 2배로 뛴다."
---

예고된 D-Day가 왔다. Anthropic의 이중 마감이 오늘 발효되면서 마이그레이션을 미룬 개발팀은 월요일 아침부터 장애에 직면한다. 한편 Copilot Carbon 가격 인상이 내일로 다가왔고, GPT-6.2 Astra는 ChatGPT 전면 확대를 마무리했다.

## Anthropic D-Day: Sonnet 4.5 퇴역 + Opus 4.8 Fast Mode 제거

오늘부로 Sonnet 4.5(`claude-sonnet-4-5-20250929`)가 Anthropic API에서 공식 퇴역한다([Anthropic Docs](https://platform.claude.com/docs/en/resources/model-deprecations)). 9월 30일 고지 이후 정확히 61일, 최소 60일 정책 대비 단 하루 여유였다([Mixed News](https://mixed-news.com/en/anthropic-deprecates-claude-sonnet-4-5-61-days-notice/)). 후속 모델 Sonnet 5.5로의 마이그레이션이 필수이며, 미이전 호출은 즉시 에러를 반환한다.

동시에 Opus 4.8 Fast Mode도 오늘 제거된다([Digital Applied](https://www.digitalapplied.com/blog/claude-opus-4-8-fast-mode-ends-november-30)). 이전 Opus 4.6 퇴역과 달리 이번에는 표준 속도로의 자동 폴백이 없다 — `speed: fast` 요청 자체가 에러를 반환한다([Claude Code Docs](https://code.claude.com/docs/en/fast-mode)). Anthropic은 Opus 5.5로의 이전을 권장하고 있다. 단, Amazon Bedrock과 Google Cloud는 자체 스케줄을 따르므로 플랫폼별 확인이 필요하다([Codersera](https://codersera.com/blog/claude-sonnet-4-5-retirement-migration-2026/)).

## Copilot Carbon D-1: 내일 가격 2배

GitHub Copilot의 Gemini 4 Carbon 도입 가격($2/$10 per MTok)이 내일 12월 1일부터 $4/$20으로 2배 인상된다([eWeek](https://www.eweek.com/news/google-gemini-4-carbon-api-pricing/)). 11월 18일 GA된 Gemini 4 Neon이 에이전틱 코딩에 특화된 저비용 대안으로 주목받고 있으며, 한 분석은 Neon의 토큰 가격을 입력 $3/출력 $15로 추정해 Carbon 인상 후 25% 저렴할 것으로 본다([Data Studios](https://www.datastudios.org/post/github-copilot-gemini-4-neon-3-15-per-1m-tokens-not-on-copilot-pro)). Google은 Neon을 Carbon과 Hydrogen 사이에 위치시키며 "가장 어려운 작업은 Carbon, 일상적 작업은 Hydrogen, 그 사이는 Neon"이라는 3단 전략을 명확히 했다([Google Blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/)).

## GPT-6.2 Astra, ChatGPT 전면 확대 완료

OpenAI의 GPT-6.2 Astra와 Sol이 11월 23일부터 Plus/Pro/Business/Enterprise 사용자 대상 ChatGPT에서 전면 사용 가능해졌다([Releasebot](https://releasebot.io/updates/openai/chatgpt)). Astra는 $8/$40/MTok으로 GPT-6 Astra 대비 20% 저렴하면서 전문 업무용, Sol은 $2/$10/MTok으로 일상 작업용이다. 11월 17일 Work·Codex 출시 이후 6일 만에 전 플랫폼 확대가 완료된 셈이다.

## Claude Ship 베타 7일째

11월 23일 출시된 Claude Ship이 베타 7일째를 맞았다([WOWTALE](https://en.wowtale.net/2026/11/25/236159/)). PR 리뷰·수정·승인을 AI 에이전트가 처리하는 이 도구는 초기 도입팀이 프로덕션 환경에서 테스트 중이다. ANT는 Nasdaq 상장 11일째로, $83 IPO → $111.50 개장 후 공개 시장 여정을 이어가고 있다([TechRepublic](https://www.techrepublic.com/article/news-anthropic-ipo-nasdaq-trading-debut/)).

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | GPT-6.2 Astra ChatGPT 전면 확대 완료 |
| Claude Code | 99 | — | D-Day Sonnet 4.5 퇴역, ANT 거래 11일째 |
| Codex CLI | 99 | — | v0.171 안정, 조용한 주간 |
| Antigravity | 99 | — | Gemini 4 Neon GA 12일째, 안정 |
| Claude AI | 99 | — | Sonnet 4.5 퇴역 + Opus 4.8 Fast Mode 제거 D-Day |
| GH Copilot | 99 | — | Carbon 가격 2배 D-1, Neon 대안 부상 |
| Windsurf | 89 | — | Devin Desktop 전환 후 안정 |
| Aider | 68 | — | 유지보수 모드, 44K 스타 |
| Cursor | 1 | — | OpenAI 차단 19일째, 130일 연속 바닥 |
| Gemini CLI | 1 | — | 퇴역 완료, Antigravity 전환 |

Anthropic 이중 마감이 발효되었다. 마이그레이션 미완료 시스템은 오늘부터 즉시 에러를 맞게 되며, 내일은 Copilot Carbon 가격 인상이 대기 중이다. 주말 사이 대응이 필요한 개발팀에게 여유는 없다.
