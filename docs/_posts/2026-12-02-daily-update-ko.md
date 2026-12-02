---
title: "OpenAI, ChatGPT·Codex 한도 오늘 통합 — 토큰 풀 하나로 묶인다"
date: 2026-12-02
lang: ko
categories: [news]
tags: [openai, chatgpt, codex, github-copilot, anthropic, claude, amazon, ergo]
excerpt: "OpenAI가 Plus·Pro·Business 구독자의 ChatGPT와 Codex 사용량 한도를 12월부터 하나의 토큰 풀로 통합한다. 오늘 오후 4시(PST) 글로벌 리셋이 예정되어 있다."
---

12월 둘째 날, OpenAI가 AI 코딩 도구 경제를 한 번 더 흔들고 있다. ChatGPT와 Codex의 사용량 한도가 하나의 토큰 풀로 합쳐지며, 오늘 오후 4시(PST)경 글로벌 리셋이 예정되어 있다. 한편 GitHub Copilot은 12월 14일 대규모 모델 퇴역을, Anthropic은 Managed Agents 베타를 각각 예고하며 연말 개발자 생태계 판도가 빠르게 움직이고 있다.

## OpenAI: ChatGPT·Codex 사용량 한도 오늘 통합

Plus, Pro, Business 구독자의 ChatGPT와 Codex 사용량이 12월부터 하나의 토큰 풀에서 차감된다([TechRepublic](https://www.techrepublic.com/article/news-chatgpt-codex-shared-usage-limits/)). 인스턴트 채팅은 면제되지만, 나머지 고급 기능은 통합 한도에 포함된다. 글로벌 사용량 리셋은 오늘(12월 2일) 오후 4시(PST)경으로 예정되어 있으며([CryptoBriefing](https://cryptobriefing.com/openai-global-reset-chatgpt-work-codex/)), Free·Go·Enterprise·Edu 계정은 이번 변경에 해당하지 않는다. OpenAI는 아직 구체적인 수치 한도와 리셋 주기를 공개하지 않았다([NewsBytesApp](https://www.newsbytesapp.com/news/science/openai-merges-chatgpt-codex-limits-for-subscribers-in-december-2026/tldr)).

## GitHub Copilot: 12월 14일 모델 대규모 퇴역 예고

GitHub가 12월 14일부터 모든 Copilot 환경에서 Claude Fable 5와 Claude Haiku 4.5를 퇴역시킨다고 공식 변경 로그에 발표했다([GitHub Changelog](https://github.blog/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december/)). 대체 모델은 Claude Fable 5.2와 Claude Haiku 5.5로 지정됐다. 별도로 Copilot CLI가 v1.0.118로 업데이트되어 도구 호출 실행을 한 줄로 접는 기능과 자식 프로세스 제어 스위치가 추가됐다([Havoptic](https://www.havoptic.com/tools/github-copilot)). 또한 12월 30일부터 라이선스 보유 멤버의 코드 리뷰 비용이 조직(org) 과금으로 기본 전환된다([omidsaffari.com](https://omidsaffari.com/blog/claude-code-vs-github-copilot-2026)).

## Anthropic: Claude Managed Agents 베타, Bedrock에 출시

Anthropic이 Claude Managed Agents를 Amazon Bedrock에서 베타로 출시했다([Releasebot](https://releasebot.io/updates/anthropic/claude-developer-platform)). 서버 호스팅 에이전트를 관리형 샌드박스에서 실행할 수 있는 기능으로, 엔터프라이즈 고객의 에이전틱 워크플로 도입 장벽을 낮추는 것이 목표다. 한편 차기 프론티어 모델 사전훈련은 Amodei의 11월 30일 에세이에 따라 최소 1월로 연기된 상태를 유지하고 있다([AppleScoop](https://applescoop.org/story/anthropic-delays-next-claude-model-opus-5-6-pace-frontier-what-we-know)).

## Amazon Ergo: 소프트웨어 엔지니어링 특화 오픈 가중치 모델

Amazon이 소프트웨어 엔지니어링 작업에 최적화된 오픈 가중치 모델 Ergo를 공개했다([AI Agent Store](https://aiagentstore.ai/ai-agent-news/topic/coding/2026-12-01)). 엔터프라이즈 에이전틱 워크플로에 맞춤 설계되었으며, AWS의 Project C2가 LLM을 활용해 22개 오픈소스 프로젝트에서 800개 이상의 안정성 버그를 발견했다는 소식도 함께 전해졌다.

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | Codex와 한도 통합, 글로벌 리셋 오늘 |
| Claude Code | 99 | — | Managed Agents 베타 출시 |
| Codex CLI | 99 | — | ChatGPT와 한도 통합 |
| Antigravity | 99 | — | 안정 |
| Claude AI | 99 | — | 차기 모델 1월 연기 유지 |
| GH Copilot | 99 | — | 12/14 모델 퇴역 예고, CLI v1.0.118 |
| Windsurf | 89 | — | Devin Desktop 안정 |
| Aider | 68 | — | 유지보수 모드 |
| Cursor | 1 | — | OpenAI 차단 21일째, 132일 연속 바닥 |
| Gemini CLI | 1 | — | 퇴역 완료 |

OpenAI의 사용량 한도 통합은 ChatGPT 헤비 유저이면서 Codex를 함께 쓰는 개발자에게 직접적인 영향을 준다. 토큰을 어디에 얼마나 쓸지 전략적 선택이 필요해진 시점이다.
