---
title: "ChatGPT Voice 퇴역 D-2, Copilot 모델 대청소 D-5 — 12월 연쇄 퇴장의 한복판"
date: 2026-12-09
lang: ko
categories: [news]
tags: [chatgpt, claude, github-copilot, codex-cli, claude-code, windsurf]
excerpt: "ChatGPT Voice 모드 퇴역까지 이틀, Copilot 모델 6종 퇴역까지 닷새. Sonnet 4.6은 어제 모델 선택기에서 사라졌고, Claude Code 사용자에게는 12월 17일이라는 두 번째 마감이 기다리고 있다."
---

12월 둘째 주가 시작되면서 AI 코딩 도구 생태계는 역대 가장 바쁜 퇴역 주간에 접어들었다. 이번 주 안에 ChatGPT Voice 모드 2종이 사라지고, Copilot에서 모델 6종이 퇴역하며, Claude Code의 Sonnet 4.6 마감도 일주일 앞으로 다가왔다. 새 기능 출시보다 레거시 정리에 무게가 실린 한 주다.

## ChatGPT: Voice 모드 퇴역 D-2, Composer Predictions 정식 출시

12월 11일 ChatGPT의 Advanced·Standard Voice 모드가 공식 퇴역한다([TechRepublic](https://www.techrepublic.com/article/news-chatgpt-voice-modes-december-11/)). GPT-Live가 기본 모드로 전환되며, 기존 대화 기록은 보존된다([Windows Report](https://windowsreport.com/openai-will-retire-chatgpt-advanced-and-standard-voice-in-december-2026/)). 라이브 비디오·화면 공유는 GPT-Live 지원 시까지 Advanced 모드에서 계속 사용 가능하다([OpenAI Community](https://community.openai.com/t/concern-retirement-of-standard-voice-leaves-users-without-workable-alternatives/1356696)).

한편, 12월 4일 Composer Predictions가 베타를 졸업해 ChatGPT Pro·Business·Enterprise 사용자의 Codex와 ChatGPT Work에서 정식 사용 가능해졌다([ai-tldr.dev](https://ai-tldr.dev/releases/openai-chatgpt-composer-predictions/)). 대화 맥락에 기반해 다음 메시지를 제안하는 기능으로, 크레딧을 소모하지 않는다.

## Claude Sonnet 4.6: D+1, 그리고 Claude Code의 두 번째 마감

어제(12월 8일) Claude Sonnet 4.6이 Free·Pro·Max·Ultra 플랜의 모델 선택기에서 공식 제거됐다([Anthropic 지원](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list)). 그런데 Claude Code 사용자에게는 별도 마감이 있다 — 12월 17일까지 모델 목록에서 Sonnet 4.6이 유지되며, 그 이후 사라진다([Data Studios](https://www.datastudios.org/post/claude-drops-sonnet-4-6-december-8-claude-code-december-17)). `/model` 명령으로 Sonnet 5.5 전환이 권장된다. Team·Enterprise 플랜은 영향 없고, API는 2027년 2월 17일까지 유지된다([Anthropic 플랫폼](https://platform.claude.com/docs/en/models/sonnet-4-6/overview)).

## GitHub Copilot: 모델 대청소 D-5

12월 14일 Copilot에서 Claude Fable 5·Claude Haiku 4.5·Gemini 3.8 Flash·Gemini 4 Argon·Grok 4.6·Kimi K3 등 6개 모델이 퇴역한다([GitHub Changelog](https://github.blog/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december)). Business·Enterprise 관리자의 경우 대체 모델이 자동 전환되지만, 명시적으로 비활성화한 모델은 수동 조치가 필요하다([ecorpit](https://ecorpit.com/github-copilot-december-2026-model-deprecations-admin-fixes/)). MAI-Code-1.1-Flash는 12월 18일 별도 퇴역 예정이다.

## Claude Code v2.1.335–336: 조용한 개선

12월 2일 출시된 v2.1.335는 MCP, 데스크톱, 로그인, 파일 프리뷰 기능을 확장하고 hooks·감사 도구를 강화했다([Releasebot](https://releasebot.io/updates/anthropic/claude-code)). 이튿날 v2.1.336에서는 SSH 미설정 환경에서 `claude plugin update`가 HTTPS로 자동 폴백하는 수정이 포함됐다([Havoptic](https://www.havoptic.com/r/claude-code-2.1.336/index.md)).

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | Voice 퇴역 D-2, Composer Predictions 정식 |
| Claude Code | 99 | — | v2.1.336 안정, Sonnet 4.6 CC 마감 D-8 |
| Codex CLI | 99 | — | v0.174.0 `--cloud` 옵션 안정 운영 |
| GH Copilot | 99 | — | 모델 6종 퇴역 D-5 |
| Antigravity | 99 | — | Gemini 4 Neon 안정 |
| Claude AI | 99 | — | Sonnet 4.6 선택기 퇴장 D+1 |
| Windsurf | 89 | — | Devin Desktop v3.16.11 관리자 브라우저 제한 |
| Aider | 68 | — | 유지보수 모드 |
| Grok Build | 19 | ↑2 | 베타 확산 중, 꾸준한 상승세 |
| Gemini CLI | 1 | — | Antigravity CLI로 대체 완료 |

이번 주는 "빌드"보다 "정리"의 주간이다. 수요일 Voice 퇴역, 일요일 Copilot 모델 대청소, 그리고 다음 주 수요일 Claude Code의 Sonnet 4.6 마감까지 — 레거시 옵션이 빠르게 줄어들면서, 개발자들은 마이그레이션 계획을 서둘러야 한다.
