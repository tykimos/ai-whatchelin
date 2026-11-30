---
title: "Anthropic, 차기 모델 훈련 6주 연기 — Amodei '프론티어를 조절해야 한다' 에세이 발표"
date: 2026-11-30
lang: ko
categories: [news]
tags: [anthropic, dario-amodei, ai-safety, openai, sam-altman, chatgpt-anniversary, sonnet-4-5, opus-4-8, copilot-carbon, ant-ipo]
excerpt: "Dario Amodei가 차기 모델 사전훈련을 11월에서 1월로 6주 연기하고, 100명 이상 직원을 안전 부서로 재배치한다고 발표했다. 같은 날 ChatGPT 4주년을 맞은 Sam Altman도 호응했다."
---

ChatGPT 4주년인 오늘, AI 업계의 양대 리더가 동시에 '속도 조절'을 외쳤다. Anthropic CEO Dario Amodei는 차기 모델 훈련을 6주 연기하는 에세이를 발표했고, OpenAI CEO Sam Altman은 같은 날 공유 안전 기준을 촉구했다. 이와 함께 Sonnet 4.5 퇴역, Opus 4.8 Fast Mode 제거, 내일의 Copilot Carbon 가격 인상까지 겹치며 개발자 생태계가 격동의 하루를 보내고 있다.

## Anthropic: 차기 모델 사전훈련 1월로 연기, 100명+ 안전 부서 재배치

Dario Amodei가 "We Must Pace the Frontier, Part 2" 에세이를 발표하며 차기 모델 사전훈련을 11월에서 최소 1월로 6주 연기한다고 밝혔다([TechCrunch](https://techcrunch.com/2026/11/30/anthropic-delays-its-next-ai-model-as-amodei-calls-for-laws-to-slow-the-frontier/)). 100명 이상의 직원이 사전훈련 팀에서 정렬·보안·모니터링·안전장치 부서로 재배치된다([CNN](https://www.cnn.com/2026/11/30/tech/anthropic-pause-ai-models-safety-concerns)). Amodei는 "1월까지 안전·보안 진전에 만족하지 못하면 연기를 연장할 수 있다"고 했으며, 프론티어 모델 훈련 완료 후 14일 대기 기간을 도입하겠다고 밝혔다([CNBC](https://www.cnbc.com/2026/11/30/anthropic-delays-ai-model-pretraining-january.html)). 또한 특정 역량 임계치에 도달하는 모델의 훈련·배포를 차단할 수 있는 법률을 제안했다([Axios](https://www.axios.com/2026/11/30/amodei-new-essay-pacing-ai-delay)).

ANT 주가는 IPO 이후 처음으로 $100을 돌파하며 시장의 긍정적 반응을 보여줬다([CNBC](https://cnbc.com/2026/11/30/anthropic-delays-ai-model-pretraining-january.html)).

## Sam Altman, ChatGPT 4주년에 Amodei 호응

ChatGPT가 2022년 11월 30일 출시 4주년을 맞은 같은 날, Sam Altman과 Greg Brockman이 공유 안전 기준을 촉구하는 성명을 발표했다([Forbes](https://www.forbes.com/sites/zacharyfolk/2026/11/30/altman-echoes-amodeis-calls-for-shared-safety-standards-on-chatgpt-anniversary/)). 다만 TechCrunch는 Amodei의 구체적 제안(법률, 대기 기간, 인력 재배치)에 비해 OpenAI 측은 세부 사항이 빈약하다고 평가했다([TechCrunch](https://techcrunch.com/2026/11/30/openai-echoes-anthropics-call-to-pace-ai-minus-the-details/)).

## Anthropic D-Day: Sonnet 4.5 퇴역 + Opus 4.8 Fast Mode 제거

오늘부로 Sonnet 4.5가 API에서 공식 퇴역했다([Anthropic Docs](https://platform.claude.com/docs/en/resources/model-deprecations)). 동시에 Opus 4.8 Fast Mode도 제거되었으며, 이전과 달리 표준 속도 폴백 없이 에러를 반환한다([Claude Code Docs](https://code.claude.com/docs/en/fast-mode)). 미이전 시스템은 오늘부터 즉시 장애가 발생한다.

## Copilot Carbon D-1: 내일 가격 2배

GitHub Copilot의 Gemini 4 Carbon 도입 가격이 내일 12월 1일부터 $4/$20 per MTok으로 2배 인상된다([eWeek](https://www.eweek.com/news/google-gemini-4-carbon-api-pricing/)). Gemini 4 Neon이 에이전틱 코딩 특화 저비용 대안으로 부상 중이다.

## 마켓 펄스

| 도구 | 점수 | 변동 | 시그널 |
|---|---|---|---|
| ChatGPT | 99 | — | 4주년, GPT-6.2 Astra 전면 확대 완료 |
| Claude Code | 99 | — | Amodei 에세이 발표, Sonnet 4.5 퇴역 |
| Codex CLI | 99 | — | v0.171 안정 |
| Antigravity | 99 | — | Google 유일 코딩 에이전트, 안정 |
| Claude AI | 99 | — | 차기 모델 6주 연기, ANT $100 돌파 |
| GH Copilot | 99 | — | Carbon 가격 2배 D-1 |
| Windsurf | 89 | — | Devin Desktop 전환 후 안정 |
| Aider | 68 | — | 유지보수 모드, 44K 스타 |
| Cursor | 1 | — | OpenAI 차단 19일째, 130일 연속 바닥 |
| Gemini CLI | 1 | — | 퇴역 완료, Antigravity 전환 |

AI 업계의 양대 리더가 같은 날 속도 조절을 외친 것은 전례 없는 일이다. 모델 퇴역과 가격 인상이 겹치면서 개발팀은 마이그레이션과 비용 최적화를 동시에 처리해야 하는 주말을 보내고 있다.
