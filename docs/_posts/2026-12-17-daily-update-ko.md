---
title: "Sonnet 4.6, 오늘 Claude Code서 퇴장 — Duet Team 기본 활성화, MAI-Code D-1"
date: 2026-12-17
lang: ko
categories: [news]
tags: [anthropic, claude-code, sonnet-4-6, claude-duet, github-copilot, mai-code, openai, codex-cli, grok-build]
excerpt: "Anthropic이 예고대로 Sonnet 4.6을 Claude Code 모델 목록에서 제거했다. 같은 날 Claude Duet가 Team 플랜에서 기본 활성화되며, GitHub Copilot의 MAI-Code-1.1-Flash 퇴역은 내일이다."
---

Anthropic이 예고대로 오늘 Sonnet 4.6을 Claude Code의 모델 선택기에서 제거했다([Anthropic Support](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list)). Pro·Max·Ultra 사용자가 대상이며, Team·Enterprise 및 API는 영향을 받지 않는다. 동시에 Claude Duet가 Team 플랜에서 기본 활성화됐고, GitHub Copilot의 MAI-Code-1.1-Flash 퇴역이 내일로 다가왔다.

## Anthropic: Sonnet 4.6, Claude Code에서 공식 퇴장

12월 8일 채팅 모델 선택기에서 먼저 사라진 Sonnet 4.6이 오늘 Claude Code에서도 제거됐다([Notebookcheck](https://notebookcheck.net/Claude-drops-Sonnet-4-6-today-What-happens-to-your-chats-and-tasks.1471613.0.html)). 기존 세션은 자동 전환되지 않을 수 있으므로 `/model`로 Sonnet 5.5를 직접 선택해야 한다([Anthropic Support](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list)). Sonnet 4.6은 2026년 하반기 내내 Claude Code의 핵심 모델이었기에, 개발자 커뮤니티에서 마이그레이션 혼란이 예상된다.

## Claude Duet: Team 플랜 기본 활성화

Claude Duet가 오늘부터 Team 플랜에서 기본 활성화된다([FourWeekMBA](https://fourweekmba.com/ai-claude-duet-leaves-preview-after-50-days-at-no-extra-cost/)). 10월 21일 리서치 프리뷰 시작, 12월 10일 정식 출시에 이어 50일 만의 전면 배포다. EEA·영국·스위스는 여전히 제외된다([UC Today](https://uctoday.com/in-brief/anthropic-opens-claude-duet-to-team-plans-in-150-countries)). 프로액티브 에이전트가 이메일·캘린더·연결된 도구를 자동으로 확인해 작업을 수행하므로, Team 관리자는 데이터 접근 범위를 점검할 필요가 있다.

## GitHub Copilot: MAI-Code-1.1-Flash D-1

MAI-Code-1.1-Flash가 내일(12/18) 모든 Copilot 환경에서 퇴역한다([GitHub Blog](https://github.blog/changelog/2026-11-17-upcoming-deprecation-of-mai-code-1-1-flash-in-december)). 후속 모델은 MAI Code 2 Flash이며, Enterprise 관리자는 모델 정책에서 대체 모델을 활성화해야 할 수 있다. GPT-5.6 Sol·Terra 퇴역(12/23)도 일주일 앞으로 다가왔다.

## OpenAI: ChatGPT+Codex 통합 사용량 풀 계속 확산

ChatGPT와 Codex의 통합 사용량 풀이 모바일·웹·데스크톱 전면 롤아웃을 이어가고 있다([OpenAI Release Notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)). 커뮤니티에서는 코딩 작업이 대화 한도를 잠식한다는 불만이 여전하다. Codex CLI 최신 릴리스(rust-v0.174.0)에서는 `codex --cloud`로 터미널에서 클라우드 채팅을 시작하고 `codex resume --cloud`로 이어갈 수 있다([Havoptic](https://www.havoptic.com/r/openai-codex-rust-v0.174.0)).

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | 통합 사용량 풀 전면 롤아웃 중 |
| Claude Code | 99 | — | Sonnet 4.6 오늘 퇴장, Sonnet 5.5 전환 필수 |
| Codex CLI | 99 | — | rust-v0.174.0 클라우드 채팅, GPT-6.3 Astra 기본 |
| GH Copilot | 99 | — | MAI-Code D-1, GPT-5.6 D-6 |
| Antigravity | 99 | — | Gemini 4 Neon 안정 |
| Claude AI | 99 | — | Duet Team 기본 활성화 |
| Windsurf | 89 | — | Devin Desktop 안정 운영 |
| Aider | 68 | — | 유지보수 모드 |
| Cursor | 35 | ↑2 | Grok Build 안착 중 |
| Gemini CLI | 1 | — | Antigravity CLI로 대체 완료 |

Sonnet 4.6 퇴장과 Duet Team 기본 활성화가 같은 날 겹치면서, Anthropic 사용자들은 모델 마이그레이션과 프로액티브 에이전트 설정을 동시에 처리해야 하는 연말이 됐다. 내일 MAI-Code 퇴역까지 더해지면 GitHub Copilot 쪽도 바빠진다.
