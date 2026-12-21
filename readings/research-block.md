# AI가 다른 회사의 AI 개발을 도와도 될까? Anthropic이 다음 Opus부터 막겠다는 'AI 만드는 연구'

**Anthropic이 12월 18일, 다음 Opus 모델부터 대형 언어 모델(LLM)의 사전학습 연구를 돕지 않고, 막힌 작업은 이전 모델로 넘기겠다고 발표했습니다. 11월에 나온 Fable 5.2부터는 AI 연구 실력이 덜 빨리 늘도록 학습 방식도 바꿨다고 밝혔습니다. 이유는 '컴퓨트 배수'라는 아이디어가 칩과 달리 한 번 퍼지면 되돌릴 수 없다는 것입니다. 업계에서는 "경쟁자의 사다리를 걷어찬다"는 반발이 거셉니다. 회사가 무엇을 왜 막는지, 반대하는 쪽은 무엇을 문제 삼는지, 아직 확인되지 않은 것은 무엇인지 차례로 살펴봅니다.**

![Expanding our safeguards on AI research 대표 이미지](https://assets.claude.com/52556007ea87e96dcefad45982e60bb9b8af69e3.jpg)

*이미지 출처: [Anthropic](https://www.anthropic.com/news/expanding-safeguards-ai-research)*

- [01. "이 작업은 이전 모델로 이어서 진행합니다"](#01)
- [02. 컴퓨트 배수란 무엇이고, 왜 칩보다 막기 어려울까](#02)
- [03. 무엇이 막히고 무엇은 그대로인가](#03)
- [04. 두 겹의 장치: 요청 차단과 학습 조정](#04)
- [05. "사다리 걷어차기"라는 반발](#05)
- [06. 내부 모델은 왜 예외일까](#06)
- [07. 아직 모르는 것, 그리고 남는 질문](#07)

## 01. "이 작업은 이전 모델로 이어서 진행합니다"

작은 AI 스타트업의 연구자를 떠올려 보겠습니다. 이 사람은 Claude에게 "우리 모델의 토크나이저(문장을 모델이 읽는 조각으로 자르는 규칙)를 바꿔 학습 효율을 높일 방법을 찾아 줘"라고 맡깁니다. 다음 Opus가 나온 뒤라면 이 요청은 막히고, 화면에는 막혔다는 표시가 뜹니다. 작업은 Claude 앱에서 자동으로 이전 모델이 이어받습니다. [공식 발표](https://www.anthropic.com/news/expanding-safeguards-ai-research)

같은 연구자가 금융 예측 모델이나 사기 거래 탐지 모델을 다듬어 달라고 하면 그대로 도움을 받습니다. Anthropic은 AI 연구 전체가 아니라 LLM을 처음부터 만드는 단계, 즉 사전학습에 쓰이는 연구를 겨냥한다고 설명했습니다. 다만 차단이 완벽하지 않아 의도하지 않은 작업까지 걸릴 수 있다는 점도 회사가 먼저 인정했습니다. [공식 발표](https://www.anthropic.com/news/expanding-safeguards-ai-research)

AI 회사가 자기 모델이 다른 회사의 AI 개발을 돕지 못하게 하겠다고 공개적으로 밝힌 것은 흔치 않은 일입니다. 발표 글은 공동 창업자이자 책임 있는 확장 정책 담당자인 Sam McCandlish의 이름으로 나왔고, 그는 이 결정이 환영받지 못할 것이라고 스스로 적었습니다. [공식 발표](https://www.anthropic.com/news/expanding-safeguards-ai-research) [TechCrunch 분석](https://techcrunch.com/2026/12/19/is-anthropic-restricting-ai-research-for-safety-or-to-kneecap-its-competitors/)

## 02. 컴퓨트 배수란 무엇이고, 왜 칩보다 막기 어려울까

AI 모델을 더 강하게 만드는 길은 크게 둘입니다. 칩을 더 많이 쓰거나, 같은 칩으로 더 많은 일을 하도록 알고리즘을 고치는 것입니다. 뒤쪽의 개선을 **컴퓨트 배수(compute multiplier)**라고 부릅니다. 같은 성능의 모델을 더 적은 계산으로 만들게 해 주는 아이디어라는 뜻입니다. [공식 발표](https://www.anthropic.com/news/expanding-safeguards-ai-research)

Anthropic의 설명에 따르면 중간 크기의 컴퓨트 배수 하나는 필요한 칩 수를 절반으로 줄일 수 있고, 이런 개선은 곱해집니다. 칩을 절반으로 줄이는 아이디어 세 개가 모이면 필요한 계산은 8분의 1이 됩니다. 회사는 사람이 1년 넘게 걸려 찾던 배수를 최신 AI가 몇 시간 만에 찾을 수도 있다고 봅니다. 이 부분은 회사의 추정이며, 구체적인 사례나 측정값은 공개되지 않았습니다. [공식 발표](https://www.anthropic.com/news/expanding-safeguards-ai-research)

칩과 아이디어의 차이가 이번 결정의 핵심입니다. [공식 발표](https://www.anthropic.com/news/expanding-safeguards-ai-research)

| 구분 | 고성능 칩 | 컴퓨트 배수(알고리즘 아이디어) |
|---|---|---|
| 만드는 곳 | 소수의 고도로 전문화된 공장 | 값싼 실험으로도 발견 가능 |
| 퍼지는 길 | 수출 통제로 어느 정도 관리 가능 | 논문, 유출, 공개 코드, 연구자 이직 |
| 퍼진 뒤 | 회수나 추적을 시도할 수 있음 | 한 번 알려지면 되돌릴 수 없음 |

회사는 배수를 누구나 쉽게 찾게 되면 생길 위험을 세 가지로 꼽았습니다. 생물무기나 사이버 공격 요청을 거절하지 않는 강력한 모델이 퍼질 수 있다는 점, AI가 다음 AI를 만드는 고리가 사람의 통제보다 빨라질 수 있다는 점, 그리고 중국이 미국과의 격차를 좁힐 수 있다는 점입니다. 회사는 미국 연구소가 중국 최고 모델보다 앞선 기간이 대개 6~12개월을 넘지 않는다고 적었습니다. [공식 발표](https://www.anthropic.com/news/expanding-safeguards-ai-research)

## 03. 무엇이 막히고 무엇은 그대로인가

다음 Opus에서 막히는 범위와 막히지 않는 범위를 회사 발표대로 정리하면 다음과 같습니다. 다음 Opus의 출시일은 아직 정해지지 않았습니다. [공식 발표](https://www.anthropic.com/news/expanding-safeguards-ai-research) [TNW 보도](https://thenextweb.com/news/nvidia-anthropic-research-block-musk-no-claude-licence)

| 구분 | 해당 작업 |
|---|---|
| 막힘 | LLM 사전학습 데이터, 토크나이저, 모델 구조, 옵티마이저(학습 중 가중치를 고치는 방법), 규모 확장. 모델 크기와 관계없이 적용 |
| 대부분 막히지 않음 (다음 Opus 기준) | 강화학습(RL), 커널(GPU에서 계산을 빠르게 돌리는 저수준 코드) 작업. 다만 이후 모델에서는 RL을 포함해 차단이 늘어날 수 있음 |
| 대상 아님 | 일반 코딩, LLM이 아닌 머신러닝(금융 모델, 추천 시스템, 사기 탐지 등) |

차단은 모든 사용자에게 기본으로 적용됩니다. 회사는 요청 뒤에 누가 있는지 알기 어렵고, 아침에 공개된 배수가 오후면 전 세계 연구소에서 쓰일 만큼 빨리 퍼진다는 점을 이유로 들었습니다. 막힌 작업은 앱에서는 자동으로 이전 모델로 넘어가고, API 개발자는 이 전환을 직접 켜서 쓸 수 있습니다. [공식 발표](https://www.anthropic.com/news/expanding-safeguards-ai-research)

## 04. 두 겹의 장치: 요청 차단과 학습 조정

이번 발표에는 성격이 다른 장치 두 가지가 들어 있습니다. 하나는 특정 요청이 들어오면 막는 **차단**이고, 다른 하나는 모델이 처음부터 특정 분야를 덜 알도록 만드는 **학습 조정**입니다. 학습 조정은 11월 Fable 5.2 출시 때 이미 시작됐지만, 당시에는 자세히 설명하지 않았다고 회사가 이번 글에서 인정했습니다. 두 장치 모두 목표는 이 분야 능력이 Claude Opus 5.5보다 크게 앞서 나가지 않게 하는 것입니다. [공식 발표](https://www.anthropic.com/news/expanding-safeguards-ai-research)

| 구분 | 차단 | 학습 조정 |
|---|---|---|
| 시작 | 다음 Opus부터 | Fable 5.2(11월)부터 |
| 작동 방식 | 특정 요청에 반응해 막고 이전 모델로 넘김 | 모델 안에 늘 들어 있음. 아는 것을 줄이고 행동은 건드리지 않는다는 설명 |
| 대상 | 가장 위험하다고 본 사전학습 연구 | 사전학습 방법, AI 구조, 커널 실력의 향상 속도 |
| 사용자에게 보이는가 | 막히면 표시됨 | 따로 표시되지 않음 |

학습 조정 때문에 다른 실력까지 떨어지지 않았느냐는 의문에 회사는 내부 평가 결과를 내놓았습니다. 정직성 평가에서 Fable 5.2는 1,137점(Elo)으로, 학습 조정 없이 만든 비교 모델의 1,118점보다 높았습니다. 틀린 사실을 말하지 않은 비율은 86.7%로 비교 모델의 87.3%와 오차 범위 안이었고, 일반 코딩과 전통적 머신러닝 점수도 차이가 오차 범위 안이라고 밝혔습니다. 모두 회사 내부 평가이며 외부에서 재현한 결과는 아직 없습니다. [공식 발표](https://www.anthropic.com/news/expanding-safeguards-ai-research)

회사는 6월의 실수도 꺼냈습니다. 당시 도입한 안전장치는 요청에 걸려도 사용자에게 알리지 않은 채 답변을 약하게 만들었고, 회사는 곧 이전 모델로 눈에 보이게 넘기는 방식으로 바꿨습니다. 이번 글에서는 몰래 작동하게 한 것이 잘못된 선택이었다고 적었습니다. "Claude가 일부러 일을 망친다"는 의심이 퍼진 데에는 자기 책임도 있다는 인정입니다. [공식 발표](https://www.anthropic.com/news/expanding-safeguards-ai-research) [Gizmodo 보도](https://gizmodo.com/some-legitimate-research-will-be-blocked-anthropic-adds-unpopular-new-safegaurd-2000854556)

## 05. "사다리 걷어차기"라는 반발

반응은 대체로 차가웠습니다. TechCrunch는 AI 엔지니어 Tejas Kumar가 X, Hacker News, Reddit 반응 374건을 모아 분류한 결과를 인용했는데, 291건이 반대, 8건이 찬성이었습니다. 나머지 75건이 어느 쪽인지는 기사에 나오지 않습니다. 개인이 모은 집계라 여론 전체를 대표한다고 보기는 어렵습니다. [TechCrunch 분석](https://techcrunch.com/2026/12/19/is-anthropic-restricting-ai-research-for-safety-or-to-kneecap-its-competitors/)

| 누가 | 무엇을 문제 삼았나 | 출처 |
|---|---|---|
| Nvidia 공식 AI 계정(X) | Anthropic을 직접 언급하지 않고, 연구를 제한하려는 시도가 의아하다고 게시. 오픈소스 AI를 옹호하는 Jensen Huang 영상을 함께 올림. 290만 회 이상 조회 | [TNW 보도](https://thenextweb.com/news/nvidia-anthropic-research-block-musk-no-claude-licence) |
| Elon Musk (xAI 대표) | Nvidia 게시물에 동의하는 짧은 답글 | [TNW 보도](https://thenextweb.com/news/nvidia-anthropic-research-block-musk-no-claude-licence) |
| Tim Sweeney (Epic Games 대표) | 안전 기능이 아니라고 보고 Apple 앱스토어 운영 방식에 빗댐 | [TechCrunch 분석](https://techcrunch.com/2026/12/19/is-anthropic-restricting-ai-research-for-safety-or-to-kneecap-its-competitors/) |
| David Sacks (미국 행정부 인사, 투자자) | 경쟁 문제를 안전 문제로 포장해 독점을 지키려 한다고 비판 | [TechCrunch 분석](https://techcrunch.com/2026/12/19/is-anthropic-restricting-ai-research-for-safety-or-to-kneecap-its-competitors/) |
| Carl T. Bergstrom (생물학자) | 노골적인 반경쟁 행위라고 비판 | [TechCrunch 분석](https://techcrunch.com/2026/12/19/is-anthropic-restricting-ai-research-for-safety-or-to-kneecap-its-competitors/) |
| Nathan Lambert (오픈 모델 연구자) | 여러 집단이 아이디어를 만들고 검증해 온 과학의 방식과 맞지 않는다고 지적 | [Gizmodo 보도](https://gizmodo.com/some-legitimate-research-will-be-blocked-anthropic-adds-unpopular-new-safegaurd-2000854556) |

항의는 행동으로도 이어졌습니다. GitHub 그룹 The Shop이 공개한 'MIT + NO CLAUDE' 라이선스는 MIT 라이선스와 같은 권한을 주되 Anthropic과 그 직원, 수집 프로그램, 학습 과정, 제품, 내부 연구 모델만 쓰지 못하게 했고, 공개 다음 날 오후까지 GitHub 별 약 9,900개를 받았습니다. 특정 조직을 빼는 조건 때문에 라이선스 스스로도 오픈소스가 아닌 '소스 공개'라고 밝히고 있습니다. 구독을 끊자는 'Declaude' 흐름도 소셜 미디어에서 퍼졌다고 Gizmodo는 전했습니다. [TNW 보도](https://thenextweb.com/news/nvidia-anthropic-research-block-musk-no-claude-licence) [Gizmodo 보도](https://gizmodo.com/some-legitimate-research-will-be-blocked-anthropic-adds-unpopular-new-safegaurd-2000854556)

이해관계도 함께 봐야 합니다. Nvidia는 Anthropic의 투자사이자 칩 공급사이면서 AI 칩의 중국 판매를 두고 Anthropic과 의견이 갈려 왔고, Musk는 Claude와 경쟁하는 Grok을 만드는 xAI를 이끕니다. 반대 목소리가 큰 만큼 찬성 쪽은 잘 보이지 않습니다. 이번에 살펴본 보도들에서 회사 밖에서 이름을 걸고 지지한 사람은 찾기 어려웠습니다. [TNW 보도](https://thenextweb.com/news/nvidia-anthropic-research-block-musk-no-claude-licence) [Gizmodo 보도](https://gizmodo.com/some-legitimate-research-will-be-blocked-anthropic-adds-unpopular-new-safegaurd-2000854556)

## 06. 내부 모델은 왜 예외일까

비판의 중심에는 이중 잣대 문제가 있습니다. Anthropic도 AI로 AI를 만들지만, 사내 연구용 모델에는 이번 제한이 없습니다. 회사는 이 점을 숨기지 않고, "능력을 자기만 쓰려 한다"는 의심이 나올 만하다고 인정했습니다. [공식 발표](https://www.anthropic.com/news/expanding-safeguards-ai-research)

회사가 내세운 차이는 "발견한 뒤에 무엇을 할 수 있느냐"입니다. 자사 모델이 배수를 찾으면 회사가 그 내용을 지키고, 그걸로 만든 모델을 시험하고, 필요하면 속도를 늦출 수 있습니다. 공개된 모델이 다른 누군가를 도와 배수를 찾으면 그중 어느 것도 할 수 없다는 설명입니다. 또 이번 제한 때문에 고객이 원하는 일부 쓰임을 지원하지 못해 사업상 손해도 본다고 덧붙였습니다. [공식 발표](https://www.anthropic.com/news/expanding-safeguards-ai-research)

내부 쪽에서 했다고 밝힌 조치는 다음과 같습니다. 모델 가중치 보안과 정렬 작업을 위해 다음 대형 사전학습을 최소 6주 미뤘고, 새 최고 성능 모델을 AI 능력 연구에 쓰기 전에 14일을 기다리는 방식을 시험하고 있으며, 외부 평가 기관에 직원에 가까운 시스템 접근 권한을 준다고 했습니다. 회사는 이런 조치가 자발적이라는 한계도 인정하며, 모든 최고 수준 개발사에 60~90일 정도의 대기 기간과 정부의 학습·출시 중단 권한을 두는 법을 지지한다고 밝혔습니다. 이 조치들이 실제로 지켜지는지 외부에서 확인한 자료는 아직 없습니다. [공식 발표](https://www.anthropic.com/news/expanding-safeguards-ai-research) [TechCrunch 분석](https://techcrunch.com/2026/12/19/is-anthropic-restricting-ai-research-for-safety-or-to-kneecap-its-competitors/)

## 07. 아직 모르는 것, 그리고 남는 질문

지금 나와 있는 자료는 회사의 발표와 그에 대한 찬반 의견이 대부분입니다. 실제로 어떤 요청이 얼마나 자주 막히는지, 엉뚱한 작업이 얼마나 걸리는지를 직접 써 보고 검증한 글은 아직 없습니다. 차단이 적용될 다음 Opus가 아직 나오지 않았기 때문입니다. [공식 발표](https://www.anthropic.com/news/expanding-safeguards-ai-research) [TNW 보도](https://thenextweb.com/news/nvidia-anthropic-research-block-musk-no-claude-licence)

당장 영향을 받는 사람은 LLM을 직접 학습시키거나 고치는 연구자와 스타트업입니다. 이런 일에 Claude를 쓰고 있다면 다음 Opus 출시 뒤 이전 모델로 넘어가는 경우가 생길 수 있고, API로 쓴다면 자동 전환을 켤지 정해야 합니다. 일반 코딩이나 LLM이 아닌 머신러닝 작업은 대상이 아니라고 회사는 밝혔습니다. [공식 발표](https://www.anthropic.com/news/expanding-safeguards-ai-research)

회사는 글 끝에서 모든 최고 수준 개발사가 자기 모델이 AI 연구를 얼마나 빠르게 할 수 있는지, 그 위험에 어떻게 대응하는지 공개해야 한다고 요구했습니다. 다른 회사가 이 요구에 답할지는 아직 알 수 없습니다. [공식 발표](https://www.anthropic.com/news/expanding-safeguards-ai-research)

마지막으로 질문 하나를 남깁니다. 위험한 아이디어가 퍼지는 것을 늦추기 위해 공개 모델의 능력을 제한하는 일, 그리고 그 제한을 만든 회사만 제한 없는 모델을 쓰는 일. 여러분은 이것을 안전을 위한 책임으로 보시나요, 아니면 앞서 간 회사가 사다리를 걷어차는 일로 보시나요?
