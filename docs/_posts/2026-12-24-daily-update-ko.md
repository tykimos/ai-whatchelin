---
title: "Claude 무료 리셋 오늘 자정 만료 — 연말 체크리스트 최종 점검"
date: 2026-12-24
lang: ko
categories: [news]
tags: [anthropic, claude, holiday-boost, openai, gpt-5-6, github-copilot, jules, year-end, codex-cli, replit, cline, copilot-tool-calling, decision-models]
excerpt: "Anthropic의 Claude 무료 한도 리셋이 오늘 밤 만료된다. GPT-5.6 퇴장 첫날, 연말 과금·종료 데드라인이 1주 앞으로 다가왔다."
---

크리스마스 이브이지만 AI 코딩 도구 세계에서는 쉴 틈이 없다. Anthropic의 무료 한도 리셋 마감이 바로 오늘이고, GPT-5.6 Sol 퇴장 직후의 먼지가 채 가시지 않은 가운데 연말 데드라인이 줄줄이 대기 중이다.

## Claude: 무료 리셋 오늘 자정(PT) 만료

Anthropic이 홀리데이 프로모션의 일환으로 제공한 일회성 무료 한도 리셋의 사용 기한이 오늘 12월 24일 오후 11시 59분(태평양 시간)에 종료된다([ai-tldr.dev](https://ai-tldr.dev/releases/anthropic-claude-holiday-2026-usage-promotion/)). 아직 사용하지 않은 Pro·Max·Ultra·Team 구독자는 Settings > Usage에서 "Reset for free" 버튼을 눌러야 한다([fourweekmba](https://fourweekmba.com/ai-claude-2x-usage-january-3-free-limit-reset-december-24/)). 별도의 2x 사용량 부스트(사용량이 절반만 차감되는 방식)는 1월 3일까지 유지되므로 리셋과 헷갈리지 말 것([smartscope.blog](https://smartscope.blog/en/blog/claude-2x-usage-limit-ends-january-3-2027-2026/)). 12월 21일 10:00 AM(PT) 이전에 가입한 계정만 대상이며, HIPAA 적용 조직은 제외된다([itechify](https://itechify.com/2026/12/22/claude-usage-reset-december-24/)).

## OpenAI: GPT-5.6 Sol 퇴장 D+1

어제(12/23) 예정대로 GPT-5.6 Sol과 Terra가 ChatGPT Chat·Work·Codex에서 제거됐다([OpenAI Community](https://community.openai.com/t/deprecation-notice-upcoming-model-shutdowns-in-2026/1379553)). GPT-6.2 Sol이 채팅 기본 모델이 됐으며, 출시 167일 만에 사라진 GPT-5.6에 대한 커뮤니티 반발이 계속되고 있다([OpenAI Community](https://community.openai.com/t/last-time-it-was-gpt-4o-this-time-it-s-gpt-5-6-next-time-it-could-be-the-model-you-use/1422912)). 한 가지 예외로 Daybreak Blue를 통해서는 여전히 접근 가능하며, UAE 추론 거주지를 가진 워크스페이스는 Terra 접근이 유지된다([orbilontech](https://orbilontech.com/gpt-5-6-retirement-what-to-test/)).

## 연말 데드라인 최종 카운트다운

| 데드라인 | D-Day | 대응 |
|---|---|---|
| Claude 무료 리셋 만료 | **오늘** (12/24, 11:59 PM PT) | Settings > Usage에서 리셋 사용 |
| Copilot 코드 리뷰 과금 변경 | D-6 (12/30) | 조직 Copilot > Policies에서 "Member" 선택([GitHub Blog](https://github.blog/changelog/2026-11-25-copilot-code-review-billing-will-default-to-the-organization)) |
| Jules 완전 종료 | D-7 (12/31) | 세션·설정 내보내기 완료 확인([magica.com](https://magica.com/news/google-jules-coding-agent-shutdown-december-2026)) |
| Copilot Fusion 할인 종료 | D-7 (12/31) | 할인 적용 작업 마무리 |
| Claude 2x 부스트 종료 | D-10 (1/3) | 부스트 기간 활용 |

관리자들은 연휴 전에 이 체크리스트를 반드시 점검하자. 특히 Copilot 코드 리뷰 과금 기본값이 "조직 부담"으로 바뀌는 12/30 변경은 예상치 못한 비용 증가로 이어질 수 있다([startdebugging.net](https://startdebugging.net/2026/11/copilot-code-review-billing-defaults-to-the-organization-on-december-30/)).

## Codex CLI: v0.180.0 추론 노력 제어 추가

Codex CLI가 어제(12/23) v0.180.0을 배포해 `codex exec`과 `codex review`에 `--effort` 플래그를 도입했다 — 개발자가 빠른 점검부터 심층 분석까지 추론 수준을 조절할 수 있다([releasebot.io](https://releasebot.io/updates/openai/codex)). 서비스 티어 선택, 승인 리뷰어 제어, 웹 검색 토글, 메모리 읽기 설정도 함께 추가됐다. 12/17에 출시된 v0.179.0의 TUI 사이드바 컨트롤과 Vim 스타일 트랜스크립트 내비게이션에 이은 연속 업데이트다.

## GitHub Copilot: 프로그래밍 도구 호출 & 의사결정 모델 프리뷰

12월 초 Copilot에 두 가지 주목할 기능이 퍼블릭 프리뷰로 추가됐다. 프로그래밍 방식 도구 호출(Programmatic Tool Calling)이 12/10 출시돼, Copilot이 여러 도구 호출을 프로그램으로 조합해 멀티스텝 작업의 AI 왕복을 줄일 수 있게 됐다([GCN](https://gcn.com/github-copilot-lets-write-code-instead/23930/)). 모든 Copilot 플랜에서 사용 가능하지만 기본값은 꺼짐이다. 이어서 12/12에는 의사결정 모델(Decision Models)이 등장했다 — `gpt-6-luna-decisions`와 `microsoft-decision-1-1`을 통해 예/아니오·다중 선택·점수 질문에 확률 기반 응답을 반환한다([letsdatascience](https://letsdatascience.com/news/github-copilot-adds-decision-models-in-public-preview-0ecde84f)). 대화형 선택기가 아닌 코드와 파이프라인용으로 설계됐다.

## Replit, Cline을 ~$110M에 인수

12월 16일 발표된 Replit의 Cline 인수가 오픈소스 코딩 에이전트 커뮤니티에 계속 파장을 일으키고 있다([replit.com](https://www.replit.com/news/replit-acquires-cline)). 주식 교환 방식으로 Cline 가치는 약 $110M으로 평가됐다([aiweekly.co](https://aiweekly.co/alerts/replit-buys-cline-in-all-stock-deal-near-110m-valuation)). Cline VS Code 확장 프로그램은 Apache 2.0을 유지하지만, 호스팅 ClinePass와 Credits는 2027년 1월 15일 종료된다. 1,500만+ 다운로드, 10만+ DAU를 보유한 Cline은 Replit에 클라우드 플랫폼을 보완하는 엔터프라이즈급 온프레미스 역량을 제공한다.

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | GPT-5.6 퇴장 D+1, GPT-6.2 Sol 기본 전환 완료 |
| Claude Code | 99 | — | Opus 5.6 기본, 2x 부스트 4일차, 리셋 D-Day |
| Codex CLI | 99 | — | 24시간 퍼시스턴트 모드 안정 |
| GH Copilot | 99 | — | 도구 호출·의사결정 모델 프리뷰, 과금 변경 D-6 |
| Antigravity | 99 | — | Jules 흡수 D-7, v2.40.0 |
| Claude AI | 99 | — | 무료 리셋 마지막 날 |
| Windsurf | 89 | — | Devin Desktop 안정 운영 |
| Aider | 68 | — | 유지보수 모드 |
| Cursor | 51 | ↑2 | SpaceX 인수 후 회복세 16일차 |
| Gemini CLI | 1 | — | Antigravity CLI로 완전 대체 |

크리스마스 이브에도 AI 코딩 도구 판은 멈추지 않는다. Claude 사용자는 오늘 밤 리셋 버튼을 꼭 누르고, Copilot 관리자는 12/30 과금 변경을 체크하고, Jules 사용자는 12/31 전에 데이터를 반드시 백업하자.
