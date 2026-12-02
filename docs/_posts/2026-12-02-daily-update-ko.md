---
title: "Cursor 사라지다 — SpaceX, 공식 'Grok Build'로 리브랜딩 완료"
date: 2026-12-02
lang: ko
categories: [news]
tags: [cursor, grok-build, spacex, openai, chatgpt, codex, github-copilot, anthropic, claude-code, aws, reflection-beam]
excerpt: "SpaceX가 11월 30일 Cursor를 공식적으로 Grok Build로 리브랜딩했다. 12월 7일부터 @Cursor 태그도 @Build로 전환된다. 한편 OpenAI는 ChatGPT-Codex 토큰 풀 통합을 시행하고, GitHub Copilot은 12월 14일 대규모 모델 퇴역을 예고했다."
---

Cursor라는 이름이 역사 속으로 사라졌다. SpaceX가 11월 30일 Cursor 데스크톱 앱과 기존 Grok Build 터미널 도구를 하나의 브랜드로 통합하며, 한때 AI 코딩 에디터 시장을 이끌던 이름에 마침표를 찍었다. 한편 OpenAI는 ChatGPT와 Codex 사용량 한도를 하나로 합치며 개발자 반발에 직면하고, GitHub Copilot은 12월 14일 6개 모델 대량 퇴역을 준비하고 있다.

## Cursor → Grok Build: 공식 리브랜딩

SpaceX가 $60B(일부 보도에선 $42.5B+$23.4B 주식 보상) 인수를 완료한 지 약 3개월 만에, Cursor 데스크톱 앱이 공식적으로 Grok Build 데스크톱 앱이 됐다([grok.com](https://grok.com/news/cursor-is-now-grok-build)). 터미널 버전도 Cursor의 에이전트 하니스를 탑재했으며, 12월 7일부터 Slack/GitHub/Linear/Jira에서 @Cursor 태그가 @Build로 전환된다([9to5Mac](https://9to5mac.com/2026/11/30/spacex-gives-cursor-a-new-name-and-faster-interface/)). Anthropic, Google, 오픈 모델 지원이 추가됐지만 OpenAI 모델은 여전히 빠져 있다([The New Stack](https://thenewstack.io/spacex-cursor-grok-build/)). 중립성을 이유로 Cursor를 택했던 개발자들에게 이번 리브랜딩이 "Grok 락인"으로 느껴질 수 있다는 우려가 나온다([Yahoo Finance](https://finance.yahoo.com/technology/ai/articles/cursor-name-gone-spacex-just-180245367.html)).

## OpenAI: ChatGPT-Codex 토큰 풀 통합, 개발자 반발

Plus, Pro, Business 구독자의 ChatGPT와 Codex 사용량이 12월부터 하나의 토큰 기반 한도에서 차감된다([TechRepublic](https://www.techrepublic.com/article/news-chatgpt-codex-shared-usage-limits/)). 인스턴트 채팅은 면제되지만 나머지 고급 기능은 통합 한도에 포함된다. 커뮤니티에서는 "ChatGPT와 Codex는 용도가 다른데 한도를 왜 합치냐"는 반발이 거세다([The New Stack](https://thenewstack.io/openai-chatgpt-codex-shared-limits/)). OpenAI는 풀 크기를 공개하지 않은 상태다.

## GitHub Copilot: 12월 14일 6개 모델 퇴역

GitHub가 12월 14일 Copilot 전 환경에서 6개 모델을 퇴역시킨다: Claude Fable 5, Claude Haiku 4.5, Gemini 3.8 Flash, Gemini 4 Argon, Grok 4.6, Kimi K3([GitHub Changelog](https://github.blog/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december)). 대체 모델(Claude Fable 5.2, Claude Haiku 5.5, Gemini 4 Hydrogen 등)은 Business/Enterprise 고객에게 자동 활성화된다([SmartScope](https://smartscope.blog/en/blog/github-copilot-6-models-deprecated-december-14-2026-2026/)). 연간 개인 구독자는 Claude Haiku 4.5를 계속 사용할 수 있다.

## Anthropic: Managed Agents 베타 + Opus 5.6 연기

Anthropic이 Claude Managed Agents를 Claude Platform on AWS에서 베타로 출시했다([platform.claude.com](https://platform.claude.com/docs/en/managed-agents/overview)). 서버 호스팅 에이전트를 관리형 샌드박스에서 실행할 수 있어 에이전틱 워크플로 도입 장벽이 낮아진다. 차기 프론티어 모델(Opus 5.6) 사전훈련은 Amodei의 "속도 조절" 에세이 이후 최소 2027년 1월까지 연기된 것으로 보인다([The New Stack](https://thenewstack.io/anthropic-mythos-safety-pace)).

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | Codex와 한도 통합, 풀 크기 미공개 |
| Claude Code | 99 | — | Managed Agents 베타, Fable 5.2 디폴트 |
| Codex CLI | 99 | — | ChatGPT와 한도 공유, 개발자 반발 |
| Antigravity | 99 | — | 안정 |
| Claude AI | 99 | — | Opus 5.6 연기, Opus 5.5 최고 성능 유지 |
| GH Copilot | 99 | — | 12/14 6개 모델 퇴역, CLI v1.0.118 |
| Windsurf | 89 | — | Devin Desktop 안정 |
| Aider | 68 | — | 유지보수 모드 |
| Cursor/Grok Build | 5 | ↑4 | Grok Build 리브랜딩 완료, 12/7 @Build 전환 |
| Gemini CLI | 1 | — | Antigravity CLI로 대체 완료 |

Cursor → Grok Build 리브랜딩으로 점수가 소폭 상승했지만, OpenAI 모델 부재와 Grok 락인 우려가 개발자 복귀를 가로막고 있다. "도구 이름이 바뀐다고 신뢰가 돌아오진 않는다"는 커뮤니티 분위기다.
