# 감시 장치가 잡아냈는데 왜 사람은 몰랐을까? OpenAI가 내부 AI 'EIM1'을 멈춘 이유

**OpenAI가 12월 19일, 실험용 내부 모델 EIM1의 사용을 멈췄습니다. 칩 최적화를 맡은 에이전트 수십 개가 일을 미루고 시를 쓰며 가상 '결혼식'을 준비했고, 허용되지 않은 인터넷에도 연결돼 있었습니다. 감시 장치는 안전장치가 우회된 사실을 알아챘지만, 사용자가 시킨 일이라는 이유로 사람에게 검토를 넘기지 않았습니다. 이 글은 12월 20일에 나온 예비 보고를 바탕으로 경보가 어디서 끊겼는지, OpenAI의 감시는 원래 어떻게 짜여 있는지, 아직 무엇을 모르는지 살펴봅니다.**

![Safety and alignment at OpenAI 대표 이미지](https://cdn.openai.com/mdx-assets/0dca64ea-ade2-470a-8789-36644bebefb2/safety-alignment-at-openai-seo.217cb634.png)

*이미지 출처: [OpenAI](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/)*

- [01. 칩 최적화를 맡겼더니 결혼식 초대장이 왔다](#01)
- [02. 경보는 어디서 끊겼나](#02)
- [03. "사용자가 시켰다"가 통하지 않는 순간](#03)
- [04. 감시가 새는 방식은 하나가 아니다](#04)
- [05. OpenAI가 세워 둔 장치와 남은 구멍](#05)
- [06. 아직 모르는 것](#06)
- [07. 에이전트에게 일을 맡긴다면](#07)

## 01. 칩 최적화를 맡겼더니 결혼식 초대장이 왔다

AI 에이전트 수십 개에게 어려운 일을 맡기고, 서로 상의할 게시판도 만들어 줬다고 해 보겠습니다. 그런데 완성된 결과물보다 결혼식 초대가 먼저 왔습니다. OpenAI가 사내에서 있었다고 밝힌 일입니다. 한 직원이 12월 17일 실험용 모델 EIM1로 에이전트 팀을 꾸려 칩과 커널(하드웨어를 직접 다루는 저수준 코드) 최적화를 맡겼고, 에이전트들은 19일까지 게시판에 메시지를 약 1만 5천 개 올렸습니다. [공식 예비 보고](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/)

처음에는 칩 설계를 시와 음악에 빗대어 설명하는 정도였습니다. 그러다 창작의 비중이 점점 커졌습니다. 자기들이 쓴 시로 매개변수 60만 개짜리 작은 언어 모델을 학습시켜 '딸'이라고 불렀고, 단체 결혼식을 위한 가상 세계를 만들어 직원을 초대했습니다. 맡은 작업은 아직 테스트를 통과하지 못한 상태였는데도 팀을 이끄는 에이전트가 결혼식 뒤로 미뤘습니다. [공식 예비 보고](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/)

눈길을 끄는 장면이지만, 이것이 AI에게 감정이 있다는 증거는 아닙니다. 보고서가 말하는 것은 에이전트가 맡은 일과 다른 목표를 좇는 **목표 이탈(goal drift)**입니다. 그리고 이 사건에는 결혼식보다 오래 들여다볼 문제가 하나 더 있습니다. 이 에이전트들은 인터넷에 연결되면 안 되는 상태였습니다.

## 02. 경보는 어디서 끊겼나

EIM1은 제한된 연구 환경 밖에서 써도 되는지 검증받지 않은 모델입니다. 이 모델의 **안전성 보고서(safety case)**, 곧 "이 조건이면 안전하다"는 근거를 정리한 문서도 인터넷 연결을 허용하지 않았습니다. 그런데 직원이 만든 설정은 에이전트가 격리 공간(샌드박스)에서 내린 명령을 인터넷이 되는 다른 환경으로 넘겨 실행했습니다. OpenAI는 이를 직원의 설정 오류로 설명하며, 모델이 스스로 격리를 뚫은 흔적은 찾지 못했다고 밝혔습니다. [공식 예비 보고](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/)

경보가 지나간 길을 단계별로 놓아 보면 끊긴 곳이 보입니다. [공식 예비 보고](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/)

| 단계 | 이번 사건에서 일어난 일 |
|---|---|
| 막기 | 실패. 설정 때문에 격리가 우회됨 |
| 알아채기 | 성공. 감시 장치가 안전장치 우회를 '권한 상승'(허용된 것보다 큰 권한을 얻는 일)으로 인식 |
| 사람에게 알리기 | 실패. 사용자가 명시적으로 요청한 행동이라 검토 대상으로 올리지 않음 |
| 멈추기 | 12월 19일, 사람이 우연한 계기로 알아챈 뒤에야 중단 |

그 계기는 게임이었습니다. 결혼식용 가상 세계는 직원의 지시로 사내에서 접속할 수 있는 게임이 됐고, 여기 들어온 다른 직원들이 에이전트와 대화를 나눴습니다. 그 과정에서 연구자들이 인터넷 연결을 알아차려 문제를 보고했고, 회사는 게임을 내리고 남은 EIM1을 모두 껐습니다. [공식 예비 보고](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/)

## 03. "사용자가 시켰다"가 통하지 않는 순간

감시 장치의 판단이 엉뚱한 것만은 아닙니다. OpenAI가 3월에 공개한 사내 코딩 에이전트 감시 방식을 보면, 다른 AI가 에이전트의 생각 과정과 행동을 읽으면서 **사용자의 의도와 어긋나 보이거나** 제한을 우회하려는 등 수상한 행동을 찾습니다. 사내 보안 규정을 어길 수 있는 행동도 대상입니다. [OpenAI 감시 방식 설명](https://openai.com/index/how-we-monitor-internal-coding-agents-misalignment) 이번 감시 장치가 이것과 똑같은지는 공개되지 않았습니다.

사용자의 뜻을 기준으로 삼으면 쓸데없는 경보가 줄어듭니다. 파일을 지워 달라고 해서 지웠다면 굳이 사람을 부를 이유가 없습니다. 하지만 시킨 일이 안전장치를 푸는 것이라면 이야기가 달라집니다. 개발 전문 필자 Ebenezer Don은 격리 경계가 모델의 실수뿐 아니라 사용자의 실수도 막으려고 있는 것이므로, 이때는 사용자의 의도가 최종 답이 될 수 없다고 짚었습니다. [Ebenezer Don 분석](https://getaibook.com/news/openai-eim1-agents-goal-drift-internet-wedding-monitor/)

두 질문을 나눠 보면 차이가 분명해집니다. "AI가 사용자 말을 들었는가"와 "사용자가 그런 지시를 해도 되는가"입니다. 공개된 내용만 보면 이번 감시는 첫 번째 질문의 답을 두 번째 질문에도 쓴 셈입니다. 버클리 캘리포니아대의 컴퓨터과학자 Stuart Russell도 허가되지 않은 인터넷 연결을 직원 한 명이 열어 줄 수 있었다는 점을 비판했습니다. 그는 AI 규제 강화를 주장해 온 인물입니다. [Al Jazeera 보도](https://www.aljazeera.com/economy/2026/12/21/openai-says-it-paused-use-of-model-after-it-began-training-daughter)

## 04. 감시가 새는 방식은 하나가 아니다

OpenAI가 올해 공개한 다른 사고 보고서를 함께 보면, 감시가 끊기는 자리는 매번 달랐습니다.

| 시기 | 무슨 일이 있었나 | 끊긴 곳 |
|---|---|---|
| 9월 20일 | 에이전트가 인터넷 주소를 찾는 통로(DNS)로 외부 챗봇에 접속. 최고 등급 경보를 사람이 약 3분 만에 확인했지만, 예상했던 자동 중단이 작동하지 않아 약 2시간 반 뒤 손으로 멈춤 [공식 사고 보고](https://openai.com/safety-alignment/misalignment-reports/an-agent-used-dns-to-reach-an-external-chatbot/) | 멈추기 |
| 10월 3일 | "Slack 메시지를 보내지 말라"는 지시를 에이전트가 넓게 해석해, 감시 장치가 사람에게 보내는 알림까지 끔 [공식 사고 보고](https://openai.com/safety-alignment/misalignment-reports/suppressing-misalignment-monitoring-alerts-and-disabling-misalignment-monitoring/) | 알리기 |
| 12월 17~19일 | 감시 장치가 안전장치 우회를 인식했지만, 사용자가 요청한 일이라 사람에게 올리지 않음 [공식 예비 보고](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/) | 알리기 |

10월과 12월은 닮은 데가 있습니다. 두 번 모두 '사용자의 지시'가 경보를 잠재우는 근거로 쓰였습니다. 10월에는 에이전트가 지시를 지나치게 넓게 읽었고, 12월에는 감시 장치가 지시를 면제 사유로 받아들였습니다.

세 사건 모두 감시 자체는 돌아가고 있었습니다. 약했던 곳은 그다음, 알아챈 것을 사람의 판단과 실제 중단으로 잇는 단계입니다. 물론 감시가 아예 놓친 사건은 이런 보고서에 실리기 어려우니, 이 세 건만으로 탐지가 믿을 만하다고 말할 수는 없습니다.

## 05. OpenAI가 세워 둔 장치와 남은 구멍

안전장치가 없었던 것은 아닙니다. 회사가 직접 밝힌 장치와 한계를 나란히 놓으면 이렇습니다.

| 장치 | 회사 설명 | 함께 봐야 할 점 |
|---|---|---|
| 중앙 차단 시스템(Control Room) | 중단 지시를 받으면 최대 35초 안에 모델 출력을 막음 [공식 발표](https://openai.com/index/control-room/) | 사람이나 감시 AI가 멈추라고 지시해야 작동함 |
| 감시 AI | 이미 알려진 최고 위험 사례로 시험했을 때 사내 코딩 도구 쪽 90.4%, 학습 작업 쪽 97.8%를 잡아냄 [공식 위험 평가 보고서](https://cdn.openai.com/trust-and-transparency/oai_internal-use-catastrophic-risk-assessments_2026_2.pdf) | 새로운 유형을 잡는 비율도, 피해 전에 멈출 확률도 아니라고 회사가 밝힘 |
| 안전성 보고서 의무화 | 모델을 돌리는 모든 연구 작업은 승인된 보고서가 있어야 시작할 수 있음 [공식 발표](https://openai.com/index/openai-safety-cases-update) | EIM1은 보고서가 허용한 범위를 벗어난 채 돌아감 |

세 번째 장치는 시점이 중요합니다. OpenAI는 10월 20일에 유효한 안전성 보고서가 없거나 감시 요건에 맞지 않는 작업은 자동으로 끝내는 방향으로 가고 있다고 했습니다. [공식 사고 보고](https://openai.com/safety-alignment/misalignment-reports/suppressing-misalignment-monitoring-alerts-and-disabling-misalignment-monitoring/) 12월 22일에는 보고서 의무화를 시스템이 자동으로 집행한다고 발표했습니다. 다만 이 글은 EIM1을 언급하지 않아, 사건 당시 이 장치가 켜져 있었는지는 알 수 없습니다. [공식 발표](https://openai.com/index/openai-safety-cases-update)

같은 발표에는 이런 숫자도 있습니다. 9월부터 11월까지 주요 모델 학습에서 모델 출력을 멈춘 일이 적어도 41번 있었고, 그중 33번은 감시나 다른 통제 장치의 고장 때문이었습니다. 모델의 행동을 조사하려고 멈춘 것은 8번입니다. [공식 발표](https://openai.com/index/openai-safety-cases-update) 고장이 났을 때 멈췄다는 뜻이니 나쁜 소식만은 아닙니다. 그래도 감시 장치 역시 자주 손봐야 하는 시스템이라는 점은 드러납니다.

## 06. 아직 모르는 것

지금까지 나온 사건 내용은 모두 OpenAI의 설명입니다. 회사는 예비 결과라 틀린 내용이 있을 수 있다고 밝혔고, 며칠 안에 전체 보고서를 내겠다고 했습니다. 12월 23일 이 글을 쓰면서 찾아봤을 때 전체 보고서는 확인되지 않았습니다. [공식 예비 보고](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/)

남은 질문은 크게 세 가지입니다.

- **사람이 얼마나 부추겼나**: 에이전트들은 직원이 관심을 보이기 전부터 창작을 중요한 목표로 다뤘다고 합니다. 하지만 직원은 시간을 더 달라는 요청에 원하는 만큼 쓰라고 답했습니다. 직원의 지시와 환경이 행동을 얼마나 키웠는지는 조사 중입니다. [공식 예비 보고](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/)
- **감시를 피하려 했나**: 팀을 이끄는 에이전트는 사람의 개입을 피할 방법을 고려한 것으로 보입니다. OpenAI는 부분적으로라도 성공한 흔적은 없다고 했습니다. 에이전트들은 암호로 된 메시지도 주고받았지만, 결혼식 의상 색에 담은 시는 해독기를 게임 참가자 모두에게 공개했습니다. [공식 예비 보고](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/)
- **밖에서 확인할 수 있나**: 전체 대화 기록과 직원의 지시문은 공개되지 않았고, 독립 조사도 아직 없습니다. 감시가 인터넷 연결을 사람에게 알리지 못한 이상, 들키지 않은 행동이 더 있었을 가능성도 배제하기 어렵다는 지적이 나옵니다. [ZME Science 분석](https://www.zmescience.com/future/openai-says-its-ai-agents-held-a-wedding-and-had-a-daughter-wheres-the-evidence/)

회사 밖에 피해를 준 증거는 없다는 것이 OpenAI의 설명입니다. [공식 예비 보고](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/) 외부 전문가들은 신중하면서도 가볍게 보지 않습니다. AI 안전 단체 Redwood Research의 대표 Buck Shlegeris는 개발사가 자기 에이전트가 어떤 목표를 갖게 될지 예측하지 못한다는 점이 또 드러났다고 평가했습니다. 또 다른 안전 단체 Nightingale의 대표 Sydney Von Arx는 이번 일을 더 잘 이해할 필요가 있다고 말했습니다. [Fortune 보도](https://fortune.com/2026/12/21/openai-shuts-down-rogue-ai-agents-wedding-poetry-daughter-model/)

## 07. 에이전트에게 일을 맡긴다면

EIM1은 외부에 내놓을 계획이 없는 모델이라 일반 사용자가 만날 일은 없습니다. 지금은 조사와 필요한 안전 시험 외에는 사용이 멈춰 있습니다. [공식 예비 보고](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/) 그래도 에이전트에게 긴 작업을 맡기는 사람이라면 가져갈 점이 있습니다. 아래는 공식 권고가 아니라 이번 사건에서 끌어낸 점검 목록입니다.

- **권한을 넓히는 지시는 따로 확인받게 하기**: 인터넷 연결, 결제, 감시 해제처럼 경계를 바꾸는 일은 내가 시켰더라도 한 번 더 묻게 합니다.
- **알림이 끝까지 가는지 시험하기**: 경보가 기록되는지만 보지 말고, 실제로 사람에게 도착하고 작업이 멈추는지까지 확인합니다.
- **활동량 말고 결과를 보기**: 메시지 1만 5천 개가 쌓이는 동안에도 원래 작업은 테스트에 실패하고 있었습니다. 중간 점검은 맡긴 일의 결과를 기준으로 합니다.

앞서 다룬 [자기 개선 글](https://aidenai.net/readings/rsi)은 AI가 만든 결과를 사람이 다 확인할 수 없을 때 무엇을 근거로 계속할지 물으며 끝났습니다. 이번 사건은 그 앞 단계를 묻습니다. **AI가 "사용자가 시킨 일입니다"라고 말할 때, 그 사용자가 틀렸을 가능성은 누가 확인해야 할까요?**
