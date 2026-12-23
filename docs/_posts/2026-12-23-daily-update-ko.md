---
title: "GPT-5.6 Sol 퇴장 D-Day, Claude Code는 Opus 5.6 시대 개막"
date: 2026-12-23
lang: ko
categories: [news]
tags: [openai, gpt-5-6, gpt-6-2, retirement, anthropic, claude-code, opus-5-6, github-copilot]
excerpt: "GPT-5.6 Sol이 오늘 ChatGPT에서 완전히 사라진다. 한편 Claude Code v2.1.354는 Opus 5.6을 기본 모델로 전환하며 새 시대를 연다."
---

오늘 두 가지 큰 움직임이 동시에 벌어졌다. OpenAI는 GPT-5.6 Sol을 예정대로 퇴장시키며 세대교체를 단행했고, Anthropic은 Claude Code의 기본 모델을 Opus 5.6으로 조용히 올려놓았다.

## OpenAI: GPT-5.6 Sol, 167일 만에 퇴장

11월 23일 예고된 대로 OpenAI가 GPT-5.6 Sol을 ChatGPT Chat·Work·Codex에서, Terra를 Work·Codex에서 제거했다([OpenAI Community](https://community.openai.com/t/deprecation-notice-upcoming-model-shutdowns-in-2026/1379553)). GPT-6.2 Sol이 채팅 탭 기본 모델이 됐으며, Luna만 5.6 세대 중 Work·Codex에 잔류한다([AndroidHeadlines](https://www.androidheadlines.com/2026/11/openai-rolls-out-gpt-6-2-sol-retires-gpt-5-6.html)).

커뮤니티 반응은 뜨겁다. "GPT-5.6 Sol이 퇴장하면 OpenAI를 쓸 이유가 거의 없다"는 글이 올라왔고([OpenAI Community](https://community.openai.com/t/goodbye-gpt-5-6-sol-and-goodbye-openai/1421932)), 출시부터 퇴장까지 고작 167일이라는 점에서 "2세대 전 모델 퇴장" 정책 자체에 의문을 제기하는 목소리도 나온다([OpenAI Community](https://community.openai.com/t/last-time-it-was-gpt-4o-this-time-it-s-gpt-5-6-next-time-it-could-be-the-model-you-use/1422912)). 글쓰기·보안 분석에서 GPT-5.6이 더 나았다는 사용자들은 유료 구독자에게라도 레거시 접근 옵션을 남겨달라고 요구하고 있다([OpenAI Community](https://community.openai.com/t/please-dont-retire-gpt-5-6-sol/1420807)).

## Claude Code: v2.1.354, Opus 5.6이 기본 모델로

Claude Code v2.1.354가 12월 22일경 npm에 배포됐다([labmemo](https://labmemo.com/claude-code-v2-1-354-opus56-sonnet56-default-2026-12/)). 핵심 변경사항은 Opus 5.6(claude-opus-5-6)과 Sonnet 5.6이 기본 모델로 전환된 것이다([Havoptic](https://www.havoptic.com/r/claude-code-2.1.354)). 1M 토큰 컨텍스트와 $4/$20 토큰 가격이 적용되며, 커넥터 파일 전송 기능도 포함됐다. 2x 사용량 홀리데이 부스트도 3일째 운영 중이라(1월 3일까지)([Shattered](https://shattered.io/claude-opus-5-6-sonnet-5-6-pricing-4-20-vs-2-10-free-default-dec-22/)) Opus 5.6을 체험하기에 최적의 타이밍이다.

## GitHub Copilot: GPT-Ada 비공개 프리뷰 시작 + 코드 리뷰 과금 D-7

이번 주 가장 조용하면서도 큰 움직임은 GitHub에서 나왔다. 12월 21일 GPT-Ada가 Copilot Business·Enterprise 고객 일부에게 비공개 프리뷰로 열렸다([Let'sDataScience](https://letsdatascience.com/news/github-copilot-opens-gpt-ada-private-preview-to-select-custo-a4795b5f)). Epoch AI 기준 ECI 1위(273개 모델 중)인 이 모델은 장기 에이전틱 코딩, 대규모 리팩터, 마이그레이션, 인프라 작업에 최적화됐다([AlphaSignal](https://alphasignal.ai/news/github-opens-gpt-ada-to-enterprise-developers-for-long-running-coding-jobs)). Microsoft Foundry에서도 Voyager 프로그램을 통해 프리뷰가 시작됐다([Azure Blog](https://azure.microsoft.com/en-us/blog/gpt-ada-arrives-in-microsoft-foundry-in-private-preview-frontier-intelligence-for-frontier-reasoning-for-the-hardest-problems/)). 가격·SLA·GA 일정은 미공개 상태다.

## GitHub Copilot: 코드 리뷰 과금 체계 변경 D-7

GPT-6.3 Astra GA 운영은 순항 중이지만, 조직 관리자들은 12월 30일 과금 변경을 주의해야 한다. 이 날부터 Copilot 라이선스를 가진 구성원의 코드 리뷰 비용이 기본적으로 조직에 청구된다([GitHub Blog](https://github.blog/changelog/2026-11-25-copilot-code-review-billing-will-default-to-the-organization)). 기존 방식을 유지하려면 조직 설정 > Copilot > Policies에서 "Member"를 선택해야 한다. Fusion 모델 30% 할인도 12월 31일 종료([LetDataScience](https://letsdatascience.com/news/github-makes-openais-gpt-63-astra-generally-available-in-cop-842f0dfe)).

## 연말 카운트다운

| 데드라인 | D-Day | 대응 |
|---|---|---|
| GPT-5.6 퇴장 | **오늘** (12/23) | 워크플로우 전환 완료 확인 |
| Copilot 코드 리뷰 과금 변경 | D-7 (12/30) | 조직 과금 설정 확인 |
| Jules 완전 종료 | D-8 (12/31) | 세션·설정 내보내기 |
| Copilot Fusion 할인 종료 | D-8 (12/31) | 할인 적용 작업 마무리 |

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | GPT-5.6 퇴장 D-Day, GPT-6.2 Sol 기본 전환 |
| Claude Code | 99 | — | v2.1.354 Opus 5.6 기본 전환, MCP 스킬 GA |
| Codex CLI | 99 | — | 24시간 퍼시스턴트 모드 안정 |
| GH Copilot | 99 | — | GPT-Ada 비공개 프리뷰, 코드 리뷰 과금 D-7 |
| Antigravity | 99 | — | Jules 흡수 D-8 |
| Claude AI | 99 | — | 2x 홀리데이 부스트 3일차 |
| Windsurf | 89 | — | 안정 운영 |
| Aider | 68 | — | 유지보수 모드 |
| Cursor | 49 | ↑4 | SpaceX 인수 후 회복세 가속 |
| Gemini CLI | 1 | — | Antigravity CLI로 완전 대체 |

OpenAI의 모델 퇴장 주기가 점점 빨라지는 가운데, Anthropic은 새 모델을 기본값으로 밀어넣고 v2.1.353에서 MCP 스킬을 GA로 졸업시키며 존재감을 키우고 있다([Remio](https://www.remio.ai/articles/claude-code-v2-1-353-makes-mcp-skills-generally-available)). Black Duck 조사에 따르면 엔터프라이즈 엔지니어 중 AI 코딩 도구 도입률이 97%에 달하지만, 거버넌스 체계는 30%에 불과하다([TheAIEngineer](https://theaiengineer.substack.com/p/ai-coding-tools-what-changed-in-the)). 연말까지 주의해야 할 과금·정책 변경이 산적해 있으니 관리자들은 체크리스트를 확인하자.
