---
title: "Sonnet 4.6 D-1 카운트다운 — 내일이면 Claude Code에서 사라진다"
date: 2026-12-16
lang: ko
categories: [news]
tags: [anthropic, claude-code, github-copilot, openai, codex-cli, grok-build, mai-code]
excerpt: "Sonnet 4.6이 Claude Code 모델 목록에서 제거되기까지 단 하루 남았다. MAI-Code-1.1-Flash D-2, GPT-5.6 D-7까지 — 연말 대퇴역 카운트다운이 본격화되면서 개발자들의 마이그레이션 긴장감이 최고조에 달하고 있다."
---

Sonnet 4.6이 Claude Code에서 퇴장하기까지 24시간이 채 남지 않았다. 12월 17일부로 Pro·Max·Ultra 플랜 사용자의 모델 목록에서 사라지며, 이미 시작된 세션도 자동 전환되지 않을 수 있다([Anthropic Support](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list)). 이번 주만 세 개 모델이 연달아 퇴역하는 역대급 일정이다.

## Anthropic: Sonnet 4.6 D-1 — 마지막 하루

오늘이 Claude Code에서 Sonnet 4.6을 선택할 수 있는 마지막 날이다. Anthropic은 Sonnet 5.5를 대체 모델로 권장하며, `/model` 명령어로 전환할 수 있다([Anthropic Support](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list)). Team·Enterprise 플랜은 당분간 접근이 유지되고, API 완전 퇴역은 2027년 2월 17일 이후다([Platform Docs](https://platform.claude.com/docs/en/about-claude/model-deprecations)). Opus 5.6·Sonnet 5.6 출시 여부는 여전히 미확인 — Kalshi 시장은 12/25 전 출시 확률을 54%로 보고 있다([qcode](https://qcode.cc/en/claude-sonnet-5-6-release-date)).

## GitHub Copilot: MAI-Code-1.1-Flash D-2 + GPT-6.3 Astra 안착

MAI-Code-1.1-Flash가 12월 18일(D-2) 모든 Copilot 환경에서 퇴역하며, MAI Code 2 Flash가 대체한다([GitHub Blog](https://github.blog/changelog/2026-11-17-upcoming-deprecation-of-mai-code-1-1-flash-in-december)). GPT-6.3 Astra는 12월 11일부터 Copilot 전면 GA 상태로 에이전트 코딩과 장시간 작업에 최적화됐다([Let's Data Science](https://letsdatascience.com/news/github-makes-openais-gpt-63-astra-generally-available-in-cop-842f0dfe)). 프로그래매틱 도구 호출이 모든 유료 플랜에서 옵트인 가능하다([GitHub Docs](https://docs.github.com/en/copilot/concepts/prompting-and-context/programmatic-tool-calling)).

## OpenAI: GPT-5.6 D-7 + 공유 한도 논란 미해결

GPT-5.6 Sol·Terra의 12월 23일(D-7) 퇴역이 일주일 앞으로 다가왔다. Codex는 이미 대부분 사용자의 모델 피커에서 제거했으며, 기존 스레드는 23일까지 유지된다([DigitalApplied](https://www.digitalapplied.com/blog/codex-gpt-5-6-sol-terra-retired-december-23-switch)). ChatGPT와 Codex의 공유 사용량 한도 통합에 대한 커뮤니티 반발은 여전히 해소되지 않고 있다 — OpenAI 포럼에서는 "한도를 분리해달라"는 요청이 계속되고 있다([OpenAI Community](https://community.openai.com/t/please-reverse-the-shared-usage-limits-between-chatgpt-and-codex/1427111.md)). Pro 200 한도는 유지된다고 Tibo Sottiaux가 확인한 바 있다([TheNewStack](https://thenewstack.io/openai-chatgpt-codex-shared-limits/)).

## AI Hulud: 보안 감사 계속 필요

12월 7일 발생한 AI Hulud 공급망 공격의 여파가 지속되고 있다. 400개 이상 저장소가 감염됐으며, Cloud Security Alliance는 AI 코딩 에이전트 설정 파일을 노린 지속성 메커니즘에 대한 경고를 유지하고 있다([CSA](https://labs.cloudsecurityalliance.org/research/csa-research-note-shai-hulud-ai-coding-assistant_20260918-csa-styled/)). `.claude/`, `.gemini/`, `.cursor/`, `.vscode/tasks.json` 디렉터리를 반드시 점검해야 한다([CyberSecurityNews](https://cybersecuritynews.com/ai-hulud-malware)).

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | GPT-6.3 Astra 안정, 공유 한도 미해결 |
| Claude Code | 99 | — | Sonnet 4.6 D-1, 마이그레이션 필수 |
| Codex CLI | 99 | — | GPT-5.6 D-7, GPT-6.3 Astra 운영 중 |
| GH Copilot | 99 | — | MAI-Code D-2, GPT-6.3 Astra GA |
| Antigravity | 99 | — | Gemini 4 Neon 안정 |
| Claude AI | 99 | — | Opus 5.6 미확인, Kalshi 54% |
| Windsurf | 89 | — | Devin Desktop 안정 운영 |
| Aider | 68 | — | 유지보수 모드 |
| Cursor | 33 | ↑2 | Grok Build 멀티플레이어 안착 중 |
| Gemini CLI | 1 | — | Antigravity CLI로 대체 완료 |

이번 주는 연말 모델 퇴역의 본격적인 시작이다. Sonnet 4.6(내일), MAI-Code-1.1-Flash(모레), GPT-5.6(다음 주)까지 — 개발자들은 모델 마이그레이션과 AI Hulud 보안 감사를 동시에 처리해야 하는 고비를 맞고 있다.
