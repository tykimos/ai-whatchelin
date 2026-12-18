---
title: "MAI-Code-1.1-Flash 오늘 퇴역, Copilot에 MAI Code 2 Flash 투입 — Claude Code는 음성 대화 베타 개시"
date: 2026-12-18
lang: ko
categories: [news]
tags: [github-copilot, mai-code, claude-code, voice-beta, openai, gpt-5-6, google-jules, grok-build]
excerpt: "GitHub Copilot이 MAI-Code-1.1-Flash를 오늘 퇴역시키고 MAI Code 2 Flash로 교체한다. Claude Code는 웹·데스크톱에서 음성 대화 베타를 시작했고, 연말 모델 퇴역 카운트다운이 계속된다."
---

GitHub가 오늘 MAI-Code-1.1-Flash를 모든 Copilot 환경에서 퇴역시켰다([GitHub Blog](https://github.blog/changelog/2026-11-17-upcoming-deprecation-of-mai-code-1-1-flash-in-december)). MAI Code 2 Flash 출시에 맞춘 교체로, 코드 완성·채팅·인라인 편집·에이전트 모드 전반에서 모델이 바뀐다. 한편 Claude Code는 음성 대화 베타를 개시했고, 연말 모델 퇴역 러시는 여전히 진행 중이다.

## GitHub Copilot: MAI-Code-1.1-Flash 퇴역, MAI Code 2 Flash 투입

MAI-Code-1.1-Flash가 오늘(12/18) 모든 GitHub Copilot 경험에서 공식 퇴역했다([GitHub Blog](https://github.blog/changelog/2026-11-17-upcoming-deprecation-of-mai-code-1-1-flash-in-december)). 11월 17일 사전 공지에서 예고한 대로 MAI Code 2 Flash가 후속 모델로 투입된다. 이전 버전인 MAI-Code-1-Flash는 9월 10일에 이미 퇴역했으므로([GitHub Blog](https://github.blog/changelog/2026-09-10-mai-code-1-flash-deprecated)), Microsoft의 자체 코딩 모델 라인업이 약 3개월 주기로 세대 교체를 밟고 있는 셈이다. Copilot Business·Enterprise 사용자는 모델 선택기에서 변경을 확인해야 한다.

## Claude Code: 음성 대화 베타, 웹·데스크톱에서 롤아웃

Anthropic이 12월 15일 Claude Code에 음성 대화 기능을 베타로 추가했다([claude.com 체인지로그](https://claude.com/changelog/voice-conversations-in-claude-code)). Pro·Max·Ultra·Team 플랜 사용자가 대상이며, 세션 내 "Talk to Claude" 버튼을 통해 실시간 음성 대화를 시작할 수 있다([CryptoBriefing](https://cryptobriefing.com/anthropic-claude-code-beta-voice-conversations/)). 로컬·클라우드 세션 모두에서 작동하지만, 터미널·VS Code 확장·모바일 앱에서는 아직 지원되지 않는다. 3월에 출시된 터미널 `/voice` 모드(스페이스바 푸시투톡)와는 별개의 기능이다.

## 연말 퇴역 카운트다운

모델 퇴역이 연이어 진행되고 있다. GPT-5.6 Sol·Terra는 12월 23일 퇴역 예정이며([OpenAI Release Notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)), 기존 스레드는 GPT-6.2 Sol 또는 GPT-6.1 Terra로 자동 전환된다. Google Jules는 12월 31일 완전 종료를 앞두고 있으며([TechRadar](https://techradar.com/pro/google-kills-off-jules-its-ai-coding-agent-which-promised-to-do-all-the-jobs-you-didnt-want-to)), 11월 11일부터 이미 읽기 전용 상태다. Jules API나 `jules` 명령을 CI에서 호출하는 팀은 연말 전에 마이그레이션을 완료해야 한다.

## Grok Build: 느린 회복세 지속

Grok Build(구 Cursor)가 37로 소폭 상승하며 느린 회복세를 이어가고 있다([TestingCatalog](https://testingcatalog.com/cursor-becomes-grok-build-with-a-rewritten-agents-window)). 11월 30일 리브랜딩 이후 에이전트 창 개선과 라이브 앱 호스팅 기능을 출시했지만, 브랜드 전환에 따른 개발자 이탈이 아직 완전히 회복되지 않은 모양새다.

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | GPT-5.6 퇴역 D-5 |
| Claude Code | 99 | — | 음성 대화 베타 롤아웃 중 |
| Codex CLI | 99 | — | GPT-6.3 Astra 기본 안정 |
| GH Copilot | 99 | — | MAI-Code-1.1-Flash 오늘 퇴역, MAI Code 2 Flash 투입 |
| Antigravity | 99 | — | Jules 흡수 D-13 |
| Claude AI | 99 | — | Duet Team 기본 운영 중 |
| Windsurf | 89 | — | 안정 운영 |
| Aider | 68 | — | 유지보수 모드 |
| Cursor | 37 | ↑2 | Grok Build 느린 회복세 |
| Gemini CLI | 1 | — | Antigravity CLI로 대체 완료 |

MAI-Code 세대 교체와 Claude Code 음성 베타가 오늘의 핵심이다. 다음 주 GPT-5.6 퇴역, 월말 Jules 종료까지 연말 대청소가 계속된다.
