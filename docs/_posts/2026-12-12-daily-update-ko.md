---
title: "Copilot Fusion 전면 개방, Azure 복원 에이전트 등장 — 12월 셋째 주 대전환 임박"
date: 2026-12-12
lang: ko
categories: [news]
tags: [github-copilot, chatgpt, claude-code, codex-cli, azure, grok-build]
excerpt: "Copilot Fusion이 모든 플랜에 GA 되고, Microsoft가 Azure Resiliency Agent를 공개했다. Codex CLI는 v0.176.0으로 승인 기본값 전환 — 일요일 모델 대청소를 앞두고 도구들이 한 단계 더 진화하고 있다."
---

Copilot이 Fusion 아키텍처를 전 플랜에 걸쳐 정식 출시하고, Microsoft는 인프라 취약점을 사전 탐지하는 Azure Resiliency Agent를 Copilot에 연결했다. Codex CLI도 v0.176.0에서 승인(approvals)을 기본 활성화로 전환하며 보안 체계를 강화했다. 이번 주말 Copilot 모델 6종 퇴역을 코앞에 둔 시점에서, 주요 도구들이 레거시를 정리하면서 동시에 차세대 기능을 쌓아올리고 있다.

## GitHub Copilot: Fusion GA — 모든 플랜에서 최적 모델 자동 라우팅

12월 7일, Copilot Fusion이 모든 Copilot 플랜에서 정식(GA) 출시됐다([The Daily Scrum News](https://www.thedailyscrumnews.com/github-copilot-fusion-becomes-generally-available-on-all-copilot-plans/)). Fusion은 에이전트 코딩의 각 턴마다 최적의 모델·워크플로·연산량을 자동 선택하는 아키텍처로, 개발자가 모델을 직접 고를 필요 없이 작업 특성에 맞는 추론이 자동 적용된다. 11월 30일 종료된 30% 프로모션 할인 이후 12월부터 표준 AI Credit 과금이 시작된 가운데([The Optimist](https://theoptimist.news/github-microsoft-copilot-december-1-billing-changes/)), Fusion은 비용 효율과 성능을 동시에 잡으려는 GitHub의 핵심 전략이 됐다.

특히 이번 GA에는 GPT-6.3 Astra가 에이전트 코딩 및 장시간 태스크 전용 모델로 추가됐다. 일요일(12/14) 6종 모델 퇴역과 맞물려, Copilot 사용자의 모델 경험이 한 주 만에 급격히 재편되는 셈이다.

## Azure Resiliency Agent: Copilot에서 인프라 취약점 사전 탐지

12월 11일, Microsoft가 Azure Resiliency Agent를 GitHub Copilot의 VS Code 및 Copilot CLI에 제한 프리뷰로 공개했다([Windows Report](https://windowsreport.com/microsoft-brings-the-new-azure-resiliency-agent-to-github-copilot-for-spotting-infrastructure-gaps)). 이 에이전트는 Azure 인프라 구성의 복원력 격차를 자동으로 스캔하고, 가용 영역 미설정이나 백업 미구성 같은 약점을 Copilot 채팅에서 직접 경고해 준다. 코드 에디터 안에서 인프라 보안까지 관리하려는 Microsoft의 "개발자 플랫폼 올인원" 전략이 한층 구체화된 움직임이다.

## Codex CLI v0.176.0: 승인(Approvals) 기본 활성화

Codex CLI가 v0.176.0(12월 10일)에서 승인(approvals)을 기본 활성화로 전환했다([Tech Insider](https://tech-insider.org/codex-cli-0-163-ai-coding-agents-2026/)). 이전까지는 개발자가 명시적으로 활성화해야 했던 코드 실행 승인이 이제 기본 동작이 된다. 아카이브된 채팅 검색 기능도 함께 추가됐다. 하루 전 출시된 v0.175.0에서는 스크립트에서 클라우드 태스크를 직접 실행하는 기능이 도입된 바 있어, 이틀 연속 중요 업데이트가 이어진 셈이다. OpenAI의 개인 AI 에이전트 프레임워크인 'Dots' 지원도 피처 플래그 뒤에서 개발 중인 것으로 확인됐다([Testing Catalog](https://www.testingcatalog.com/openai-preparing-to-release-dots-support-for-codex-cli/)).

## Claude Code: 엔터프라이즈 관리 콘솔 강화, Sonnet 4.6 D-5

Claude Code의 Enterprise Admin Console이 12월 첫째 주 연속 업데이트를 받았다. Hooks와 상태 표시줄을 관리자 콘솔에서 직접 설정할 수 있게 됐고, 12월 8일에는 조직 전체의 Effort Level 잠금 기능이 추가됐다([Gradually.ai](https://www.gradually.ai/en/changelogs/claude-code/)). Sonnet 4.6 모델 선택기 제거는 12월 17일로 5일 앞이다([Anthropic Support](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list)).

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | Voice·커스텀 GPT 퇴역 1일 차, GPT-Live 단독 |
| Claude Code | 99 | — | 엔터프라이즈 콘솔 강화, Sonnet 4.6 D-5 |
| Codex CLI | 99 | — | v0.176.0 승인 기본 활성화 |
| GH Copilot | 99 | — | Fusion GA + 모델 6종 퇴역 D-2 |
| Antigravity | 99 | — | Gemini 4 Neon 안정 |
| Claude AI | 99 | — | Sonnet 4.6 선택기 퇴장 완료 |
| Windsurf | 89 | — | Devin Desktop 안정 운영 |
| Aider | 68 | — | 유지보수 모드, 커뮤니티 포크 cecli 등장 |
| Grok Build | 25 | ↑2 | 리브랜딩 후 12일 연속 상승 |
| Gemini CLI | 1 | — | Antigravity CLI로 대체, CVE-2026-85259 경고 |

Copilot Fusion GA와 Azure Resiliency Agent 도입으로 GitHub의 에이전트 코딩 생태계가 한 단계 올라갔다. 이번 주말 모델 6종 퇴역 → 다음 주 Sonnet 4.6·MAI-Code-1.1-Flash 연쇄 마감으로 이어지는 12월 셋째 주 대전환이 본격 시작된다.
