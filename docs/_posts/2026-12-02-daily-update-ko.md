---
title: "OpenAI, ChatGPT·Codex 토큰 풀 통합 오늘 시행 — 개발자 반발 속 글로벌 리셋"
date: 2026-12-02
lang: ko
categories: [news]
tags: [openai, chatgpt, codex, github-copilot, anthropic, claude-code, aws, reflection-beam]
excerpt: "OpenAI가 ChatGPT와 Codex 사용량 한도를 하나의 토큰 풀로 합치며 글로벌 리셋을 단행한다. 개발자 커뮤니티는 용량 축소를 우려하며 강하게 반발 중이다."
---

12월의 시작과 함께 OpenAI가 AI 코딩 도구 경제 판을 다시 흔들고 있다. ChatGPT와 Codex의 사용량 한도가 하나의 토큰 풀로 합쳐지면서, 무거운 코딩 작업과 대화형 작업을 동시에 소화하던 개발자들이 "예산 배분" 전략을 새로 짜야 하는 상황이다. 한편 GitHub Copilot은 12월 14일 대규모 모델 퇴역을, AWS는 오픈 가중치 코딩 에이전트 모델 Reflection Beam을 각각 공개했다.

## OpenAI: 토큰 풀 통합, 개발자 불만 고조

Plus, Pro, Business 구독자의 ChatGPT와 Codex 사용량이 12월부터 하나의 토큰 기반 한도에서 차감된다([TechRepublic](https://www.techrepublic.com/article/news-chatgpt-codex-shared-usage-limits/)). 인스턴트 채팅은 면제되지만, 나머지 고급 기능은 통합 한도에 포함된다. 글로벌 사용량 리셋은 오늘 오후 4시(PST)경 예정이다([CryptoBriefing](https://cryptobriefing.com/openai-global-reset-chatgpt-work-codex/)). 커뮤니티에서는 "ChatGPT와 Codex는 용도가 다른데 한도를 왜 합치냐"는 반발이 거세다([The New Stack](https://thenewstack.io/openai-chatgpt-codex-shared-limits/)). OpenAI의 Tibo Sottiaux는 X를 통해 Pro 200 한도를 유지하겠다고 답했으나, 구체적인 수치 한도와 리셋 주기는 아직 미공개 상태다.

## GitHub Copilot: 12월 14일 모델 퇴역 + CLI 업데이트

GitHub가 12월 14일부터 모든 Copilot 환경에서 Claude Fable 5와 Claude Haiku 4.5를 퇴역시킨다([GitHub Changelog](https://github.blog/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december/)). 대체 모델은 Claude Fable 5.2와 Claude Haiku 5.5다. 별도로 Copilot CLI가 12월 1일 v1.0.118로 업데이트되어 도구 호출 출력 접기와 자식 프로세스 제어 스위치가 추가됐다. 12월 30일부터는 코드 리뷰 비용이 조직(org) 과금으로 기본 전환된다.

## Anthropic: Managed Agents 베타 + 차기 모델 연기

Anthropic이 Claude Managed Agents를 Amazon Bedrock에서 베타로 출시했다([Releasebot](https://releasebot.io/updates/anthropic/claude-developer-platform)). 서버 호스팅 에이전트를 관리형 샌드박스에서 실행할 수 있어 엔터프라이즈 고객의 에이전틱 워크플로 도입 장벽이 낮아진다. 한편 차기 프론티어 모델(Opus 5.6) 사전훈련은 Amodei의 11월 30일 에세이에 따르면 최소 1월로 연기된 상태다([AppleScoop](https://applescoop.org/story/anthropic-delays-next-claude-model-opus-5-6-pace-frontier-what-we-know)).

## AWS Reflection Beam: 에이전틱 코딩용 오픈 가중치 MoE 모델

AWS가 소프트웨어 이슈 해결, 코드 수정, 도구 호출, 중간 결과 처리에 특화된 Sparse Mixture-of-Experts 오픈 가중치 모델 Reflection Beam을 공개했다([AWS ML Blog](https://aws.amazon.com/blogs/machine-learning/introducing-reflection-beam-an-open-weight-model-for-agentic-coding-on-aws/)). SageMaker JumpStart에서 바로 사용 가능하며, Amazon의 Project C2가 LLM으로 22개 오픈소스 프로젝트에서 800건 이상의 안정성 버그를 발견했다는 소식도 함께 전해졌다.

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | Codex와 한도 통합, 글로벌 리셋 오늘 |
| Claude Code | 99 | — | Managed Agents 베타 출시 |
| Codex CLI | 99 | — | ChatGPT와 한도 공유, 개발자 반발 |
| Antigravity | 99 | — | 안정 |
| Claude AI | 99 | — | 차기 모델(Opus 5.6) 1월 연기 |
| GH Copilot | 99 | — | 12/14 모델 퇴역, CLI v1.0.118 |
| Windsurf | 89 | — | Devin Desktop 안정 |
| Aider | 68 | — | 유지보수 모드 |
| Cursor | 1 | — | OpenAI 차단 21일째, 132일 연속 바닥 |
| Gemini CLI | 1 | — | 소비자용 퇴역 완료 |

OpenAI의 한도 통합은 ChatGPT 대화형 작업과 Codex 코딩 작업을 동시에 사용하는 개발자에게 직접적으로 영향을 미친다. "어디에 토큰을 쓸지"가 새로운 전략적 고민이 된 시점이다.
