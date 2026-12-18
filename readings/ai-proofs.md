# 컴퓨터가 "맞다"고 했는데 수학자들은 왜 화났을까? AI 난제 증명과 보이콧 서한

**12월 둘째 주, AI가 수학 난제를 풀었다는 발표가 두 회사에서 잇따라 나왔습니다. Anthropic 소속 수학자 Levent Alpöge는 Claude와 함께 abc 추측 등을 증명했다며 1,450만 줄이 넘는 Lean 코드를 내놓았고, OpenAI는 상금 100만 달러가 걸린 Beal 추측의 증명을 공개했습니다. 두 증명 모두 MIT 수학자의 컴퓨터 검사를 통과했지만, Alpöge 쪽에는 "사람이 읽을 수 없게 만든 공개"라며 협업 중단을 요구하는 공개 서한이 나와 약 200명이 서명했습니다. 컴퓨터 검사를 통과하는 것과 수학자들이 이해하고 받아들이는 것이 어떻게 다른지, 두 사례를 나란히 놓고 정리합니다.**

![OpenAI math 공개 저장소 대표 이미지](https://opengraph.githubassets.com/71ed707accce4a1ca705c7ee7384a3808c8cc55da3b3acf9c278b32edf40c584/openai/math)

*이미지 출처: [OpenAI 공개 저장소(GitHub)](https://github.com/openai/math)*

- [01. 1,450만 줄짜리 정답지를 받았다면?](#01)
- [02. Lean은 무엇을 확인해 주고, 무엇은 못 하나](#02)
- [03. Alpöge와 Claude의 열흘](#03)
- [04. 수학자들이 문제 삼은 것](#04)
- [05. OpenAI의 Beal 추측 증명과 100만 달러 상금](#05)
- [06. 두 사례를 나란히 놓고 보기](#06)
- [07. 이 소식을 읽을 때 기억할 점](#07)

## 01. 1,450만 줄짜리 정답지를 받았다면?

수학 선생님이 학생에게서 어려운 문제의 풀이를 받았다고 해 보겠습니다. 채점 기계에 넣어 보니 "정답"이 나옵니다. 그런데 풀이가 책 수천 권 분량이고, 단계마다 붙은 이름이 전부 'M00647' 같은 무작위 기호입니다. 답이 맞다는 것은 알겠는데, 학생이 어떤 생각으로 풀었는지는 아무도 설명할 수 없습니다.

이번 논란이 바로 이런 모습입니다. Alpöge가 MIT 수학자 Andrew Sutherland에게 보낸 증명은 15개 프로젝트, 10만 327개 파일 묶음(모듈), 1,457만 9,190줄의 Lean 코드였고, 컴퓨터 검사는 모두 통과했습니다. [Sutherland 검사 결과](https://math.mit.edu/~drew/alpoge-anon-claude/) 하지만 폴더와 파일, 정리의 이름은 무작위 문자열로 바뀌어 있었습니다. [OfficeChai 보도](https://officechai.com/ai/mit-mathematician-finds-62-unannounced-theorems-inside-levent-alpoges-claude-assisted-proofs/)

그리고 12월 16일, 코네티컷대(UConn) 수학자가 이 공개 방식을 "반과학적"이라고 비판하며 Alpöge와의 협업을 멈추자는 공개 서한을 올렸습니다. [공개 서한 원문](https://proofsandprompts.com/2026/12/16/condemn-alpoge-and-anthropics-anti-scientific-behavior/)

## 02. Lean은 무엇을 확인해 주고, 무엇은 못 하나

**Lean**은 수학 증명을 컴퓨터가 한 줄씩 검사할 수 있는 형태로 적는 프로그래밍 언어입니다. 이렇게 증명을 컴퓨터로 검사하는 일을 **형식 검증**이라고 부릅니다. 사람이 논문을 읽고 검토하면 몇 년이 걸리기도 하지만, Lean은 증명의 각 단계가 앞 단계에서 논리적으로 따라 나오는지를 기계적으로 확인합니다.

Sutherland는 두 회사의 증명을 여러 개의 독립된 검사 프로그램으로 따로 돌렸고, 증명이 Lean의 기본 공리 세 가지만 쓰는지도 확인했습니다. 몰래 "이건 참이라고 치자"는 가정을 끼워 넣지 않았다는 뜻입니다. [Sutherland 검사 결과](https://math.mit.edu/~drew/alpoge-anon-claude/) 그러면서도 그는 검사 페이지에 분명한 단서를 달았습니다. Lean이 확인한 것은 "적힌 명제를 증명했다"는 것까지이고, 그 명제가 수학자들이 뜻하는 내용과 같은지는 별개의 질문이라는 것입니다. [Sutherland 검사 결과](https://math.mit.edu/~drew/beal/)

| | Lean 검사가 확인해 주는 것 | Lean 검사가 확인해 주지 않는 것 |
|---|---|---|
| 논리 | 각 단계가 빠짐없이 맞게 이어진다 | 왜 그 길로 갔는지, 핵심 아이디어가 무엇인지 |
| 가정 | 숨은 가정 없이 기본 공리만 썼다 | 코드로 적은 명제가 원래 추측과 같은 뜻인지 |
| 결과 | "이 명제는 참이다" | 다른 수학자가 배우고 이어서 쓸 수 있는 설명 |
| 인정 | 컴퓨터 쪽 검증 완료 | 학술지 심사, 수학계의 수용, 상금 심사 |

## 03. Alpöge와 Claude의 열흘

Alpöge는 Anthropic에서 일하는 수학자입니다. 12월 7일 X(옛 트위터)에서, 아직 이름을 밝히지 않은 동료와 함께 Claude를 많이 활용해 abc 추측을 비롯한 여러 난제를 증명했다고 발표했습니다. abc 추측은 a + b = c를 만족하는 자연수들의 소인수 사이 관계에 대한 정수론의 유명한 미해결 문제입니다. 이때는 증명 없이, 정리의 내용만 적은 Lean 파일 41개를 공개했습니다. [Nacionale 보도](https://www.nacionale.com/en/articles/has-abc-conjecture-been-proved-levent-alpoge-claude-claim-lean-statements)

| 날짜 | 일어난 일 |
|---|---|
| 12월 7일 | Alpöge가 abc 추측, Vojta 추측 등 증명 주장. 증명 없이 명제 41개만 공개 [Nacionale 보도](https://www.nacionale.com/en/articles/has-abc-conjecture-been-proved-levent-alpoge-claude-claim-lean-statements) |
| 12월 12일 | 증명 파일이 Sutherland 쪽에 도착 [Sutherland 검사 결과](https://math.mit.edu/~drew/alpoge-anon-claude/) |
| 12월 14일 | Sutherland가 41개 명제 모두 검사 통과라고 보고 [OfficeChai 보도](https://officechai.com/ai/hundreds-of-mathematicians-back-letter-condemning-anthropics-levent-alpoge-and-calling-for-his-boycott/) |
| 12월 16일 | 코드 안에서 발표하지 않은 정리 62개를 더 찾았다고 공개. 같은 날 공개 서한 게시 [Sutherland 검사 결과](https://math.mit.edu/~drew/alpoge-anon-claude/further/index.html) [공개 서한 원문](https://proofsandprompts.com/2026/12/16/condemn-alpoge-and-anthropics-anti-scientific-behavior/) |

추가로 나온 62개는 Alpöge 쪽이 결과로 발표하지 않은 정리입니다. Sutherland는 이 가운데 따로 떼어 명제를 적을 수 있는 60개를 8가지 방식으로 검사했고 480번 모두 통과했습니다. 목록에는 abc 추측을 그대로 적은 정리도 있는데, 다른 증명 파일 어디에서도 불러 쓰지 않는 파일에 들어 있었습니다. [Sutherland 검사 결과](https://math.mit.edu/~drew/alpoge-anon-claude/further/index.html) 다만 정리마다 붙은 이름과 설명은 Sutherland 쪽이 코드를 읽고 붙인 것이라, 이름이 내용과 꼭 맞는지는 아직 확인되지 않았습니다. [OfficeChai 보도](https://officechai.com/ai/mit-mathematician-finds-62-unannounced-theorems-inside-levent-alpoges-claude-assisted-proofs/)

## 04. 수학자들이 문제 삼은 것

공개 서한을 쓴 사람은 UConn의 Álvaro Lozano-Robledo 교수입니다. 서한의 주장은 세 갈래입니다. 이름을 무작위로 바꿔 사람이 읽기 어렵게 만들었고, 사람이 읽을 수 있는 증명이나 개념 설명이 함께 나오지 않았으며, 앞선 연구자의 기여를 일부 빠뜨렸다는 것입니다. [공개 서한 원문](https://proofsandprompts.com/2026/12/16/condemn-alpoge-and-anthropics-anti-scientific-behavior/)

서한은 수학자들에게 Alpöge와 협업하지 말 것을, Lean 사용자 모임에는 이 코드를 처리하지 말 것을, Anthropic에는 왜 이런 행동을 허용하는지 설명할 것을 요구했습니다. 작성자는 OpenAI를 편드는 것이 아니며 두 회사를 모두 비판해 왔다고 덧붙였습니다. [공개 서한 원문](https://proofsandprompts.com/2026/12/16/condemn-alpoge-and-anthropics-anti-scientific-behavior/) Business Insider는 서한 게시 다음 날 오후까지 약 200명이 서명했다고 보도했습니다. [OfficeChai 보도](https://officechai.com/ai/hundreds-of-mathematicians-back-letter-condemning-anthropics-levent-alpoge-and-calling-for-his-boycott/)

Alpöge는 12월 14일 X에서, 이름을 프로그램으로 일괄 바꾼 것은 가능한 한 빨리 외부에 내놓기 위해서였다는 취지로 답했습니다. Anthropic과 Alpöge는 서한에 대한 언론의 논평 요청에 응하지 않았습니다. [OfficeChai 보도](https://officechai.com/ai/hundreds-of-mathematicians-back-letter-condemning-anthropics-levent-alpoge-and-calling-for-his-boycott/)

## 05. OpenAI의 Beal 추측 증명과 100만 달러 상금

**Beal 추측**은 1993년 미국 은행가 Andrew Beal이 내놓은 문제입니다. 세 자연수를 각각 2보다 큰 지수로 거듭제곱했을 때 A^x + B^y = C^z가 성립하면, A, B, C가 반드시 공통 소인수를 가진다는 내용입니다. 예를 들어 3³ + 6³ = 3⁵에서 세 수는 모두 3으로 나뉩니다. 이 추측이 맞으면 페르마의 마지막 정리도 따라 나옵니다. [The Neuron 보도](https://www.theneuron.ai/news/openai-beal-conjecture-million-dollar-math-problem/)

OpenAI는 12월 14일자 논문으로 이 추측의 증명을 공개 저장소에 올렸습니다. 이름을 밝히지 않은 사내 모델이 만든 결과이고, OpenAI는 저장소의 글들을 다듬은 논문이 아니라 "날것의 연구 자료"로 봐 달라고 적었습니다. [OpenAI 공개 저장소](https://github.com/openai/math) 함께 낸 Lean 증명은 약 17만 6천 줄, 925개 모듈 규모이며, 12월 15일 Sutherland의 검사를 모두 통과했습니다. 같은 코드에서 페르마의 마지막 정리도 증명됩니다. [Sutherland 검사 결과](https://math.mit.edu/~drew/beal/)

여기에도 단서가 있습니다. OpenAI의 설명 문서에 따르면 Lean 증명은 논문과 다른 논리로 결론에 이릅니다. 그래서 논문에 적힌 사람용 증명은 수학자들이 따로 검토해야 합니다. [Sutherland 검사 결과](https://math.mit.edu/~drew/beal/) 상금 절차도 남아 있습니다. 미국수학회(AMS)가 관리하는 100만 달러 Beal 상금은 심사를 거치는 수학 학술지에 실린 증명을 대상으로 위원회가 수상을 추천합니다. [AMS 상금 안내](https://ams.org/beal-prize) The Neuron은 게재 뒤 최소 2년의 검토 기간이 있다고 정리했습니다. [The Neuron 보도](https://www.theneuron.ai/news/openai-beal-conjecture-million-dollar-math-problem/)

## 06. 두 사례를 나란히 놓고 보기

| | Alpöge·Claude | OpenAI |
|---|---|---|
| 대표 결과 | abc 추측, Vojta 추측 등 41개 + 추가 62개 | Beal 추측 (페르마의 마지막 정리 포함) |
| 누가 만들었나 | Alpöge, 익명의 동료, Claude | 이름을 밝히지 않은 사내 모델 |
| Lean 코드 규모 | 약 1,458만 줄, 10만 327개 모듈 | 약 17만 6천 줄, 925개 모듈 |
| 컴퓨터 검사 | 41개 모두 통과, 추가 60개 480회 모두 통과 | 모두 통과 |
| 사람이 읽을 증명 | 공개되지 않음 | 논문 공개, 다만 Lean 증명과 논리가 다름 |
| 학술지 심사 | 없음 | 없음 |
| 회사 입장 | 논평 없음 | "날것의 연구 자료", 공로와 선후는 수학계 판단에 맡긴다 |

출처: [Sutherland 검사 결과(Alpöge)](https://math.mit.edu/~drew/alpoge-anon-claude/) [Sutherland 검사 결과(Beal)](https://math.mit.edu/~drew/beal/) [OpenAI 공개 저장소](https://github.com/openai/math) [OfficeChai 보도](https://officechai.com/ai/hundreds-of-mathematicians-back-letter-condemning-anthropics-levent-alpoge-and-calling-for-his-boycott/)

두 회사는 같은 난제를 두고 경쟁하고 있기도 합니다. OpenAI는 12월 12일 abc 추측과 확장 리만 가설 등을 다룬 원고 12편을 먼저 저장소에 올렸고, 기록에 Alpöge의 발표를 적으며 자신들이 처음이라고 주장하지 않는다고 밝혔습니다. [Let's Data Science 정리](https://letsdatascience.com/blog/openai-claims-abc-extended-riemann-proofs-lean-checks-pass) 수학계의 불만은 이번이 처음도 아닙니다. 9월에는 필즈상 수상자 25명이 AI 회사들의 목표와 수학계의 목표가 크게 어긋나 있다는 선언을 냈고, 며칠 만에 연구자 7,400명 이상이 지지했습니다. [Quanta 보도](https://www.quantamagazine.org/updates/transformation/fields-medalists-denounce-ai-companies/)

## 07. 이 소식을 읽을 때 기억할 점

첫째, "Lean 검사 통과"는 강한 증거이지만 "난제가 풀렸다"는 수학계의 인정과는 다릅니다. 이번 검사를 한 Sutherland 스스로 명제의 뜻이 맞는지는 따로 따져야 한다고 적었습니다. [Sutherland 검사 결과](https://math.mit.edu/~drew/beal/) 둘째, 두 사례 모두 회사나 회사 소속 연구자가 낸 결과이고, 외부 검증은 컴퓨터 검사까지만 이뤄졌습니다. 사람이 수학 내용을 검토한 결과는 아직 없습니다. 셋째, 서명 수 약 200명은 Business Insider의 집계를 다른 매체가 옮긴 숫자이며, 서명 페이지에서 직접 세어 보지는 못했습니다.

더 알아보고 싶다면 Sutherland의 검사 페이지가 가장 자세합니다. 검사 방법과 결과, 실패했다가 다시 돌린 기록까지 공개되어 있습니다. [Sutherland 검사 결과](https://math.mit.edu/~drew/alpoge-anon-claude/) OpenAI의 원고와 Lean 코드는 공개 저장소에서 누구나 볼 수 있습니다. [OpenAI 공개 저장소](https://github.com/openai/math)

마지막으로 질문 하나를 남깁니다. 컴퓨터는 맞다고 하지만 아무도 이해하지 못하는 증명이 있다면, 우리는 그 문제가 풀렸다고 말해야 할까요?
