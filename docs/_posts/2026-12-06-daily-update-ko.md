---
title: "Grok Build @Build 전환 D-1 — 내일 Cursor가 완전히 사라진다"
date: 2026-12-06
lang: ko
categories: [news]
tags: [grok-build, github-copilot, claude-code, anthropic, openai, codex-cli]
excerpt: "SpaceX의 Cursor→Grok Build 브랜드 전환이 내일 완료된다. Copilot은 12월 14일 6개 모델을 일괄 퇴역시키고 MCP 커넥터 17종을 추가했다. OpenAI는 ChatGPT·Codex 사용량 한도를 통합한다."
---

내일이면 @Cursor 태그가 역사 속으로 사라진다. 12월 7일 Slack·GitHub·Linear·Jira 전반에서 @Build로 일괄 전환되며, SpaceX의 8월 인수 이후 첫 대규모 브랜드 교체가 마무리된다([TechRepublic](https://www.techrepublic.com/article/news-cursor-grok-build-changes-existing-users/)). 기존 에이전트 세션과 서드파티 모델은 그대로 유지되지만, 엔터프라이즈 팀의 자동화 스크립트 호환성이 최대 관심사다([letsdatascience](https://letsdatascience.com/blog/cursor-is-now-grok-build-openai-models-on-a-countdown)).

## GitHub Copilot: 12월 14일 모델 6종 일괄 퇴역

GitHub이 12월 14일부로 Copilot에서 Claude Fable 5, Gemini 3.8 Flash, Grok 4.6, Kimi K3 등 6개 모델을 퇴역시킨다([GitHub Changelog](https://blog.github.com/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december/)). 각 모델별 대체 추천이 함께 제공된다. Claude Haiku 4.5는 개인 연간 플랜 가입자에 한해 유지된다([CASRAI](https://casrai.org/news/github-copilot-december-model-deprecations-2026)). MAI-Code-1.1-Flash는 12월 18일 별도 퇴역 예정이다.

## GitHub Copilot: MCP 커넥터 17종 추가 및 보안 스캔

12월 3일 Copilot에 Azure DevOps, Cypress, Trello, Semgrep 등 17개 서비스가 GitHub 인증 MCP 서버로 퍼블릭 프리뷰 추가됐다([shattered.io](https://shattered.io/github-copilot-mcp-connectors-eight-added-public-preview-acp-dec-4)). 같은 날 코드 리뷰에 의존성 취약점 스캔과 라이선스 준수 스캔도 퍼블릭 프리뷰로 도입됐다([CostGoat](https://costgoat.com/pricing/github-copilot)). 서버 간 인증(Server-to-Server Auth)도 GA로 전환돼, Copilot SDK 기반 서비스와 에이전트가 조직 수준 요청에 단기 토큰을 사용할 수 있게 됐다. 코드 리뷰 과금이 12월 30일부터 조직 기본값으로 전환된다([The Optimist](https://theoptimist.news/github-microsoft-copilot-december-1-billing-changes/)).

## OpenAI: ChatGPT·Codex 사용량 한도 통합

12월부터 Plus·Pro·Business 구독자의 ChatGPT와 Codex 사용량 한도가 단일 풀로 통합된다([NewsBytes](https://www.newsbytesapp.com/news/science/openai-merges-chatgpt-codex-limits-for-subscribers-in-december-2026/tldr)). 인스턴트 모델 대화는 한도에서 제외된다. Codex CLI는 v0.174.0(12/3)으로 업데이트돼 클라우드 채팅 컨트롤, 도킹 가능한 Agent Command Center, 구성 가능한 추론 요약 기능이 추가됐다([Releasebot](https://releasebot.io/updates/openai/codex)).

## Claude Managed Agents: Bedrock 퍼블릭 프리뷰 안착

12월 1일 출시된 Claude Managed Agents가 Amazon Bedrock에서 퍼블릭 프리뷰로 운영 중이다([claude.com](https://claude.com/blog/claude-managed-agents-for-amazon-bedrock)). 프롬프트·출력·세션 히스토리가 모두 AWS 내에 머무르며, 별도 에이전트 서비스 비용 없이 기존 Bedrock Claude 모델 요금만 적용된다.

## Anthropic: Sonnet 4.6 퇴장 D-2, 차기 모델은 1월

Claude Sonnet 4.6이 12월 8일 Free·Pro·Max·Ultra 플랜의 모델 선택기에서 제거된다([noder.ai](https://noder.ai/blog/claude-releases-2026/)). Anthropic은 차기 프론티어 모델 사전학습을 2027년 1월로 연기한 상태이며, 미사용 분류기 개선이 선행 조건이라고 밝혔다([AppleScoop](https://applescoop.org/story/anthropic-delays-next-claude-model-opus-5-6-pace-frontier-what-we-know)). Claude Code v2.1.336(12/3)은 엔터프라이즈 관리 콘솔 훅·Bedrock 로그인·서브에이전트 기동 속도 개선을 포함한다([claudekit](https://claudekit.io/en/updates/claude-code-2-1-336/)).

## Copilot Fusion: 에이전트 지수 1위 등극

Artificial Analysis 코딩 에이전트 지수 v2.0에서 Copilot Fusion Max가 60점·$5.59/작업으로 1위를 차지했다([Artificial Analysis](https://artificialanalysis.ai/articles/github-copilot-fusion-orchestrates-anthropic-and-openai-models-to-balance-performance-and-cost)). Claude Code(Opus 5.5 Max)는 62점이지만 비용이 $11.42로 두 배 이상이다. GitHub이 평가를 후원했다는 점은 감안해야 한다.

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | ChatGPT·Codex 사용량 한도 통합 |
| Claude Code | 99 | — | Managed Agents Bedrock 프리뷰, v2.1.336 |
| Codex CLI | 99 | — | v0.174.0 Agent Command Center 추가 |
| GH Copilot | 99 | — | 12/14 모델 6종 퇴역, MCP 커넥터 17종, Fusion 지수 1위 |
| Antigravity | 99 | — | Gemini 4 Neon 안정 |
| Claude AI | 99 | — | Sonnet 4.6 퇴장 D-2, 차기 모델 1월 |
| Windsurf | 89 | — | Devin Desktop 안정 운영 |
| Aider | 68 | — | 유지보수 모드 |
| Grok Build | 13 | ↑2 | @Build 전환 D-1 |
| Gemini CLI | 1 | — | Antigravity CLI로 대체 완료 |

@Build 전환 전야제 — 내일이 지나면 Cursor라는 이름은 코딩 도구 역사에서만 남게 된다. Copilot은 12월 한 달간 모델 대청소와 MCP 확장을 동시에 진행하며 플랫폼 재편에 나섰고, OpenAI는 ChatGPT·Codex 경계를 허물고 있다.
