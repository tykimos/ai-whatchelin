---
title: "Grok Build @Build 전환 D-1 — 내일 Cursor가 완전히 사라진다"
date: 2026-12-06
lang: ko
categories: [news]
tags: [grok-build, github-copilot, claude-code, anthropic, openai, codex-cli]
excerpt: "SpaceX의 Cursor→Grok Build 브랜드 전환이 내일 완료된다. Copilot은 코드 리뷰에 보안 스캔을 추가했고, Claude Managed Agents가 Bedrock에 안착했다."
---

내일이면 @Cursor 태그가 역사 속으로 사라진다. 12월 7일 Slack·GitHub·Linear·Jira 전반에서 @Build로 일괄 전환되며, SpaceX의 8월 인수 이후 첫 대규모 브랜드 교체가 마무리된다([TechRepublic](https://www.techrepublic.com/article/news-cursor-grok-build-changes-existing-users/)). 기존 에이전트 세션과 서드파티 모델은 그대로 유지되지만, 엔터프라이즈 팀의 자동화 스크립트 호환성이 최대 관심사다([letsdatascience](https://letsdatascience.com/news/spacexsi-renames-cursor-as-grok-build-rewrites-agents-window-3a1a7912)).

## GitHub Copilot: 코드 리뷰에 보안 스캔 2종 추가

12월 3일 Copilot 코드 리뷰에 의존성 취약점 스캔과 라이선스 준수 스캔이 퍼블릭 프리뷰로 추가됐다([CostGoat](https://costgoat.com/pricing/github-copilot)). 두 기능 모두 기본 비활성화 상태이며, 레포·조직 단위로 관리자가 활성화해야 한다. AI 크레딧을 추가로 소모한다는 점이 주의 사항이다. 한편, 코드 리뷰 과금이 12월 30일부터 조직 기본값으로 전환된다([The Optimist](https://theoptimist.news/github-microsoft-copilot-december-1-billing-changes/)).

## Claude Managed Agents: Bedrock 퍼블릭 프리뷰 안착

12월 1일 출시된 Claude Managed Agents가 Amazon Bedrock에서 퍼블릭 프리뷰로 운영 중이다([claude.com](https://claude.com/blog/claude-managed-agents-for-amazon-bedrock)). 프롬프트·출력·세션 히스토리가 모두 AWS 내에 머무르며, 별도 에이전트 서비스 비용 없이 기존 Bedrock Claude 모델 요금만 적용된다. IAM으로 접근 제어하고, EventBridge로 스케줄링, AgentCore Gateway로 MCP 도구에 접근할 수 있어 엔터프라이즈 워크플로 통합이 한결 쉬워졌다.

## Anthropic: Sonnet 4.6 퇴장 D-2, 차기 모델은 1월

Claude Sonnet 4.6이 12월 8일 Free·Pro·Max·Ultra 플랜의 모델 선택기에서 제거된다([noder.ai](https://noder.ai/blog/claude-releases-2026/)). Anthropic은 차기 프론티어 모델 사전학습을 2027년 1월로 연기한 상태이며, 미사용 분류기 개선이 선행 조건이라고 밝혔다([AppleScoop](https://applescoop.org/story/anthropic-delays-next-claude-model-opus-5-6-pace-frontier-what-we-know)).

## Claude Code v2.1.336: 엔터프라이즈 관리 콘솔 통합

12월 3일 출시된 Claude Code v2.1.336에 엔터프라이즈 관리 콘솔 훅·상태 표시줄 연동, Bedrock 로그인, 서브에이전트 기동 속도 개선이 포함됐다([claudekit](https://claudekit.io/en/updates/claude-code-2-1-336/)). 상태 표시줄의 컨텍스트 비율 표시와 관리형 훅에 전달되는 베이스 URL이 변경됐으므로 기존 훅 사용자는 확인이 필요하다. 한편, Apple 자회사 Claris가 12월 2일 FileMaker Pro용 에이전트 개발 키트 얼리 액세스를 공개해 Claude Code·Codex·Grok Build로 FileMaker 앱을 빌드할 수 있게 됐다([9to5Mac](https://9to5mac.com/2026/12/02/you-can-now-build-apps-with-ai-coding-agents-in-filemaker-pro/)).

## Copilot Fusion: 에이전트 지수 1위 등극

Artificial Analysis 코딩 에이전트 지수 v2.0에서 Copilot Fusion Max가 60점·$5.59/작업으로 1위를 차지했다([Artificial Analysis](https://artificialanalysis.ai/articles/github-copilot-fusion-orchestrates-anthropic-and-openai-models-to-balance-performance-and-cost)). Claude Code(Opus 5.5 Max)는 62점이지만 비용이 $11.42로 두 배 이상이다. Terminal-Bench 4.0·FrontierCode·SWE-Atlas-QnA-AA 세 벤치마크 균등 가중이며, GitHub이 평가를 후원했다는 점은 감안해야 한다. Terminal-Bench 4.1에서는 Copilot Fusion Max가 71.2% 해결률로 Opus 5.5·Fable 5.2를 5.4%포인트 앞섰다([GitHub Blog](https://github.blog/changelog/2026-11-17-github-copilot-fusion-updates-more-availability-benchmarks-and-models)).

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | 토큰 풀 통합 안정, Sol 퇴역 12/23 |
| Claude Code | 99 | — | Managed Agents Bedrock 프리뷰 |
| Codex CLI | 99 | — | v0.173.0 안정 운영 |
| GH Copilot | 99 | — | 코드 리뷰 보안 스캔 추가, Fusion 지수 1위 |
| Antigravity | 99 | — | Gemini 4 Neon 안정 |
| Claude AI | 99 | — | Sonnet 4.6 퇴장 D-2, 차기 모델 1월 |
| Windsurf | 89 | — | Devin Desktop 안정 운영 |
| Aider | 68 | — | 유지보수 모드 |
| Grok Build | 13 | ↑2 | @Build 전환 D-1 |
| Gemini CLI | 1 | — | Antigravity CLI로 대체 완료 |

@Build 전환 전야제 — 내일이 지나면 Cursor라는 이름은 코딩 도구 역사에서만 남게 된다. 한편 Copilot은 보안 리뷰, Anthropic은 Bedrock 에이전트로 각각 엔터프라이즈 영토를 넓히고 있다.
