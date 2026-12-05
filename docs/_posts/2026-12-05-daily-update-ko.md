---
title: "Amazon Ergo 1.1T 오픈소스 코딩 모델 공개, OpenAI 토큰 풀 통합 — 12월 비용 대개편"
date: 2026-12-05
lang: ko
categories: [news]
tags: [amazon, ergo, openai, codex-cli, github-copilot, anthropic, claude-code, grok-build, filemaker]
excerpt: "Amazon이 1.1조 파라미터 오픈 웨이트 코딩 모델 Ergo를 공개했고, OpenAI는 ChatGPT·Codex 한도 통합을 시행했다. Copilot Fusion 프로모 할인 종료, @Build 전환 D-2."
---

12월 첫째 주, AI 코딩 도구 시장에 굵직한 소식이 겹쳤다. Amazon이 오픈 웨이트 코딩 모델 Ergo를 공개하며 모델 경쟁에 본격 참전했고, OpenAI는 ChatGPT·Codex 사용 한도를 하나의 토큰 풀로 통합했다([NewsBytes](https://www.newsbytesapp.com/news/science/openai-merges-chatgpt-codex-limits-for-subscribers-in-december-2026/tldr)). 비용 구조 재편과 오픈소스 모델 경쟁이 동시에 진행되는 국면이다.

## Amazon Ergo: 1.1조 파라미터 오픈 웨이트 코딩 모델

Amazon이 12월 1일 Ergo를 공개했다([Decrypt](https://decrypt.co/384382/amazon-unveils-ergo-massive-open-ai-model-agentic-coding)). 총 파라미터 1.1조, 토큰당 활성 파라미터 550억의 MoE(Mixture-of-Experts) 구조로, 미국 오픈 웨이트 모델 중 7개 코딩 벤치마크에서 1위를 기록했다고 Amazon은 주장한다([Analytics India Mag](https://analyticsindiamag.com/ai-news/anthropic-investor-amazon-unveils-ergo-a-11-trillion-parameter-open-weights-model)). Bedrock·SageMaker AI에서 제공되며, Hugging Face에서 가중치를 다운로드해 SGLang·vLLM으로 자체 호스팅도 가능하다. API 가격은 입력 100만 토큰당 $1, 출력 100만 토큰당 $3으로 경쟁력 있는 수준이다([Neowin](https://neowin.net/news/amazon-releases-ergo-its-first-open-weight-ai-model-with-over-1t-parameters)). Claude Code, Codex, OpenCode, Kiro와 호환된다.

## OpenAI: ChatGPT·Codex 한도 통합과 Pro 200 한도 유지

Plus, Pro, Business 구독자의 ChatGPT와 Codex가 하나의 사용량 풀을 공유하게 됐다([TechRepublic](https://www.techrepublic.com/article/chatgpt-codex-shared-usage-limits/)). 인스턴트 채팅은 제외되지만, Codex 에이전트 세션이 ChatGPT 예산을 잠식할 수 있다는 우려가 커지고 있다. Pro 200 한도 절반 삭감 계획은 사용자 반발 후 철회됐다([OpenAI Community](https://community.openai.com/t/codex-rate-limits-discussion-thread/1378553)). GPT-5.6 Sol은 12월 23일 Chat·Work·Codex에서 퇴역 예정이며, Daybreak Blue에서는 유지된다([Releasebot](https://releasebot.io/updates/openai)).

## Codex CLI v0.173.0: 공유 MCP와 클라우드 세션

12월 2일 출시된 v0.173.0은 커스텀 상태 라인, 마크다운 렌더링 개선, 세션 간 MCP 연결 공유, 클라우드 대화형 세션 플래그를 추가했다([Releasebot](https://releasebot.io/updates/openai/chatgpt)). 세션마다 MCP 서버를 중복 기동하지 않아도 되는 점이 실용적이다.

## GitHub Copilot: 모델 대정리 — Opus 4.8 fast 제거, MAI Code 2 Flash 예고

Copilot Fusion의 30% 프로모션 할인이 11월 30일 만료됐고([The Optimist](https://theoptimist.news/github-microsoft-copilot-december-1-billing-changes/)), 같은 날 Claude Opus 4.8의 fast 변형도 모든 Copilot 경험에서 제거됐다([labmemo](https://labmemo.com/github-copilot-updates-2026-12/)). 12월 18일에는 MAI-Code-1.1-Flash가 퇴역하고 MAI Code 2 Flash로 교체된다([GitHub Blog](https://github.blog/changelog/2026-11-17-upcoming-deprecation-of-mai-code-1-1-flash-in-december)). JetBrains 플러그인에는 반복 작업 예약 기능인 'Automation' 프리뷰가 추가됐다.

## Claude Code v2.1.335: 빠른 릴리스 행진

Anthropic의 Claude Code가 12월 1일 v2.1.334, 12월 2일 v2.1.335를 연달아 출시했다([claudekit](https://claudekit.io/en/updates/claude-code-2-1-334/)). v2.1.334는 283개 변경사항(수정 201건)을 담았고, 자동 컴팩션이 1M 토큰 모델에서 약 400K 지점에서 발동하도록 조정됐다([changelog](https://blakecrosley.com/guides/claude-code/changelog)). 차기 프론티어 모델 훈련은 2027년 1월로 연기된 상태다([AppleScoop](https://applescoop.org/story/anthropic-delays-next-claude-model-opus-5-6-pace-frontier-what-we-know)).

## Grok Build: @Build 전환 D-2

12월 7일 @Build 태그 전환을 이틀 앞두고 있다([247 Wall St.](https://247wallst.com/investing/2026/12/01/the-cursor-name-is-gone-spacex-just-renamed-it-grok-build/)). Slack·GitHub·Linear·Jira 전반에서 @Cursor가 @Build로 바뀐다. SpaceX가 Cursor를 인수 완료한 후 첫 대규모 브랜드 전환으로, OpenAI 모델 없이 재편한 생태계의 실전 성능이 시험대에 오른다([The Next Web](https://thenextweb.com/news/grok-build-cursor-rename-spacexsi-agents-window)).

## FileMaker Pro: AI 코딩 에이전트 연동 개시

Claris가 12월 2일 Agentic Development Kit의 얼리 액세스를 공개했다([9to5Mac](https://9to5mac.com/2026/12/02/you-can-now-build-apps-with-ai-coding-agents-in-filemaker-pro/)). Claude Code, Codex, Grok Build 등이 FileMaker 프로젝트 내에서 직접 비즈니스 앱을 빌드·수정할 수 있게 됐다. 로우코드와 AI 에이전트의 접점이 확대되는 신호다.

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | GPT-6.2 Astra/Sol 배포, 토큰 풀 통합 시행 |
| Claude Code | 99 | — | v2.1.335 출시, 에이전트 지수 1위 유지 |
| Codex CLI | 99 | — | v0.173.0 출시, 공유 한도 논란 |
| GH Copilot | 99 | — | Fusion 프로모 종료, Opus 4.8 fast 제거 |
| Antigravity | 99 | — | Gemini 4 Neon 안정 |
| Claude AI | 99 | — | Opus 5.5 정착, 차기 모델 1월 |
| Windsurf | 89 | — | Devin Desktop 안정 운영 |
| Aider | 68 | — | 유지보수 모드 |
| Grok Build | 11 | ↑2 | @Build 전환 D-2 |
| Gemini CLI | 1 | — | Antigravity CLI로 대체 완료 |

Amazon Ergo의 등장으로 오픈 웨이트 코딩 모델 시장이 본격 경쟁 국면에 진입했다. 비용 대격변과 함께, 모델 선택지가 넓어지며 개발자들의 도구 운영 전략이 더욱 복잡해지고 있다.
