---
title: "Sonnet 4.6 퇴장, Copilot Xcode 정식 착륙, Codex에 GPT-6.3 Astra 기본 탑재"
date: 2026-12-17
lang: ko
categories: [news]
tags: [anthropic, claude-code, sonnet-4-6, claude-duet, github-copilot, xcode, openai, codex-cli, gpt-6-3-astra, grok-build, eval-builder]
excerpt: "Anthropic이 Sonnet 4.6을 Claude Code에서 제거하고 Duet를 Team 기본으로 켜는 한편, 사흘 연속 세 차례 Claude Code를 릴리스했다. GitHub Copilot은 Xcode 27.3에 탑재, OpenAI Codex는 GPT-6.3 Astra 기본 전환."
---

Anthropic이 오늘 Sonnet 4.6을 Claude Code 모델 선택기에서 제거했다([Anthropic Support](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list)). 같은 날 Claude Duet가 Team 플랜에서 기본 활성화됐고, GitHub에서는 Copilot이 Xcode 27.3 정식 릴리스에 착륙했으며, OpenAI는 Codex에서 GPT-6.3 Astra를 기본 모델로 전환했다. 연말 모델 퇴역 러시가 본격화되는 가운데, 주요 도구들이 동시다발적으로 큰 변화를 겪고 있다.

## Anthropic: Sonnet 4.6, Claude Code에서 공식 퇴장

12월 8일 채팅 모델 선택기에서 먼저 사라진 Sonnet 4.6이 오늘 Claude Code에서도 완전히 제거됐다([Notebookcheck](https://notebookcheck.net/Claude-drops-Sonnet-4-6-today-What-happens-to-your-chats-and-tasks.1471613.0.html)). Pro·Max·Ultra 사용자가 대상이며, Team·Enterprise·API는 영향을 받지 않는다. 기존 세션이 자동 전환되지 않을 수 있으므로 `/model`로 Sonnet 5.5를 직접 선택해야 한다([Anthropic Support](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list)). 2026년 하반기 내내 Claude Code의 주력 모델이었기에 개발자 커뮤니티 전반에 마이그레이션 혼란이 예상된다.

## Claude Duet: Team 플랜 기본 활성화

Claude Duet가 오늘부터 Team 플랜에서 기본 활성화됐다([FourWeekMBA](https://fourweekmba.com/ai-claude-duet-leaves-preview-after-50-days-at-no-extra-cost/)). 10월 21일 리서치 프리뷰 시작, 12월 10일 정식 출시에 이어 50일 만의 전면 배포다. 단, EEA·영국·스위스는 여전히 제외된다([UC Today](https://uctoday.com/in-brief/anthropic-opens-claude-duet-to-team-plans-in-150-countries)). 이 프로액티브 에이전트가 이메일·캘린더·연결된 도구를 자동으로 확인하므로, Team 관리자는 데이터 접근 범위를 반드시 점검해야 한다.

## GitHub Copilot: Xcode 27.3 정식에 탑재, Fusion 비용 연구 공개

12월 14일 출시된 Xcode 27.3 정식 버전에 GitHub Copilot이 내장 코딩 어시스턴트로 포함됐다([9to5Mac](https://9to5mac.com/2026/11/03/xcode-27-3-adds-github-copilot-to-its-built-in-coding-assistant/), [GitHub Blog](https://github.blog/changelog/2026-11-04-github-copilot-is-now-available-in-xcodes-coding-assistant/)). macOS Tahoe 26.6 이상에서 Xcode > Settings > Intelligence를 통해 모든 Copilot 플랜에서 설정할 수 있다. 한편 GitHub는 Copilot Fusion 에이전트가 Claude Code(Opus 5.5 기준) 대비 비용 58% 절감, 에너지 41% 절감을 달성했다는 Microsoft AI for Good Lab 공동 연구 결과를 발표했다([BigGo Finance](https://finance.biggo.com/news/d20df98c-7d5a-4c75-af78-3d98bad2cffc)). MAI-Code-1.1-Flash는 내일(12/18) 모든 Copilot 환경에서 퇴역한다([GitHub Blog](https://github.blog/changelog/2026-11-17-upcoming-deprecation-of-mai-code-1-1-flash-in-december)).

## OpenAI: Codex에 GPT-6.3 Astra 기본 탑재

Codex 0.178.0(12월 16일)에서 GPT-6.3 Astra가 자격이 있는 계정의 기본 모델로 전환됐다([Releasebot](https://releasebot.io/updates/openai/codex)). 같은 릴리스에서 Goal 모드와 Persistent 모드, 사용량 알림 기능도 추가됐다. ChatGPT+Codex 통합 사용량 풀은 모바일·웹·데스크톱 전면 롤아웃을 이어가고 있으며([OpenAI Release Notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)), 커뮤니티에서는 코딩 작업이 대화 한도를 잠식한다는 불만이 여전하다. GPT-5.6 Sol·Terra는 12월 23일 퇴역 예정이다.

## Claude Code: 사흘 연속 세 차례 릴리스

Anthropic이 12월 14~16일 사이에 Claude Code v2.1.346부터 v2.1.348까지 세 버전을 연달아 출시했다([ai-tldr.dev](https://ai-tldr.dev/releases/anthropic-claude-code-2-1-347/), [ai-tldr.dev](https://ai-tldr.dev/releases/anthropic-claude-code-2-1-348/)). 주요 추가 기능은 과거 PR을 기반으로 코드 리뷰를 테스트하는 베타 `/eval-builder` 명령(v2.1.347), 파괴적 `rm` 명령을 실행 전에 차단하는 가드(v2.1.347), 프롬프트 훅에서 첨부 파일을 지원하는 기능(v2.1.348)이다([techbytes.app](https://techbytes.app/posts/claude-code-v21347-adds-eval-builder-and-blocks-destructive-rm/)). v2.1.348에서는 자동 모드의 안전성도 강화됐다. 양쪽 릴리스 모두 TLS 인증서 검사·셀프 호스티드 러너·Agent SDK 앱과 GitHub Actions의 Bash 권한 규칙에 관한 브레이킹 체인지가 포함돼 있다([labmemo.com](https://labmemo.com/claude-code-v2-1-347-breaking-changes-eval-builder-2026-12/), [labmemo.com](https://labmemo.com/claude-code-v2-1-348-breaking-changes-console-api-fork-2026-12/)). CI 파이프라인을 운영하는 팀은 버전 업그레이드 전 릴리스 노트를 반드시 확인해야 한다.

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | 통합 사용량 풀 전면 롤아웃 중 |
| Claude Code | 99 | — | Sonnet 4.6 오늘 퇴장, Sonnet 5.5 전환 필수 |
| Codex CLI | 99 | — | 0.178.0 GPT-6.3 Astra 기본, Goal·Persistent 모드 |
| GH Copilot | 99 | — | Xcode 27.3 정식 탑재, MAI-Code D-1 |
| Antigravity | 99 | — | Gemini 4 Neon 안정 |
| Claude AI | 99 | — | Duet Team 기본 활성화 |
| Windsurf | 89 | — | Devin Desktop 안정 운영 |
| Aider | 68 | — | 유지보수 모드 |
| Cursor | 35 | ↑2 | Grok Build 안착 중, 라이브 앱 호스팅 출시 |
| Gemini CLI | 1 | — | Antigravity CLI로 대체 완료 |

Sonnet 4.6 퇴장·Duet Team 기본 활성화·Copilot Xcode 착륙·Codex Astra 기본 전환이 48시간 안에 몰린 연말이다. 내일 MAI-Code 퇴역, 다음 주 GPT-5.6 퇴역까지 더해지면 올해 가장 바쁜 주가 될 것이다.
