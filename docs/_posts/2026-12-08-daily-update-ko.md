---
title: "Claude Code v2.1.337 플러그인 혁신, AWS Kiro Crew 등장 — 12월 대청소 본격화"
date: 2026-12-08
lang: ko
categories: [news]
tags: [anthropic, claude, claude-code, chatgpt, github-copilot, grok-build, aws, kiro]
excerpt: "Claude Code v2.1.337이 git 플러그인 설치와 백그라운드 스킬을 도입했고, AWS re:Invent에서 Kiro Crew 멀티에이전트 코딩 워크스페이스가 공개됐다. Sonnet 4.6은 오늘부로 모델 선택기에서 퇴장."
---

Anthropic이 12월 4일 Claude Code v2.1.337을 출시하며 `/plugin install`에서 git 주소(`git@`, `https://`, `owner/repo`)를 직접 지원하기 시작했다([Classmethod](https://dev.classmethod.jp/en/articles/20261205-cc-updates-v2-1-337/)). 플러그인을 설치하면 즉시 사용 가능하고, 스킬이 백그라운드에서 계속 실행되는 기능도 추가됐다([ai-tldr.dev](https://ai-tldr.dev/releases/anthropic-claude-code-2-1-337/)). 120건의 변경사항 중 `claude -p` 종료 코드와 `allowedMcpServers` 관련 2건의 브레이킹 체인지가 포함되어 있어 주의가 필요하다([Classmethod](https://dev.classmethod.jp/articles/20261205-cc-updates-v2-1-337/)).

## Claude Sonnet 4.6: 오늘부로 모델 선택기에서 퇴장

12월 8일, Anthropic이 예고한 대로 Claude Sonnet 4.6이 Free·Pro·Max·Ultra 플랜의 모델 선택기에서 공식 제거됐다([Anthropic 지원](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list)). Sonnet 5.5가 대체 모델로 권고되며, Claude Code에서는 12월 17일까지, API에서는 2027년 2월 17일 이전까지 사용 가능하다([Anthropic 플랫폼](https://platform.claude.com/docs/en/models/sonnet-4-6/overview)). Claude Code의 Sonnet 4.6 세션은 자동 전환되지 않으므로 `/model` 명령으로 Sonnet 5.5로 직접 전환해야 한다([Anthropic 지원](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list)).

## AWS Kiro Crew: 멀티에이전트 코딩 워크스페이스 공개

AWS re:Invent에서 Amazon이 Kiro Crew의 팀 버전을 발표했다([About Amazon](https://www.aboutamazon.com/md/news/aws/kiro-crew-shared-ai-agent-enterprise)). 한 개발자의 수정사항이 팀 전체 에이전트의 스킬로 자동 반영되는 공유형 Crew 구조로, Agent Client Protocol을 통해 에이전트를 조율한다([InfoQ](https://infoq.com/news/2026/08/kiro-crew-coding-agents)). Amazon 내부에서 6개월 만에 39,000명 이상이 채택했으며, 각 Crew는 고유 ID와 추론 예산을 갖는다([TechRepublic](https://techrepublic.com/article/news-aws-shared-kiro-crew)). 다만 현재 독자적 Kiro CLI 위에서만 구동되어, Claude Code나 Codex 같은 외부 에이전트 연동에는 커스텀 커넥터가 필요하다([InfoWorld](https://www.infoworld.com/article/4204961/awss-kiro-crew-aims-to-turn-ai-coding-agents-into-autonomous-engineering-teams.html)).

## ChatGPT: Voice 모드 퇴역 D-3

12월 11일 ChatGPT Voice에서 Advanced·Standard 모드가 공식 퇴역한다([OpenAI Help](https://help.openai.com/articles/20001638)). 이후 GPT-Live가 기본 모드로 전환되며, 대화 기록은 유지된다([Windows Report](https://windowsreport.com/openai-will-retire-chatgpt-advanced-and-standard-voice-in-december-2026/)). 라이브 비디오·화면 공유는 GPT-Live 지원 시까지 Advanced 모드에서 계속 사용 가능하다.

## GitHub Copilot: 모델 대청소 D-6

12월 14일 Copilot 모델 6종 퇴역까지 6일 남았다. Claude Fable 5·Haiku 4.5·Gemini 3.8 Flash·Gemini 4 Argon·Grok 4.6·Kimi K3이 대상이며, MAI-Code-1.1-Flash는 12월 18일 별도 퇴역 예정이다([GitHub Changelog](https://github.blog/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december)).

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | Voice 모드 퇴역 D-3, 소비자 기능 4종 연타 |
| Claude Code | 99 | — | v2.1.337 git 플러그인·백그라운드 스킬 |
| Codex CLI | 99 | — | v0.174.0 `--cloud` 옵션 추가 |
| GH Copilot | 99 | — | 12/14 모델 6종 퇴역 D-6 |
| Antigravity | 99 | — | Gemini 4 Neon 안정 |
| Claude AI | 99 | — | Sonnet 4.6 모델 선택기 퇴장 D-Day |
| Windsurf | 89 | — | Devin Desktop 안정 운영 |
| Aider | 68 | — | 유지보수 모드 |
| Grok Build | 17 | ↑2 | @Build 전환 후 첫 영업일 |
| Gemini CLI | 1 | — | Antigravity CLI로 대체 완료 |

12월 첫째 주가 마무리되면서 대청소 시즌이 본격화하고 있다. Sonnet 4.6 퇴장(오늘), ChatGPT Voice 모드 종료(12/11), Copilot 모델 대청소(12/14)로 이어지는 연쇄 퇴역 속에서, Kiro Crew 같은 멀티에이전트 플랫폼의 등장이 차세대 개발 워크플로우의 방향을 보여주고 있다.
