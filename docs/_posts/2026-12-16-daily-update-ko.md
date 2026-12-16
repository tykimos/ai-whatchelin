---
title: "OpenAI, ChatGPT·Codex 사용량 통합 — Claude Duet 정식 출시, Sonnet 4.6 D-1, 연말 퇴역 러시"
date: 2026-12-16
lang: ko
categories: [news]
tags: [openai, chatgpt, codex-cli, anthropic, claude-code, claude-duet, github-copilot, ai-hulud, decision-models]
excerpt: "OpenAI가 ChatGPT와 Codex의 사용량 한도를 하나로 통합하며 '수퍼앱' 비전을 공식화했다. Claude Duet가 리서치 프리뷰를 졸업해 150개국 유료 사용자에게 개방됐고, Sonnet 4.6은 Claude Code 퇴장까지 하루 남았다. Copilot은 프로그래매틱 도구 호출과 결정 모델을 한 주에 연달아 공개했다."
---

OpenAI가 오늘 ChatGPT와 Codex의 사용량 한도를 하나로 통합하기 시작했다([OpenAI Release Notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)). Plus·Pro·Business 사용자는 이제 대화와 코딩 작업이 동일한 사용량 풀에서 차감된다. 한편 Anthropic의 Claude Duet가 리서치 프리뷰를 졸업해 150개국 이상에서 대기 명단 없이 사용 가능해졌고, Sonnet 4.6은 Claude Code 퇴장까지 하루 남았다.

## OpenAI: ChatGPT + Codex 사용량 통합, 수퍼앱으로의 한 걸음

ChatGPT와 Codex가 하나의 사용량 한도를 공유하기 시작했다([OpenAI Release Notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)). 모바일·웹·데스크톱 전면 롤아웃 중이며, Codex는 데스크톱 앱 내 별도 경험으로 유지된다. 12월 14일에는 Chat과 Work 탭이 통합돼 ChatGPT가 복잡한 작업 시 Instant에서 고성능 추론으로 자동 전환한다([OpenAI Release Notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)). 커뮤니티에서는 코딩 작업이 대화 한도를 잠식한다는 불만이 여전하다([OpenAI Community](https://community.openai.com/t/please-reverse-the-shared-usage-limits-between-chatgpt-and-codex/1427111.md)). Codex CLI v0.178.0도 오늘 출시됐으며, 적격 계정에 GPT-6.3 Astra가 기본 모델로 적용된다([Releasebot](https://releasebot.io/updates/openai/codex)).

## Anthropic: Claude Duet 정식 출시 + Sonnet 4.6 D-1

Claude Duet가 12월 10일 리서치 프리뷰를 졸업했다([Anthropic Changelog](https://claude.com/changelog/claude-duet-out-of-research-preview)). Pro·Max·Ultra·Team 사용자 150개국 이상에서 대기 명단 없이 사용 가능하며, Opus 5.5 기반으로 실행된다([Digital Trends](https://digitaltrends.com/computing/claude-duet-is-out-of-research-preview-and-open-to-anyone-on-a-paid-plan-in-150-countries)). Team 플랜은 12월 17일 기본 활성화 예정이다. 같은 날 Claude Design이 독립 화면에서 메인 채팅 인터페이스로 이동했다([Parikshit Khanna](https://www.parikshitkhanna.com/post/claude-december-2026-duet-design-auto-router)). 한편 오늘이 Claude Code에서 Sonnet 4.6을 선택할 수 있는 마지막 날이다 — 12월 17일부로 모델 목록에서 사라진다([Anthropic Support](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list)). `/model`로 Sonnet 5.5 전환을 권장한다.

## GitHub Copilot: 프로그래매틱 도구 호출 + 결정 모델 연달아 공개

12월 10일 프로그래매틱 도구 호출(Programmatic Tool Calling)이 모든 유료 플랜에 공개 프리뷰로 출시됐다([GitHub Docs](https://docs.github.com/en/copilot/concepts/prompting-and-context/programmatic-tool-calling)). 이틀 뒤 `gpt-6-luna-decisions`와 `microsoft-decision-1-1` 결정 모델이 뒤따랐다([FourWeekMBA](https://fourweekmba.com/ai-github-copilot-adds-decision-models-32-questions-per-call/)). 12월 14일에는 Claude Fable 5, Claude Haiku 4.5 등 6개 모델이 퇴역했다([GitHub Blog](https://github.blog/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december)). MAI-Code-1.1-Flash D-2(12/18), GPT-5.6 Sol·Terra D-7(12/23) 퇴역도 임박했다.

## AI Hulud: 보안 위기 지속

Mandiant가 AI 코딩 어시스턴트 세션을 하이재킹해 내부 저장소 약 100개에 Shai-Hulud 악성코드를 전파한 사례를 보고했다([DarkReading](https://darkreading.com/cyberattacks-data-breaches/shai-hulud-returns-targeting-ai-agents)). `.claude/`, `.gemini/`, `.cursor/`, `.vscode/tasks.json` 점검은 여전히 필수다.

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | Codex 사용량 통합 롤아웃, Chat/Work 탭 통합 |
| Claude Code | 99 | — | Sonnet 4.6 D-1, Duet GA, Design 메인 채팅 통합 |
| Codex CLI | 99 | — | v0.178.0 GPT-6.3 Astra 기본, 플러그인 검색 |
| GH Copilot | 99 | — | 도구 호출 + 결정 모델 프리뷰, 모델 6종 퇴역 |
| Antigravity | 99 | — | Gemini 4 Neon 안정 |
| Claude AI | 99 | — | Duet 졸업, Design 통합, Opus 5.6 미확인 |
| Windsurf | 89 | — | Devin Desktop 안정 운영 |
| Aider | 68 | — | 유지보수 모드 |
| Cursor | 33 | ↑2 | Grok Build 안착 중 |
| Gemini CLI | 1 | — | Antigravity CLI로 대체 완료 |

OpenAI의 사용량 통합은 ChatGPT-Codex '수퍼앱' 비전을 공식화하지만, 한도 공유 논란이 해소되지 않은 채 강행됐다. Claude Duet 정식 출시와 Design 통합은 Anthropic이 코딩을 넘어 프로액티브 AI 에이전트 영역으로 확장하고 있음을 보여준다. 모델 퇴역 러시(Sonnet 4.6 내일, MAI-Code 모레, GPT-5.6 다음 주)와 AI Hulud 보안 위기가 겹치는 연말이 계속되고 있다.
