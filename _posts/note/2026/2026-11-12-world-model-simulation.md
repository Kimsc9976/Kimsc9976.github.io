---
layout: post
title: World Model - 생성형 시뮬레이터는 테스트 환경이 될 수 있을까
category: note
date: 2026-11-12
---

* TOC
{:toc}

---

## 1. 만드는 시뮬레이터, 생성하는 시뮬레이터

지금까지 시뮬레이터 얘기를 몇 번 했다. <br>
[시뮬레이터를 고르는 기준](/log/note/2026/05/07/simulator-selection/), [시뮬레이터 결과를 믿을 수 있는 조건](/log/qa/2026/09/24/simulator-credibility/).

거기서 말한 시뮬레이터는 전부 **사람이 만드는** 시뮬레이터다. <br>
지도를 넣고, 건물을 세우고, 보행자를 배치하고, 물리 엔진이 움직인다.

올해 자율주행 업계에서 자주 들린 건 다른 방식이다. <br>
**World Model**. 실제 주행 데이터를 학습한 생성형 모델이, 장면 자체를 **생성**한다.

> "눈 내린 금문교를 달리는 장면을 만들어줘"

같은 요청으로 카메라 영상과 라이다 데이터까지 만들어내는 식이다.

QA 입장에서는 반가우면서도 질문이 많이 생긴다. <br>
이 글은 올해 나온 것들을 정리하고, **테스트 환경으로 쓸 때 걸리는 점**을 적어본 것이다.

---

## 2. 올해 눈에 띈 것들

### 2.1 Waymo World Model

2월에 Waymo가 공개했다. Google DeepMind의 **Genie 3** 위에 만들었다고 한다.

- 세 가지로 제어한다: **주행 행동, 장면 배치, 언어(텍스트)**  
- 일반 카메라로 찍은 영상을 넣으면, Waymo 차량의 **다중 카메라 영상과 라이다 포인트 클라우드**로 바꿔준다  
- 실제 차량이 거의 겪어보지 못한 상황(극한 날씨, 자연재해, 드문 위험 상황)을 만드는 데 쓴다  

핵심은 마지막 줄이다. <br>
수억 마일을 달려도 잘 안 나오는 상황을, 기다리지 않고 만들어서 시험하겠다는 거다.

### 2.2 Wayve GAIA-3

영국 Wayve가 2025년 12월에 공개한 생성형 world model이다. <br>
파라미터 150억 개, 이전 버전(GAIA-2)보다 10배 많은 데이터로 학습했다고 한다.

Wayve가 내세운 용도가 꽤 QA스럽다.

- **안전 위험 시나리오 생성** — 위험한 what-if 상황을 오프라인에서 만들어 시험  
- **차량이 바뀌어도 같은 평가** — 센서 배치가 다른 차량에서도 같은 기준으로 평가  
- **시각 조건 통제** — 조명, 날씨 같은 조건만 바꿔가며 강건성 시험  

Wayve는 GAIA-3 기반 시뮬레이션 결과가 실제 주행 결과와 더 잘 맞는다는 자체 연구 결과를 냈다. <br>
다만 회사 발표라서, 워릭대와 함께 **생성형 world model을 안전 평가에 써도 되는지 검증하는 프로젝트(DriveSafeSim)**를 따로 진행하고 있다는 점이 더 눈에 들어왔다.

### 2.3 NVIDIA Cosmos

NVIDIA는 **Cosmos**라는 world foundation model 계열을 오픈 모델 라이선스로 공개하고 있다.

- **Cosmos Predict** — 장면이 앞으로 어떻게 진행될지 영상으로 생성 (2.5 기준 최대 30초)  
- **Cosmos Transfer** — 시뮬레이터 출력 같은 입력을 받아 조명·날씨·환경을 다양하게 바꿔준다  

NVIDIA 발표에 따르면 CARLA도 Cosmos Transfer를 붙일 계획이다. <br>
기존 시뮬레이터를 버리는 게 아니라, **기존 시뮬레이터 출력에 현실감과 다양성을 입히는** 쪽이다.

---

## 3. 테스트 환경으로 쓸 때 걸리는 점

### 3.1 생성된 장면은 맞는가

전통적인 시뮬레이터는 물리 엔진이 규칙대로 움직인다. <br>
보행자가 벽을 통과하면 그건 버그고, 찾을 수 있다.

생성형 모델은 **그럴듯한** 장면을 만든다. 그럴듯한 것과 물리적으로 맞는 건 다르다.

- 카메라 영상과 라이다 데이터가 서로 맞는가  
- 물체 크기와 거리가 일관되게 유지되는가  
- 몇 초 뒤에 사라지거나 모양이 바뀌는 물체는 없는가  

[인지 검증 글](/log/dev/2026/11/05/perception-validation/)에서 **정답(GT)도 틀린다**고 썼는데, 여기서는 더 심하다. <br>
**시험 입력 자체가 틀릴 수 있다.**

> 생성된 장면도 검증 대상이다. 장면이 틀리면 그 장면으로 낸 판정도 틀린다.

### 3.2 같은 걸 다시 만들 수 있나

테스트는 재현이 돼야 한다. <br>
생성형 모델은 같은 요청에도 매번 조금씩 다른 결과를 낸다.

그래서 생성형 시뮬레이터를 쓴다면 최소한 이건 남겨야 한다.

- 모델 버전, 입력(프롬프트·조건), 시드값  
- 가능하면 **생성된 결과물 자체**를 저장해서, 회귀 시험에는 저장본을 다시 쓴다  

[Flaky Test 글](/log/dev/2026/06/25/flaky-test/)에서 "랜덤은 고정하거나 기록한다"고 했던 것과 같다. <br>
생성은 다양하게, 시험은 고정된 것으로.

### 3.3 같은 눈으로 만들고 같은 눈으로 본다

조금 더 근본적인 걱정도 있다.

World model은 실제 주행 데이터로 학습한다. <br>
평가받는 주행 모델도 실제 주행 데이터로 학습한다. <br>
둘이 비슷한 데이터를 봤다면, **같은 맹점을 공유할 수 있다.**

주행 모델이 모르는 상황은 world model도 잘 못 만들 가능성이 있다는 뜻이다. <br>
그러면 생성된 시나리오에서는 다 통과하는데, 정작 현실의 낯선 상황에서는 깨진다.

그래서 생성형 시나리오만으로 끝내지 말고 <br>
**현장 이슈, 사고 기록, 사람이 설계한 경계 조건** 같은 다른 출처의 시나리오를 같이 둬야 한다. <br>
([시나리오 기반 테스트 글](/log/qa/2026/08/20/scenario-based-testing/)에서 시나리오 출처를 여러 군데 두자고 한 이유와 같다.)

### 3.4 판정은 여전히 기하가 필요하다

"충돌했나", "최소 거리가 얼마였나", "제한 시간 안에 도착했나"는 <br>
결국 **위치와 거리**를 정확히 알아야 판정할 수 있다.

생성된 영상에서 이걸 뽑아내는 건 아직 까다롭다. <br>
그래서 당분간은 **판정은 명시적인 시뮬레이터(기하)로, 입력의 다양성은 생성형으로** 나누는 조합이 현실적이라고 본다. <br>
Cosmos Transfer를 CARLA에 붙이는 방향도 결국 이 구조다.

---

## 4. 작은 팀이라면

솔직히 world model을 직접 학습하거나 돌리는 건 큰 회사 얘기다. <br>
사내 PC 한 대에서 시뮬레이터를 돌리는 입장에서는 거리가 있다.

그래도 가져올 수 있는 건 있다.

- **인지 강건성 시험** — 같은 장면을 밤, 비, 역광으로 바꾼 이미지를 만들어 인지 결과가 얼마나 흔들리는지 본다  
- **현장 영상에서 시나리오 뽑기** — 현장 영상을 보고 조건(보행자 수, 거리, 속도)을 정리하는 데 생성형 모델을 보조로 쓴다  
- **생성 데이터 표시하기** — 생성한 데이터는 생성했다고 표시하고, 실제 데이터 결과와 **섞지 않고 따로 집계**한다  

마지막이 제일 중요하다. <br>
생성 데이터 결과와 실제 데이터 결과가 한 숫자에 섞이면, 나중에 그 숫자를 아무도 해석할 수 없다.

---

## 5. 정리

- World model은 장면을 **사람이 만드는 대신 생성**하는 시뮬레이션 방식이다  
- 올해: **Waymo World Model**(Genie 3 기반), **Wayve GAIA-3**, **NVIDIA Cosmos**  
- 강점은 **드문 상황을 기다리지 않고 만들 수 있다는 것**  
- 걸리는 점: **생성된 장면의 정확성, 재현성, 맹점 공유, 판정의 어려움**  
- 당분간은 **판정은 기하 시뮬레이터, 다양성은 생성형**의 조합이 현실적이다  
- 생성 데이터는 **표시하고, 따로 센다**  

<br>

시뮬레이터가 점점 그럴듯해지고 있다. <br>
그럴수록 QA는 "그럴듯한가"보다 **"맞는가"**를 더 집요하게 물어야 할 것 같다.

---

## 6. 참고자료

- [The Waymo World Model: A New Frontier For Autonomous Driving Simulation — Waymo Blog (2026.02)](https://waymo.com/blog/2026/02/the-waymo-world-model-a-new-frontier-for-autonomous-driving-simulation)
- [Wayve unveils GAIA-3 for autonomous driving tests — Automotive World (2025.12)](https://www.automotiveworld.com/news/wayve-unveils-gaia-3-for-autonomous-driving-tests/)
- [Scale Synthetic Data and Physical AI Reasoning with NVIDIA Cosmos World Foundation Models — NVIDIA Developer Blog](https://developer.nvidia.com/blog/scale-synthetic-data-and-physical-ai-reasoning-with-nvidia-cosmos-world-foundation-models)
- [NVIDIA Releases New AI Models and Developer Tools to Advance Autonomous Vehicle Ecosystem — NVIDIA Blog](https://blogs.nvidia.com/blog/autonomous-vehicle-ecosystem-ai-models-developer-tools)

---
