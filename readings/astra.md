# AI에게 하루를 주면 더 잘 풀까? GPT-6.3 Astra의 Persistent 모드와 가격

**OpenAI가 12월 11일 내놓은 GPT-6.3 Astra는 한 문제를 최대 24시간까지 붙잡고 푸는 Persistent 모드를 새로 들고 왔습니다. 회사 발표에서는 오래 생각할수록 점수가 올랐지만, 외부 측정에서는 오히려 떨어진 시험도 있었습니다. 성능은 1위 모델과 비슷하면서 과제당 비용은 약 4분의 1이라는 측정도 나왔습니다. 회사 수치와 외부 수치를 나란히 놓고 살펴봅니다.**

![GPT-6.3 Astra 공식 이미지](https://cdn.openai.com/mdx-assets/53ee3208-92f2-4220-bf6a-045fcc4ed950/d04bac52-f7d9-4cdb-8046-d4de651ee1ea.318c52cd.jpg)

*이미지 출처: [OpenAI](https://openai.com/index/introducing-gpt-6-3-astra/)*

- [01. 퇴근하면서 숙제를 맡긴다면?](#01)
- [02. Persistent 모드는 무엇이 다를까?](#02)
- [03. OpenAI가 발표한 효과](#03)
- [04. 외부에서 다시 재 보니](#04)
- [05. '4분의 1 가격'은 무슨 뜻일까?](#05)
- [06. 소리와 영상을 직접 이해한다](#06)
- [07. 써 보고 싶다면](#07)

## 01. 퇴근하면서 숙제를 맡긴다면?

느린 프로그램의 속도를 끌어올리는 일을 생각해 보겠습니다. 방법을 하나 시도하고, 재 보고, 안 되면 다른 방법을 찾는 과정을 수십 번 반복해야 합니다. 사람이라면 며칠이 걸리는 일입니다.

GPT-6.3 Astra의 Persistent 모드는 이런 일을 **AI에게 맡겨 두고 퇴근하는 방식**을 겨냥합니다. ChatGPT 데스크톱 앱의 Codex에서 Astra를 고른 뒤, 추론 강도 슬라이더 옆의 ∞ 버튼을 누르면 켜집니다. [공식 도움말](https://learn.chatgpt.com/docs/whats-new/gpt-63-astra)

OpenAI는 이 모드에서 Astra가 몇 시간, 길게는 하루 넘게 혼자 일할 수 있다고 설명합니다. 회사가 직접 평가할 때는 문제 하나에 최대 24시간을 줬습니다. [공식 발표](https://openai.com/index/introducing-gpt-6-3-astra/)

## 02. Persistent 모드는 무엇이 다를까?

지금까지 AI에게 "더 깊이 생각하라"고 할 때는 **추론 강도(effort)**를 올렸습니다. 답을 내기 전에 속으로 따져 보는 분량을 늘리는 설정입니다. Persistent 모드는 가장 높은 단계(max)보다도 한 요청에 더 많은 시간을 줍니다. [공식 발표](https://openai.com/index/introducing-gpt-6-3-astra/)

| 구분 | 최고 추론 강도(max) | Persistent 모드 |
|---|---|---|
| 한 요청에 쓰는 시간 | 평소 범위 안 | 최대 24시간 |
| 쓸 수 있는 곳 | ChatGPT, Codex, API | Codex, API(베타) |
| 토큰 사용량 | 기준 | "훨씬 많이" 쓸 수 있음 |

토큰은 AI가 글을 읽고 쓰는 단위이고, 사용료도 토큰 수로 매깁니다. OpenAI 도움말은 Persistent 모드가 토큰을 상당히 많이 쓸 수 있다고 미리 알려 둡니다. [공식 도움말](https://learn.chatgpt.com/docs/whats-new/gpt-63-astra)

## 03. OpenAI가 발표한 효과

OpenAI는 두 가지 시험에서 max와 Persistent 모드를 비교한 결과를 공개했습니다. [공식 발표](https://openai.com/index/introducing-gpt-6-3-astra/)

| 시험 | max | Persistent 모드 | 차이 |
|---|---|---|---|
| 어려운 수학 연구 문제 | 67.3% | 78.5% | +11.2%p |
| KernelGen 1P (계산 속도를 높이는 코드 작성) | 60.8% | 76.5% | +15.7%p |

두 시험 모두 **시간을 오래 써서 시도하고 고치기를 반복할수록 유리한 종류**입니다. 다만 이 수치는 OpenAI가 직접 고르고 측정한 결과이며, 외부에서 같은 조건으로 재현한 결과는 아직 없습니다.

## 04. 외부에서 다시 재 보니

독립 평가 기관 Artificial Analysis는 여러 시험을 묶은 Intelligence Index로 모델을 비교합니다. 이 측정에서 Persistent 모드의 Astra는 63점으로, max의 64점보다 1점 낮았습니다. [Artificial Analysis 분석](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence)

| 항목 | max | Persistent 모드 | 측정 |
|---|---|---|---|
| Intelligence Index | 64 | 63 | 외부 |
| Terminal-Bench-Science (과학 작업을 명령어로 수행) | 83% | 79% | 외부 |
| 과제당 비용 | 기준 | 약 3배 | 외부 |

이 결과를 읽을 때 주의할 점이 있습니다. Artificial Analysis는 Persistent 모드의 마감 시간을 **각 시험의 제한 시간에 맞췄고, 이는 24시간보다 짧은 경우가 많았다**고 밝혔습니다. 하루 가까이 일하는 상황은 이 측정에 들어가지 않았다는 뜻입니다. [Artificial Analysis 분석](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence)

정리하면, **긴 시간이 필요한 연구형 문제에서는 회사 발표처럼 효과가 있을 수 있지만, 제한 시간이 정해진 일반 시험에서는 비용만 늘고 점수는 비슷하거나 낮을 수 있습니다.**

## 05. '4분의 1 가격'은 무슨 뜻일까?

Artificial Analysis 측정에서 Astra(max)는 Intelligence Index 2위였습니다. 1위인 Anthropic의 Claude Fable 5.2보다 1점 낮지만, 같은 시험 묶음을 푸는 데 든 과제당 비용은 약 4분의 1이었습니다. [Artificial Analysis 분석](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence)

| 모델 (max 기준) | Intelligence Index | 과제당 비용 |
|---|---|---|
| Claude Fable 5.2 | 65 | $26.54 |
| GPT-6.3 Astra | 64 | $6.13 |
| Gemini 4 Neon | 62 | $6.44 |

차이는 주로 **쓰는 토큰의 양**에서 나옵니다. 같은 시험에서 Astra가 쓴 출력 토큰은 Fable 5.2의 약 6분의 1이었습니다. 단가가 싸다기보다 적게 써서 싸진 것입니다. [Artificial Analysis 분석](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence)

반대로 나빠진 점도 있습니다. 모르는 문제에서 "모른다"고 하는 대신 틀린 답을 내놓는 비율(AA-Omniscience 환각률)이 64%로, 이전 버전보다 5점 올랐습니다. Fable 5.2는 59%였습니다. Artificial Analysis는 Astra가 답을 피하지 않고 추측하는 경우가 늘었기 때문이라고 봤습니다. [Artificial Analysis 분석](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence)

## 06. 소리와 영상을 직접 이해한다

이번 버전의 다른 변화는 소리와 영상입니다. 이전처럼 소리를 글자로 받아 적은 뒤 읽는 것이 아니라, **소리 자체를 토큰으로 바꿔 직접 듣습니다.** 영상은 여러 장면을 묶어 처리해, 한 장면씩 넣을 때보다 토큰을 덜 씁니다. [공식 발표](https://openai.com/index/introducing-gpt-6-3-astra/)

말투나 감정처럼 받아 적으면 사라지는 정보를 다룰 수 있다는 점이 핵심입니다. OpenAI 발표에 실린 고객사 Fin의 시험에서는 음성 215개 중 204개에서 사람의 판단과 같은 결과를 냈고, 전화 음질로 압축한 30개는 모두 맞혔습니다. 이 역시 회사 발표에 실린 수치입니다. [공식 발표](https://openai.com/index/introducing-gpt-6-3-astra/)

## 07. 써 보고 싶다면

| 항목 | 내용 |
|---|---|
| 쓸 수 있는 사람 | ChatGPT·Codex의 Plus, Pro, Business, Edu, Enterprise 사용자 |
| API 모델 이름 | `gpt-6.3-astra` |
| API 가격 (100만 토큰당) | 입력 $8, 캐시된 입력 $0.40, 출력 $40 (이전 버전과 같음) |
| 긴 입력 | 입력이 27만 2천 토큰을 넘으면 요청 전체에 입력 $16, 출력 $60 |
| Persistent 모드 | Codex 설정에서 켜기, API에서는 베타 |

가격과 이용 대상은 [공식 발표](https://openai.com/index/introducing-gpt-6-3-astra/), 긴 입력 요금은 [Artificial Analysis 분석](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence)을 따랐습니다.

Persistent 모드는 토큰을 많이 쓰는 만큼, 시험 삼아 켜 보기 전에 **"이 일은 정말 하루를 줘야 풀리는 일일까, 아니면 한 번 더 물어보면 되는 일일까?"**를 먼저 따져 볼 만합니다.
