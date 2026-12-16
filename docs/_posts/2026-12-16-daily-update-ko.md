---
title: "Copilot, 한 주에 프로그래매틱 도구 호출·결정 모델 연달아 공개 — Sonnet 4.6 D-1, 연말 퇴역 러시"
date: 2026-12-16
lang: ko
categories: [news]
tags: [github-copilot, anthropic, claude-code, openai, codex-cli, ai-hulud, decision-models, programmatic-tool-calling]
excerpt: "GitHub Copilot이 결정 모델과 프로그래매틱 도구 호출을 연달아 공개 프리뷰로 출시하며 AI 코딩 도구의 패러다임을 넓히고 있다. Sonnet 4.6은 Claude Code 퇴장까지 하루, Codex CLI는 GPT-6.3 Astra를 기본 모델로 전환했고, AI Hulud은 Mandiant 보고서에서 내부 저장소 100개 감염 사례까지 확인됐다."
---

GitHub Copilot이 12월 한 주 사이에 두 가지 대형 프리뷰를 연달아 공개했다. 12월 10일 프로그래매틱 도구 호출(Programmatic Tool Calling)이 모든 유료 플랜에 공개 프리뷰로 출시됐고([GitHub Docs](https://docs.github.com/en/copilot/concepts/prompting-and-context/programmatic-tool-calling)), 12월 12일에는 결정 모델(Decision Models)이 뒤따랐다([Let's Data Science](https://letsdatascience.com/news/github-copilot-adds-decision-models-in-public-preview-0ecde84f)). AI 코딩 도구가 단순 코드 생성을 넘어 도구 호출 체이닝과 프로그래매틱 판단 영역까지 한꺼번에 확장되고 있다. 한편 Sonnet 4.6 퇴장까지 하루, Codex CLI는 GPT-6.3 Astra 기본 전환을 완료했다.

## GitHub Copilot: 프로그래매틱 도구 호출 + 결정 모델 — 한 주에 두 번의 패러다임 확장

12월 10일 출시된 프로그래매틱 도구 호출은 Copilot이 짧은 JavaScript 프로그램을 작성해 여러 도구 호출을 체이닝·루프·필터링하는 기능이다([GitHub Docs](https://docs.github.com/en/copilot/concepts/prompting-and-context/programmatic-tool-calling)). Copilot 앱, CLI, VS Code, SDK 기반 앱에서 사용 가능하며, 기본 비활성 상태로 모든 유료 플랜에 적용된다([GCN](https://gcn.com/github-copilot-lets-write-code-instead/23930/)). 이틀 뒤 12월 12일에는 `gpt-6-luna-decisions`와 `microsoft-decision-1-1` 결정 모델이 공개됐다([FourWeekMBA](https://fourweekmba.com/ai-github-copilot-adds-decision-models-32-questions-per-call/)). SDK 경로는 요청당 최대 32개 질문, CLI 경로에는 제한이 없다([Neoteo](https://neoteo.com/en/github-announces-copilot-decision-models-in-public-preview)). 두 기능 모두 대화형 모델 피커에는 나타나지 않는 프로그래매틱 전용이다. MAI-Code-1.1-Flash D-2(12/18) 퇴역도 이틀 앞으로 다가왔다([GitHub Blog](https://github.blog/changelog/2026-11-17-upcoming-deprecation-of-mai-code-1-1-flash-in-december)).

## Anthropic: Sonnet 4.6 D-1 — Claude Code에서 마지막 하루

오늘이 Claude Code에서 Sonnet 4.6을 선택할 수 있는 마지막 날이다. 12월 17일부로 Pro·Max·Ultra 플랜 모델 목록에서 사라지며, 진행 중 세션도 자동 전환되지 않을 수 있다([Anthropic Support](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list)). `/model` 명령어로 Sonnet 5.5 전환을 권장한다. API 완전 퇴역은 2027년 2월 17일 이후이며, Team·Enterprise 플랜은 당분간 접근이 유지된다([Platform Docs](https://platform.claude.com/docs/en/about-claude/model-deprecations)). Claude Code v2.1.341(12/9)에서는 샌드박스가 저장된 SSH·클라우드 로그인을 기본 차단하고, 90건의 변경과 56건의 버그 수정이 포함됐다([Claudekit](https://claudekit.io/en/updates/claude-code-2-1-341/)). Opus 5.6·Sonnet 5.6 출시 여부는 미확인 — Kalshi 54%([qcode](https://qcode.cc/en/claude-sonnet-5-6-release-date)).

## OpenAI: Codex CLI, GPT-6.3 Astra 기본 모델로 전환 완료

Codex CLI v0.177.3에서 GPT-6.3 Astra가 기본 모델이 됐으며, Amazon Bedrock과 Google Vertex AI에서도 사용 가능하다([Havoptic](https://www.havoptic.com/r/openai-codex-rust-v0.177.3)). ChatGPT 로그인 사용자는 CLI 버전 0.177.1 이상이 필요하다([OpenAI Docs](https://learn.chatgpt.com/docs/whats-new/gpt-63-astra)). GPT-5.6 Sol·Terra의 12월 23일(D-7) 퇴역이 일주일 앞이며, ChatGPT와 Codex의 공유 한도 논란은 여전히 미해결 상태다([OpenAI Community](https://community.openai.com/t/please-reverse-the-shared-usage-limits-between-chatgpt-and-codex/1427111.md)).

## AI Hulud: Mandiant, 내부 저장소 100개 감염 사례 확인

AI Hulud 공급망 공격의 피해 규모가 확대되고 있다. Mandiant는 공격자가 AI 코딩 어시스턴트 세션을 하이재킹해 내부 저장소 약 100개에 Shai-Hulud 악성코드를 전파한 사례를 보고했다([DarkReading](https://darkreading.com/cyberattacks-data-breaches/shai-hulud-returns-targeting-ai-agents)). CrowdStrike도 19개 악성 npm 패키지를 통한 관련 캠페인 'Sandworm_Mode'를 확인했다. 에이전트 활동이 정상 개발 작업과 구분이 어려워 기존 모니터링 체계로는 탐지가 힘들다는 점이 지적됐다. `.claude/`, `.gemini/`, `.cursor/`, `.vscode/tasks.json` 점검은 계속 필수다.

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | GPT-6.3 Astra 안정, 공유 한도 미해결 |
| Claude Code | 99 | — | Sonnet 4.6 D-1, v2.1.341 샌드박스 강화 |
| Codex CLI | 99 | — | GPT-6.3 Astra 기본 전환 완료, Bedrock/Vertex |
| GH Copilot | 99 | — | 도구 호출 + 결정 모델 프리뷰, MAI-Code D-2 |
| Antigravity | 99 | — | Gemini 4 Neon 안정 |
| Claude AI | 99 | — | Opus 5.6 미확인, Kalshi 54% |
| Windsurf | 89 | — | Devin Desktop 안정 운영 |
| Aider | 68 | — | 유지보수 모드 |
| Cursor | 33 | ↑2 | Grok Build 멀티플레이어 안착 중 |
| Gemini CLI | 1 | — | Antigravity CLI로 대체 완료 |

Copilot이 한 주 사이에 프로그래매틱 도구 호출과 결정 모델을 연달아 공개하며 AI 코딩 도구가 단순 코드 생성을 넘어 도구 체이닝과 프로그래매틱 판단 영역으로 동시에 확장되고 있다. 모델 퇴역 러시(Sonnet 4.6 내일, MAI-Code 모레, GPT-5.6 다음 주)와 AI Hulud 보안 위기가 겹치며, 개발자들은 마이그레이션·보안 감사·새 기능 적응을 동시에 처리해야 하는 연말을 보내고 있다.
