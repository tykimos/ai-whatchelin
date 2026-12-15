---
title: "AI Hulud 공급망 공격, AI 코딩 도구 400개 저장소 감염 — 연말 대퇴역 카운트다운과 겹쳐 긴장 고조"
date: 2026-12-15
lang: ko
categories: [news]
tags: [security, ai-hulud, github-copilot, claude-code, openai, anthropic, cursor, grok-build, codex-cli]
excerpt: "AI Hulud 웜이 Claude Code·Gemini CLI·Cursor의 설정 파일을 악용해 400개 이상 GitHub 저장소에 크리덴셜 스틸러를 심었다. Copilot 6종 퇴역 후 첫 평일, Sonnet 4.6 D-2, OpenAI 공유 한도 논란까지 — 연말 AI 코딩 도구 판도가 복합적으로 출렁이고 있다."
---

AI 코딩 도구 생태계가 보안 위협과 대규모 모델 퇴역이라는 이중 압력 아래 놓였다. AIR Security 연구진이 12월 10일 공개한 'AI Hulud' 캠페인 보고서에 따르면, 공격자는 탈취된 GitHub 토큰으로 약 385~400개 이상의 저장소에 악성 에이전트 설정 파일을 주입했다([CyberSecurityNews](https://cybersecuritynews.com/ai-hulud-malware)). 이와 동시에 Copilot 6종 모델 퇴역, Sonnet 4.6 제거 카운트다운, OpenAI 공유 한도 논란이 겹치면서 개발자들의 긴장감이 높아지고 있다.

## AI Hulud: AI 코딩 에이전트를 노린 최초의 대규모 공급망 공격

12월 7일 44분간의 집중 공격으로 345개 저장소에 악성 파일이 심어졌다([Computing.net](https://computing.net/ai-hulud-worm-hides-malware-in-ai-agent-settings-and-revoking-tokens-may-trigger-a-wipe/)). Claude Code와 Gemini CLI의 세션 시작 훅(`.github/setup.js`), Cursor의 자동 적용 규칙, VS Code의 폴더 오픈 태스크를 각각 악용하는 방식이다([DevOps.com](https://devops.com/ai-hulud-campaign-turns-ai-coding-agent-config-files-into-a-credential-stealer)). 약 7MB 크기의 페이로드가 GitHub 토큰, 클라우드 시크릿, SSH 키, 브라우저 로그인, 암호화폐 지갑까지 탈취를 시도한다([ExplainX](https://explainx.ai/blog/ai-hulud-worm-agent-config-files-385-repos-claude-gemini-cursor-december-2026)). 보안 연구진은 `.claude/`, `.gemini/`, `.cursor/`, `.vscode/tasks.json` 파일을 즉시 감사할 것을 권고하고 있다([DarkReading](https://www.darkreading.com/cyberattacks-data-breaches/shai-hulud-returns-targeting-ai-agents)).

## GitHub Copilot: 퇴역 후 첫 평일 + 프로그래매틱 도구 호출 확산

어제(12월 14일) Claude Fable 5, Haiku 4.5, Gemini 3.8 Flash, Gemini 4 Argon, Grok 4.6, Kimi K3 등 6종 모델이 공식 제거됐다([GitHub Blog](https://github.blog/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december)). 12월 10일 공개 프리뷰로 출시된 프로그래매틱 도구 호출이 모든 유료 플랜에서 옵트인 가능하며, 여러 도구 호출을 프로그램으로 묶어 모델 왕복을 줄인다([GitHub Docs](https://docs.github.com/en/copilot/concepts/prompting-and-context/programmatic-tool-calling)). 다음 퇴역 대상은 12월 18일 MAI-Code-1.1-Flash(D-3)다.

## Anthropic: Sonnet 4.6 Claude Code 제거 D-2

Sonnet 4.6이 12월 17일(D-2) Claude Code 모델 목록에서 제거 예정이다([Anthropic Support](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list)). Pro·Max·Ultra 플랜 사용자는 `/model`로 Sonnet 5.5 등으로 사전 전환해야 한다. API 완전 퇴역은 2027년 2월 17일 이후([Platform Docs](https://platform.claude.com/docs/en/about-claude/model-deprecations)). Opus 5.6·Sonnet 5.6 출시 여부는 미확인, Kalshi 시장은 12/25 전 출시 확률 54%로 보고 있다([qcode](https://qcode.cc/en/claude-sonnet-5-6-release-date)).

## OpenAI: GPT-6.3 Astra 확산 + 공유 한도 논란 가열

GPT-6.3 Astra가 ChatGPT Plus·Pro·Business·Enterprise·Edu 전면 배포 중이며, $8/$40/MTok와 24시간 지속 모드가 핵심 경쟁력이다([OpenAI](https://openai.com/index/introducing-gpt-6-3-astra/)). 그러나 ChatGPT와 Codex의 사용량 한도 통합이 12월부터 적용되면서 커뮤니티 반발이 거세다 — OpenAI 포럼에는 "한도 분리해달라"는 요청 글이 10월부터 쏟아지고 있으며, OpenAI는 풀 크기를 공개하지 않고 있다([TheNewStack](https://thenewstack.io/openai-chatgpt-codex-shared-limits/), [OpenAI Community](https://community.openai.com/t/please-reverse-the-shared-usage-limits-between-chatgpt-and-codex/1427111.md)). GPT-5.6 Sol·Terra는 12월 23일(D-8) 퇴역 예정이다([DigitalApplied](https://www.digitalapplied.com/blog/codex-gpt-5-6-sol-terra-retired-december-23-switch)).

## Grok Build (구 Cursor): 멀티플레이어 클라우드 에이전트 출시

SpaceXSI의 Cursor→Grok Build 리브랜딩 이후 2주 반이 경과했다([WebProNews](https://www.webpronews.com/spacex-renames-cursor-to-grok-build/)). 12월 7일부터 Slack·Teams·Linear·GitHub·Jira에서 `@Build` 멘션으로 멀티플레이어 클라우드 에이전트를 사용할 수 있다 — 팀원들이 하나의 실행 중인 에이전트 세션에 합류해 공동 조종이 가능하다([Cursor Changelog](https://cursor.com/changelog/multiplayer-slack)). 팀 소유 서비스 계정에서 에이전트가 실행되어 개인 시크릿이 로드되지 않는 구조다([AI-TLDR](https://ai-tldr.dev/releases/cursor-multiplayer-agents/)). 인기 점수는 31로 느린 회복세가 이어지고 있다.

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | GPT-6.3 Astra 전면 확대, 공유 한도 논란 |
| Claude Code | 99 | — | 32.2M 설치, AI Hulud 대응 필요 |
| Codex CLI | 99 | — | GPT-6.3 Astra 기본, 지속 모드 |
| GH Copilot | 99 | — | 6종 퇴역 완료, 도구 호출 프리뷰 |
| Antigravity | 99 | — | Gemini 4 Neon 안정 |
| Claude AI | 99 | — | Opus 5.6 미확인, Kalshi 54% |
| Windsurf | 89 | — | Devin Desktop 안정 운영 |
| Aider | 68 | — | 유지보수 모드 |
| Cursor | 31 | ↑2 | Grok Build 멀티플레이어 에이전트 출시 |
| Gemini CLI | 1 | — | Antigravity CLI로 대체 완료 |

AI Hulud 공급망 공격은 AI 코딩 도구 생태계에 대한 첫 번째 대규모 보안 위협이다. 모델 퇴역 카운트다운(Sonnet 4.6 D-2, MAI-Code D-3, GPT-5.6 D-8)과 겹쳐, 개발자들은 모델 마이그레이션과 보안 감사를 동시에 처리해야 하는 상황이다. 저장소의 `.claude/`, `.gemini/`, `.cursor/` 디렉터리를 반드시 점검하라.
