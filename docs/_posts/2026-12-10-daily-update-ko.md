---
title: "ChatGPT Voice 퇴역 D-1, Codex CLI 클라우드 스크립팅 시대 개막"
date: 2026-12-10
lang: ko
categories: [news]
tags: [chatgpt, codex-cli, github-copilot, claude-code, grok-build]
excerpt: "내일 ChatGPT Voice 모드 2종이 사라진다. Codex CLI는 v0.175.0으로 스크립트에서 클라우드 작업을 실행하는 시대를 열었고, Copilot 코드 리뷰는 의존성 취약점 스캔까지 품었다."
---

12월 퇴역 행렬의 한복판에서, 새 기능도 빠르게 쌓이고 있다. 내일이면 ChatGPT의 오래된 Voice 모드가 역사 속으로 사라지고, Codex CLI는 터미널에서 클라우드 작업을 스크립트로 돌리는 새 패러다임을 제시했다. Copilot은 코드 리뷰에 보안 스캔을 얹으며 플랫폼 확장에 속도를 내고 있다.

## ChatGPT: Voice 모드 퇴역 D-1

내일(12월 11일) ChatGPT의 Advanced·Standard Voice 모드가 공식 퇴역한다([OpenAI Help Center](https://help.openai.com/articles/20001638)). GPT-Live가 기본 모드로 자동 전환되며, 기존 대화 기록은 보존된다([TechRepublic](https://www.techrepublic.com/article/news-chatgpt-voice-modes-december-11/)). OpenAI에 따르면 Voice 사용자의 거의 전부가 이미 GPT-Live를 쓰고 있어 실질적 영향은 제한적이지만, 라이브 비디오·화면 공유 기능은 GPT-Live 지원 시까지 Advanced 모드에서만 유지된다([OpenAI Community](https://community.openai.com/t/concern-retirement-of-standard-voice-leaves-users-without-workable-alternatives/1356696)). 커스텀 GPT도 같은 날 별도 퇴역 절차를 밟는다.

## Codex CLI v0.175.0: `codex exec --cloud`로 스크립트 클라우드 실행

12월 9일 출시된 Codex CLI v0.175.0의 핵심은 `codex exec --cloud`다([Releasebot](https://releasebot.io/updates/openai/codex)). 스크립트에서 Cloud 작업을 시작하고, 기존 Cloud 스레드를 재개하며, 결과를 JSON으로 스트리밍할 수 있다. 지난주 v0.174.0이 `codex --cloud`로 터미널에서 클라우드 채팅을 여는 길을 텄다면, 이번 릴리스는 CI/CD 파이프라인과 자동화 스크립트에서 Cloud 작업을 프로그래매틱하게 활용하는 단계로 진입한 것이다([BigHatGroup](https://www.bighatgroup.com/blog/codex-weekly-2026-12-07/)).

## GitHub Copilot: 코드 리뷰에 보안 스캔 추가, MCP 커넥터 17종 확대

Copilot 코드 리뷰가 12월 3일부터 의존성 취약점·라이선스 준수 스캔을 퍼블릭 프리뷰로 제공하기 시작했다([Help Net Security](https://helpnetsecurity.com/2026/12/03/github-pull-request-security-checks)). PR이 패키지를 추가·업데이트할 때 GitHub Advisory Database를 조회해 위험 패키지를 플래그한다. 12월 9일에는 심각도 필터도 추가됐다([GitHub Changelog](https://github.blog/changelog/label/copilot/)). 같은 주에 Azure DevOps·Trello·Cypress 등 17개 서비스를 연결하는 GitHub 인증 MCP 서버가 퍼블릭 프리뷰로 공개됐다([GitHub Changelog](https://blog.github.com/changelog/2026-12-03-connect-azure-devops-trello-cypress-and-more-to-copilot/)). 한편 Copilot CLI 1.0.122는 allow-all 모드에 대한 샌드박스 의무 적용과 MCP 도구 가용성 개선을 적용했다([Releasebot](https://releasebot.io/updates/github)). 모델 6종 퇴역까지는 D-4(12월 14일).

## Claude Code: Sonnet 4.6 마감 D-7

Claude Code 사용자의 Sonnet 4.6 마감이 12월 17일로 일주일 앞으로 다가왔다. 모델 목록에서 사라지기 전에 `/model` 명령으로 Sonnet 5.5 전환이 권장된다([Anthropic Support](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list)). v2.1.337은 git 주소 붙여넣기로 플러그인을 설치하는 기능과 백그라운드 스킬 실행을 도입했다([Havoptic](https://www.havoptic.com/r/claude-code-2.1.337)).

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | Voice 퇴역 D-1, GPT-Live 전환 임박 |
| Claude Code | 99 | — | v2.1.337 안정, Sonnet 4.6 CC 마감 D-7 |
| Codex CLI | 99 | — | v0.175.0 `exec --cloud` 스크립트 실행 |
| GH Copilot | 99 | — | 코드 리뷰 보안 스캔, 모델 6종 퇴역 D-4 |
| Antigravity | 99 | — | Gemini 4 Neon 안정 |
| Claude AI | 99 | — | Sonnet 4.6 선택기 퇴장 D+2 |
| Windsurf | 89 | — | Devin Desktop 안정 운영 |
| Aider | 68 | — | 유지보수 모드 |
| Grok Build | 21 | ↑2 | 리브랜딩 후 꾸준한 상승, @Build 전환 완료 |
| Gemini CLI | 1 | — | Antigravity CLI로 대체 완료 |

퇴역과 신기능이 동시에 몰리는 12월 둘째 주. 내일 Voice 퇴역, 일요일 Copilot 모델 대청소, 다음 주 수요일 Claude Code Sonnet 4.6 마감 — 한편으로 Codex CLI의 클라우드 스크립팅과 Copilot의 보안 스캔 확장은 도구들이 "에이전트 플랫폼"으로 진화하고 있음을 보여준다.
