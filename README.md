# study-links

공부하면서 만난 좋은 자료들을 분야별로 모아두는 곳입니다.
처음 보는 사람도 "이게 뭐고, 누구에게 맞는지" 알 수 있도록 링크마다 설명을 달아 둡니다.

## 어디서 시작할까? (추천 읽기 순서)

> **처음이라면, 딱 두 개만.**
> 멍거의 강연 **[Worldly Wisdom](https://fs.blog/great-talks/a-lesson-on-worldly-wisdom/)**을 먼저 읽고, 그다음 **[The Evolution of Trust](https://ncase.me/trust/)**를 해 보세요.
> 둘 다 짧은데, **"격자 사고"와 "다른 분야의 모형을 쓴다"는 게 어떤 느낌인지** 바로 와닿을 거예요.
> 강연이 "왜 여러 분야를 알아야 하는가"를 말로 들려준다면, 게임은 게임이론이라는 남의 분야 모형으로 "신뢰는 왜 생기고 왜 무너지는가"를 직접 겪게 해 줍니다. 말로 듣고, 손으로 느끼는 순서입니다.

그 두 개가 마음에 들었다면, 아래에서 목적에 맞는 길 하나를 골라 이어 가 보세요. 각 단계는 짧은 것 위주라 하루 한두 개씩 진행할 수 있습니다.

### 길 A. 여러 분야의 핵심을 엮고 싶다면: [다학문 격자](#다학문-격자-찰리-멍거)

1. **[멍거 강연 "A Lesson on Elementary, Worldly Wisdom"](https://fs.blog/great-talks/a-lesson-on-worldly-wisdom/)**: 왜 여러 분야를 알아야 하는지, 전체 지도를 먼저 봅니다.
2. **[The Evolution of Trust](https://ncase.me/trust/)**: 30분 동안 직접 플레이하면서 "다른 분야의 모형(게임이론)으로 세상을 본다"는 게 어떤 느낌인지 체험합니다.
3. **[멍거 강연 "The Psychology of Human Misjudgment"](https://fs.blog/great-talks/psychology-human-misjudgment/)**: 내 판단이 어디서 틀리는지부터 압니다. 이후 모든 자료를 읽을 때 쓰는 렌즈가 됩니다.
4. **[바스티아 "What Is Seen and What Is Not Seen"](https://oll.libertyfund.org/page/wswns)**: "그리고 그다음엔?"이라고 묻는 2차 효과 사고를 익힙니다.
5. **[파인만의 챌린저호 보고서 부록 F](https://www.nasa.gov/history/rogersrep/v2appf.htm)**: 안전마진이 무너지는 과정을 실제 사고로 봅니다.
6. **[메도즈 "Dancing with Systems"](https://donellameadows.org/archives/dancing-with-systems/)**: 앞의 모형들이 한 시스템 안에서 어떻게 얽히는지 봅니다.
7. 여기까지 왔다면 [다학문 격자](#다학문-격자-찰리-멍거) 섹션에서 끌리는 분야의 🟡 자료로 들어갑니다.

### 길 B. 증명과 형식 검증을 배우고 싶다면: [증명 보조기](#증명-보조기--형식-검증)

1. **[Lean Game Server](https://adam.math.hhu.de/)의 Natural Number Game**: 설치 없이 브라우저에서 첫 증명을 해 봅니다.
2. **[Lean 공식 사이트](https://lean-lang.org/)**: 설치하고 공식 입문 자료로 넘어갑니다.
3. **[Software Foundations](https://softwarefoundations.cis.upenn.edu/) 1권**: 논리에서 타입 시스템까지 손으로 증명하며 나아갑니다(Rocq 사용).
4. 함께 읽기: **[Napkin](https://web.evanchen.cc/napkin.html)**으로 증명할 "수학"의 큰 그림을 잡습니다.

## 난이도 표시

각 분야 안에서는 **쉬운 것부터 어려운 순서**로 정렬합니다.

| 표시 | 뜻 |
|---|---|
| 🟢 입문 | 사전 지식 없이 시작할 수 있음 |
| 🟡 중급 | 기초(프로그래밍 경험, 증명 읽기 경험 등)가 있으면 수월함 |
| 🔴 고급 | 해당 분야를 어느 정도 공부한 사람 대상 |

## 목차

- [증명 보조기 · 형식 검증](#증명-보조기--형식-검증)
- [수학](#수학)
- [다학문 격자 (찰리 멍거)](#다학문-격자-찰리-멍거)

---

## 증명 보조기 · 형식 검증

> **증명 보조기(proof assistant)란?** 수학 증명이나 프로그램의 성질을 코드처럼 작성하면, 컴퓨터가 논리적으로 빈틈이 없는지 한 줄 한 줄 검사해 주는 도구입니다. "이 증명이 맞다"를 사람의 눈이 아니라 기계가 확인해 준다는 점이 핵심입니다.

### 🟢 Lean 공식 사이트
- 링크: https://lean-lang.org/
- **무엇인가:** Lean은 프로그래밍 언어이면서 동시에 증명 보조기입니다. 일반 프로그램도 짤 수 있고, 수학 정리를 증명해서 컴퓨터로 검증할 수도 있습니다. 현재 버전은 Lean 4입니다.
- **왜 볼 만한가:** 수학자 커뮤니티가 만든 거대한 수학 라이브러리(Mathlib)가 있어서, 최근 수학 형식화의 중심 도구가 되었습니다. 아래의 리만 가설 증명 검증도 Lean으로 이뤄졌습니다.
- **어떻게 시작하나:** 설치 없이 맛보고 싶다면 바로 아래 **Lean Game Server**부터 해보는 것을 추천합니다. 본격적으로 쓰려면 사이트의 학습(Learn) 메뉴에서 설치 방법과 입문 자료를 볼 수 있습니다.

### 🟢 Lean Game Server
- 링크: https://adam.math.hhu.de/
- **무엇인가:** 독일 뒤셀도르프 하인리히 하이네 대학교에서 운영하는 사이트로, Lean으로 증명하는 법을 **게임처럼 단계별 레벨을 깨면서** 배울 수 있습니다. 설치 없이 웹 브라우저에서 바로 시작할 수 있습니다.
- **어떤 게임이 있나:** 대표작인 **Natural Number Game**(0과 "다음 수"만으로 자연수를 만들고 덧셈·곱셈의 성질을 직접 증명), 논리 게임, 집합론 게임, 선형대수 게임, 실해석 게임, 정수론 게임, 기사와 거짓말쟁이 퍼즐(Knights and Knaves) 등이 있습니다.
- **누구에게:** Lean을 처음 접하는 모든 사람. 특히 Natural Number Game은 고등학교 수준의 수학만 알아도 시작할 수 있어 Lean 입문의 정석 코스로 꼽힙니다.
- **추천 순서:** Natural Number Game → 관심 있는 분야 게임 → Lean 공식 사이트의 입문 자료.
- **소스:** 게임 서버 코드는 https://github.com/leanprover-community/lean4game 에 공개되어 있어, 직접 게임을 만들어 올리거나 자기 컴퓨터에서 돌릴 수도 있습니다.

### 🟡 Software Foundations
- 링크: https://softwarefoundations.cis.upenn.edu/
- **무엇인가:** 미국 펜실베이니아 대학교에서 시작된 무료 온라인 교재 시리즈입니다. 책 전체가 증명 보조기에서 직접 실행하며 읽는 "증명 스크립트" 형태라, 읽으면서 바로 손으로 증명을 해보게 됩니다.
- **무엇을 배우나:** 1권 *Logical Foundations*에서 논리식과 간단한 증명(예: 덧셈의 결합법칙)부터 시작해, 2권 *Programming Language Foundations*에서 타입 시스템과 프로그래밍 언어 이론으로 나아갑니다. 이후 권들은 검증된 알고리즘, C 프로그램 검증, 보안 등을 다룹니다.
- **참고:** 이 시리즈는 Lean이 아니라 **Rocq**(예전 이름 Coq)라는 다른 증명 보조기를 사용합니다. 개념은 Lean과 많이 통하므로 함께 공부하기 좋습니다.
- **누구에게:** 프로그래밍 경험이 있다면 수학 배경이 많지 않아도 1권부터 따라갈 수 있습니다.

### 🔴 RH-Alpoge-Reconstruction (리만 가설 증명의 사람이 읽을 수 있는 재구성)
- 링크: https://github.com/jimjamzola/RH-Alpoge-Reconstruction
- **배경:** 리만 가설은 소수(2, 3, 5, 7, …)가 어떻게 분포하는지와 깊이 연결된 수학 난제로, 160년 넘게 풀리지 않아 밀레니엄 문제 중 하나로 꼽혀 왔습니다. 2026년 11월 20일 수학자 Levent Alpöge가 Claude(Anthropic)와 함께 찾은 증명을 Lean 라이브러리 형태로 공개했고, 다음 날 Lean FRO와 Mathlib 측이 Lean 검증 결과 명제와 증명이 올바르다는 공동 성명을 냈습니다.
- **이 레포는 무엇인가:** 그 증명은 기계 검증용 Lean 코드라 사람이 그대로 읽기 어렵습니다. 이 레포는 제3자(Jimmie Adriazola)가 그 증명을 일반적인 수학 언어로 풀어 쓴 66쪽 분량의 원고입니다. 원 증명의 발견이 아니라 "재구성"이라고 스스로 밝히고 있습니다.
- **상태:** 진행 중인 작업입니다. README 기준으로 전체 구조는 재구성했지만 일부 세부 증명은 아직 검토 중이며, 저자도 모든 부분의 정확성을 보장하지 않는다고 적고 있습니다.
- **누구에게:** 해석적 정수론을 공부한 사람 대상의 고급 자료입니다. 입문자라면 "증명이 사람과 기계 사이를 어떻게 오가는지" 구경하는 용도로 README만 읽어봐도 흥미롭습니다.

---

## 수학

### 🟡 An Infinitely Large Napkin (Evan Chen)
- 무료 사이트(PDF 다운로드): https://web.evanchen.cc/napkin.html
- 원본 소스(GitHub): https://github.com/vEnhance/napkin
- **무엇인가:** 수학자 Evan Chen이 쓴 무료 책으로, 대학 학부부터 대학원 1년차 수준의 "고등 수학"을 한눈에 훑어보게 해주는 입문서입니다. 교과서보다는 가볍고, 대중 수학책보다는 정확합니다.
- **무엇을 배우나:** 추상대수, 선형대수, 위상수학, 복소해석, 측도론, 대수적 정수론, 대수기하, 범주론, 집합론, 양자 알고리즘 등 20개가 넘는 분야를 다룹니다. 각 분야가 "왜 흥미로운지"를 먼저 보여주는 데 초점을 둡니다.
- **누구에게:** 수학 증명을 읽어본 경험이 있으면 좋습니다(책도 이를 전제합니다). 고등학교 수학 경시 경험이 있거나 학부 수학을 막 시작한 사람이 큰 그림을 잡기에 특히 좋습니다.
- **참고:** 일부 장은 아직 작성 중이며, 오타나 수정 사항은 GitHub 이슈/PR로 받고 있습니다.

---

## 다학문 격자 (찰리 멍거)

> **이 섹션은 무엇인가?** 찰리 멍거(Charlie Munger, 1924–2023)는 워런 버핏과 함께 버크셔 해서웨이를 이끈 투자자입니다. 그는 "한두 분야의 지식만으로는 세상을 제대로 판단할 수 없다"며, 여러 분야의 **핵심 개념(big ideas)** 을 머릿속에 격자처럼 엮어 두라고 했습니다. 그가 말한 "정신 모형의 격자(latticework of mental models)"입니다.
> 여기에는 각 분야의 정수를 **무료로** 배울 수 있는 자료를 모았습니다. 분야마다 **멍거가 그 분야에서 가져간 핵심 모형**을 먼저 적고, 쉬운 자료부터 순서대로 놓았습니다. 각 항목의 "이어서 보기" 링크를 따라가면 한 단계 더 깊이 들어갈 수 있습니다.

### 0. 틀 자체: 멍거 원전

**핵심 모형:** 여러 분야의 모형을 함께 쓰기, 체크리스트로 생각하기, 거꾸로 생각하기(inversion), 인간 오판의 심리.

#### 🟢 강연 "A Lesson on Elementary, Worldly Wisdom" (1994)
- 링크: [Farnam Street 전문](https://fs.blog/great-talks/a-lesson-on-worldly-wisdom/)
- **무엇인가:** 멍거가 USC 경영대학원에서 한 강연으로, "격자 모형"이라는 아이디어가 처음 체계적으로 등장합니다. 왜 여러 분야를 알아야 하는지, 어떤 분야의 어떤 모형이 쓸모 있는지를 직접 설명합니다.
- **누구에게:** 다학문 공부를 시작하는 모든 사람. 이 섹션의 출발점입니다.

#### 🟢 강연 "The Psychology of Human Misjudgment" (1995)
- 링크: [Farnam Street 전문](https://fs.blog/great-talks/psychology-human-misjudgment/)
- **무엇인가:** 사람이 판단을 그르치는 심리적 경향 24~25가지(보상 성향, 일관성 편향, 사회적 증거, 박탈 과잉 반응 등)를 멍거가 정리한 강연입니다. 멍거 사고법의 심리학 부분 전체가 여기에 있습니다.
- **누구에게:** 심리학 분야의 "한 편만 읽는다면" 자료. 로버트 치알디니 『설득의 심리학』과 짝입니다.

#### 🟡 『Poor Charlie's Almanack』 웹판
- 링크: [Stripe Press 웹판(무료)](https://stripe.press/poor-charlies-almanack/book)
- **무엇인가:** 멍거의 강연 11편과 생애를 담은 책으로, Stripe Press가 웹에서 전문을 무료로 볼 수 있게 공개했습니다. 위 두 강연도 Talk Two와 Talk Eleven으로 들어 있습니다(한국어판: 『가난한 찰리의 연감』, 김영사).
- **이어서 보기:** [Farnam Street의 멍거 자료 모음](https://fs.blog/charlie-munger/)

### 1. 수학 · 확률

**핵심 모형:** 복리, 순열과 조합, 페르마·파스칼의 확률, 기댓값, 베이즈식 갱신.

#### 🟢 3Blue1Brown "Essence of Calculus"
- 링크: [1장 The Essence of Calculus](https://3blue1brown.com/lessons/essence-of-calculus)
- **무엇인가:** 수학 유튜버 Grant Sanderson의 애니메이션 강의 시리즈입니다. 미분과 적분을 공식이 아니라 그림으로 "왜 그렇게 되는지"부터 보여줍니다.
- **누구에게:** 고등학교 수학을 잊었거나 수식이 낯선 사람.
- **이어서 보기:** [선형대수 시리즈 (Essence of Linear Algebra)](https://3blue1brown.com/topics/linear-algebra)

#### 🟢 Seeing Theory (브라운 대학교)
- 링크: [seeing-theory.brown.edu](https://seeing-theory.brown.edu/)
- **무엇인가:** 확률과 통계의 기본 개념(확률 분포, 베이즈 추론, 회귀 등)을 눌러 보고 움직여 보는 인터랙티브 시각화로 설명하는 사이트입니다. 현재는 보관용으로 유지되지만 그대로 쓸 수 있습니다.
- **누구에게:** 확률을 "감"으로 먼저 잡고 싶은 사람.

#### 🟡 Blitzstein & Hwang 『Introduction to Probability』 + 하버드 Stat 110
- 링크: [교재 무료 PDF](https://probabilitybook.net/) · [Stat 110 강의 사이트](https://stat110.hsites.harvard.edu/)
- **무엇인가:** 하버드의 유명한 확률론 강의 Stat 110의 교재와 강의입니다. 저자들이 교재를 무료로 공개했고, 강의 영상과 연습문제·풀이도 사이트에 있습니다. 조건부확률과 베이즈를 문제를 풀며 제대로 다집니다.
- **누구에게:** 기초 미적분을 알고, 확률을 손으로 다지고 싶은 사람.
- **이어서 보기:** [Stat 110 강의 영상 목록](https://stat110.hsites.harvard.edu/youtube)

### 2. 물리학

**핵심 모형:** 평형, 임계질량, 보존 법칙, 되먹임으로 생기는 급격한 변화.

#### 🟡 『파인만 물리학 강의』 웹판
- 링크: [feynmanlectures.caltech.edu](https://www.feynmanlectures.caltech.edu/)
- **무엇인가:** 물리학자 리처드 파인만이 칼텍 신입생에게 한 전설적인 강의로, 칼텍이 세 권 전체를 웹에서 무료로 공개했습니다. 1권 1장 "운동하는 원자"는 물리학 전체를 한 문장으로 압축하는 데서 시작합니다.
- **누구에게:** 1권 앞부분은 고등학교 물리만으로도 읽을 수 있습니다. 뒤로 갈수록 미적분이 필요합니다.

### 3. 공학

**핵심 모형:** 안전마진, 이중화(백업 시스템), 한계점(breakpoint)을 넘으면 무너지는 구조.

#### 🟢 파인만 "챌린저호 신뢰성에 관한 개인적 관찰" (보고서 부록 F)
- 링크: [NASA 원문](https://www.nasa.gov/history/rogersrep/v2appf.htm)
- **무엇인가:** 1986년 우주왕복선 챌린저호 폭발 사고 조사위원회에서 파인만이 따로 쓴 부록입니다. 같은 우주선의 위험을 엔지니어와 관리자가 1000배 가까이 다르게 보고 있었다는 사실을 밝히며, 안전마진이 어떻게 조금씩 깎여 나가는지 보여줍니다. 마지막 문장 "자연은 속일 수 없다"가 유명합니다.
- **누구에게:** 누구나. 10쪽 남짓입니다.
- **이어서 보기:** [대통령 조사위원회 보고서 전체 (PDF)](https://archive.org/download/reporttopreside00unit/reporttopreside00unit.pdf)

### 4. 시스템 사고

**핵심 모형:** 되먹임 고리, 저량과 유량, 지연, 레버리지 포인트.

#### 🟢 Donella Meadows "Dancing with Systems"
- 링크: [Donella Meadows Project 원문](https://donellameadows.org/archives/dancing-with-systems/)
- **무엇인가:** 『Thinking in Systems』(한국어판 『ESG와 세상을 읽는 시스템 법칙』)의 저자가 "시스템과 함께 살아가는 법"을 짧은 원칙들로 정리한 에세이입니다.
- **누구에게:** 시스템 사고가 처음인 사람.

#### 🟡 Donella Meadows "Leverage Points: Places to Intervene in a System"
- 링크: [Donella Meadows Project 원문](https://donellameadows.org/archives/leverage-points-places-to-intervene-in-a-system/)
- **무엇인가:** 시스템을 바꾸려 할 때 손댈 수 있는 지점 12가지를 효과가 약한 것부터 강한 것 순으로 정리한 에세이입니다. 숫자(세금, 보조금)를 바꾸는 것보다 규칙, 목표, 패러다임을 바꾸는 것이 훨씬 강하다는 주장이 핵심입니다.
- **누구에게:** 위 에세이를 읽은 뒤. 조직이나 정책을 다루는 사람에게 특히 유용합니다.

### 5. 경제학

**핵심 모형:** 인센티브, 기회비용, 2차 효과, 규모의 경제, 비교우위.

#### 🟢 Frédéric Bastiat "What Is Seen and What Is Not Seen" (1850)
- 링크: [Online Library of Liberty](https://oll.libertyfund.org/page/wswns)
- **무엇인가:** 깨진 유리창 이야기로 유명한 짧은 에세이입니다. 어떤 정책의 눈에 보이는 효과만 보지 말고, 그 때문에 일어나지 않은 일(보이지 않는 효과)까지 보라고 합니다. 멍거가 강조한 "그리고 그다음엔?"이라는 질문의 원조입니다.
- **누구에게:** 경제학을 처음 접하는 사람.

#### 🟢 Henry Hazlitt 『Economics in One Lesson』
- 링크: [Mises Institute 무료 배포](https://mises.org/library/book/economics-one-lesson)
- **무엇인가:** 바스티아의 아이디어를 책 한 권으로 넓힌 고전입니다. "한 가지 교훈"은 정책의 효과를 한 집단이 아닌 모든 집단에, 단기가 아닌 장기로 보라는 것입니다.
- **참고:** 특정 학파(자유시장주의)의 관점이 강한 책이라 아래 CORE와 함께 보면 균형이 맞습니다.

#### 🟡 CORE Econ 『The Economy』
- 링크: [CORE Econ 교재(무료)](https://books.core-econ.org/the-economy/en)
- **무엇인가:** 세계 여러 대학의 경제학자들이 함께 만든 무료 입문 교과서입니다. 실제 데이터와 역사적 사례로 시작해 인센티브, 시장, 불평등, 경기 변동까지 다룹니다.
- **누구에게:** 경제학을 교과서 수준으로 한 번 정리하고 싶은 사람.

### 6. 회계 · 투자

**핵심 모형:** 안전마진, 능력의 범위(circle of competence), 내재가치, 기회비용으로서의 자본.

#### 🟢 버크셔 해서웨이 "주주를 위한 소유주 매뉴얼"
- 링크: [Owner's Manual](https://berkshirehathaway.com/1996ar/manual.html)
- **무엇인가:** 버핏과 멍거가 회사를 어떤 원칙으로 운영하는지 주주에게 설명한 짧은 문서입니다. 두 사람의 사고방식이 가장 압축적으로 담겨 있습니다.
- **누구에게:** 투자나 경영에 관심 있는 누구나.

#### 🟡 버크셔 해서웨이 주주서한
- 링크: [1977년 서한](https://berkshirehathaway.com/letters/1977.html) (같은 사이트에서 이후 연도 서한을 모두 볼 수 있음)
- **무엇인가:** 버핏이 매년 주주에게 쓴 편지입니다. 회계 숫자를 어떻게 읽어야 하는지, 좋은 사업이란 무엇인지, 실수에서 무엇을 배웠는지를 실제 사례로 설명합니다. 멍거식 사고를 실전에 적용한 기록의 원본입니다.
- **누구에게:** 재무제표 기초 용어를 알면 수월합니다. 오래된 해부터 차례로 읽는 사람이 많습니다.

### 7. 게임이론

**핵심 모형:** 죄수의 딜레마, 반복 게임과 신뢰, 신뢰할 수 있는 약속, 내시균형.

#### 🟢 Nicky Case "The Evolution of Trust"
- 링크: [ncase.me/trust](https://ncase.me/trust/)
- **무엇인가:** 반복되는 죄수의 딜레마를 직접 플레이하며 "왜 신뢰가 생기고 무너지는지"를 배우는 30분짜리 인터랙티브 게임입니다.
- **누구에게:** 누구나. 게임이론을 처음 접할 때 가장 좋은 입구입니다.

#### 🟡 예일 대학교 ECON 159 "Game Theory" (Ben Polak)
- 링크: [Open Yale Courses 강의 페이지](https://oyc.yale.edu/node/668)
- **무엇인가:** 예일대 경제학 교수 Ben Polak의 학부 게임이론 강의로, 영상 24강과 강의 노트가 모두 무료입니다. 교실에서 학생들과 직접 게임을 해 보며 개념을 이끌어 내는 방식이 특징입니다.
- **누구에게:** 위 게임으로 감을 잡은 뒤 체계적으로 배우고 싶은 사람.

### 8. 역사 · 인물

**핵심 모형:** 전기를 통해 다른 사람의 경험을 빌려 오기, 평생 학습하는 습관.

#### 🟢 『프랭클린 자서전』
- 링크: [Project Gutenberg](https://www.gutenberg.org/ebooks/148)
- **무엇인가:** 멍거가 가장 존경한 인물인 벤저민 프랭클린이 직접 쓴 자서전입니다. 『Poor Charlie's Almanack』라는 제목도 프랭클린의 『Poor Richard's Almanack』에서 따왔습니다. 스스로 덕목 13가지를 정해 매일 점검한 습관 이야기가 유명합니다.
- **누구에게:** 누구나. 저작권이 끝난 고전이라 무료입니다.

### 9. 과학적 사고 · 인식론

**핵심 모형:** 자기 자신을 속이지 않기, 반증 가능성, 확증 편향 경계.

#### 🟢 Richard Feynman "Cargo Cult Science" (1974)
- 링크: [칼텍 원문](https://calteches.library.caltech.edu/51/2/CargoCult.htm)
- **무엇인가:** 파인만이 칼텍 졸업식에서 한 연설입니다. 겉모습만 과학을 흉내 내는 것과 진짜 과학의 차이를 이야기하며, "첫 번째 원칙은 자신을 속이지 않는 것이고, 가장 속이기 쉬운 사람은 바로 자신"이라는 말을 남겼습니다.
- **누구에게:** 누구나. 멍거의 "오판의 심리학"과 함께 읽으면 좋습니다.

> **빈자리 메모:** 화학은 아직 "정수만 담은 무료 자료"를 찾지 못했습니다. 멍거가 화학에서 가져간 모형은 주로 자가촉매(autocatalysis)와 임계질량 정도라, 지금은 물리와 시스템 사고 자료로 대신합니다. 좋은 자료를 찾으면 추가합니다.

---

## 추가 규칙

- 새 링크는 해당 분야 안에서 난이도 순서에 맞는 위치에 넣습니다.
- 항목마다 **무엇인가 / 누구에게** 정도는 꼭 적습니다.
- 분야가 커지면 `fields/` 폴더 아래 분야별 파일로 나누고, 이 README는 목차 역할만 하게 바꿉니다.
