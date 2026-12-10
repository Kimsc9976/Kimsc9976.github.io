---
layout: post
title: 로보택시 리콜 - 공개된 사고 기록에서 테스트 시나리오 뽑기
category: note
date: 2026-11-26
---

* TOC
{:toc}

---

## 1. 리콜이 소프트웨어 업데이트가 됐다

예전에 "리콜"이라고 하면 차를 정비소에 가져가는 그림이었다. <br>
로보택시의 리콜은 대부분 **소프트웨어 업데이트**다. 차는 그대로 달리고, 코드가 바뀐다.

미국에서는 이런 리콜이 NHTSA에 신고되고, 신고서가 공개된다. <br>
어떤 상황에서, 무엇이 잘못됐고, 어떻게 고쳤는지가 적혀 있다.

QA 입장에서 보면 이건 **남의 회사가 공개한 버그 리포트**다. <br>
그것도 수천 대 규모로 운영하면서 나온 것들이라, 시험장에서는 보기 힘든 상황이 많다.

그래서 작년 말부터 올해까지 나온 주요 기록을 모아서, <br>
**배달 로봇 테스트 시나리오로 옮기면 어떻게 될까**를 정리해봤다.

---

## 2. 기록 모아보기

수치는 신고서와 보도 기준이고, 출처마다 조금씩 차이가 있다.

| 시기 | 회사 | 상황 | 결과 |
|---|---|---|---|
| 2025.08 | 바이두 Apollo Go | 충칭에서 승객을 태운 채 공사 구덩이에 빠짐 (승객 무사) | 안전성 논란 |
| 2025.12 | Waymo | 정차한 스쿨버스 앞에서 감속·정지했다가 다시 지나감 | 3,067대 소프트웨어 리콜 |
| 2025.12 | Waymo | 샌프란시스코 대정전. 신호등이 꺼진 교차로에서 차량들이 멈춰 교통 정체 | 서비스 일시 중단, 1월에 정전 대응 업데이트 |
| 2026.01 | Waymo | 산타모니카 초등학교 앞, 이중주차 차량 뒤에서 뛰어나온 아이와 충돌 (경상) | NHTSA·NTSB 조사 |
| 2026.04 | Waymo | 샌안토니오에서 침수 도로를 감지했지만 감속만 하고 진입, 하천으로 떠내려감 (무인) | 약 3,800대 리콜 |
| 2026.06 | Waymo | 고속도로 공사 구간 진입 13건 | 약 3,900대 리콜 |
| 2026.06 | Zoox | 짙은 연기에 가려진 화재 현장에 진입 후 급제동 (무인) | 105대 리콜 |
| 2026.11 | Waymo | 폐쇄된 고속도로 차로 진입 / 경찰 수신호에 멈춘 뒤 정지를 유지하지 못함 | 리콜 2건 |
| 2026.11 | Waymo | 스쿨버스 수정 이후에도 사례가 이어짐 | NHTSA가 수정이 충분한지 조사(recall query) 개시 |

리스트만 보면 "로보택시 위험하네"로 끝날 수도 있다. <br>
근데 QA 눈으로 다시 보면 **반복되는 패턴**이 보인다.

---

## 3. 패턴 1: "처음엔 반응했다"

세 건을 나란히 놓아보면 이렇다.

- **스쿨버스** — 감속하거나 멈췄다가, 그대로 지나갔다  
- **침수 도로** — 침수를 감지하고 감속했지만, 멈추지 않았다  
- **경찰 수신호** — 수신호에 처음엔 반응했지만, 정지를 유지하지 못했다  

셋 다 **인지는 했고, 첫 반응도 했다.** <br>
문제는 그 다음이었다.

이걸 테스트 관점으로 옮기면 무섭다. <br>
판정을 이렇게 짜면 셋 다 **Pass**다.

> "스쿨버스를 감지했는가?" → 예 <br>
> "감속했는가?" → 예

판정이 **시점**에서 끝나면 안 되고, **구간**을 봐야 한다는 얘기다.

> **"반응했는가"가 아니라 "상황이 끝날 때까지 그 상태를 유지했는가"**

배달 로봇으로 옮기면 이런 시나리오가 된다.

- 횡단보도 신호 대기: 처음에 멈췄는가 → **신호가 바뀔 때까지** 계속 대기했는가  
- 보행자 양보: 처음에 멈췄는가 → **보행자가 지나갈 때까지** 기다렸는가  
- 원격 정지 명령: 정지했는가 → **해제 명령 전까지** 정지를 유지했는가  

판정 기준에 "언제까지"를 적는 것. <br>
[시나리오 기반 테스트 글](/log/qa/2026/08/20/scenario-based-testing/)에서 판정 기준이 제일 어렵다고 했는데, 그 어려움의 한 종류다.

---

## 4. 패턴 2: 드문 상황은 결국 온다

연기, 침수, 정전, 공사 구간, 경찰 통제. <br>
하나하나는 드물다. 근데 차량이 수천 대가 되면 **매주 어딘가에서** 만난다.

이런 건 기능 명세에서 잘 안 나온다. <br>
"정상 주행"을 설계할 때 "신호등이 다 꺼진 도시"를 먼저 떠올리는 사람은 별로 없다.

그래서 공개된 사고·리콜 기록은 **시나리오 출처로 아주 좋다.** <br>
남이 비싸게 겪은 상황을, 우리는 시뮬레이터에서 싸게 만들어볼 수 있다.

배달 로봇이 다니는 인도로 옮겨보면

| 로보택시 사례 | 배달 로봇 시나리오 |
|---|---|
| 공사 구간 진입 | 공사 펜스로 막힌 인도, 임시 우회 통로 |
| 침수 도로 | 물이 고인 횡단보도, 빗물이 흐르는 경사로 |
| 정전된 신호등 | 보행 신호가 꺼진 횡단보도 |
| 경찰 수신호 | 경비원·교통 정리 요원의 손짓, 행사장 통제선 |
| 화재 현장·연기 | 연기, 소방차가 막고 선 인도 |
| 학교 앞 이중주차 | 불법 주차 차량 사이에서 튀어나오는 아이 |

이런 상황은 인증 심사 항목처럼 정해진 목록에는 잘 나오지 않는다. <br>
그래도 현장에서는 언젠가 만난다.

---

## 5. 패턴 3: 고쳤다는 것과 고쳐진 것

스쿨버스 건이 제일 눈에 띈다.

2025년 12월 리콜 때 Waymo는 이미 11월에 소프트웨어 수정을 적용했다고 밝혔다. <br>
그런데 2026년 11월, NHTSA는 **수정 이후에도 비슷한 사례가 이어졌다**며 수정이 충분한지 들여다보기 시작했다.

[버그 리포트 글](/log/qa/2026/06/11/bug-report/)에서 이렇게 썼었다.

> 10번 중 3번 나던 게 고친 뒤 10번 중 0번이면, 솔직히 아직 모른다.

드문 상황의 수정은 확인이 더 어렵다. <br>
스쿨버스는 매일 오지만, **그 특정 조건**은 자주 오지 않는다. <br>
현장에서 다시 만날 때까지 고쳐졌는지 모를 수 있다.

그래서 이런 수정을 확인할 때는

- 원래 상황 하나만 다시 보는 게 아니라, **조건을 바꾼 변형 시나리오**를 여러 개 만들어 반복한다  
- 배포 후에도 **같은 상황을 만났을 때의 동작**을 운영 데이터에서 따로 추적한다  

앞은 Left, 뒤는 Right다. <br>
([Shift Right 글](/log/qa/2026/07/09/shift-right/)에서 말한 루프가 정확히 여기서 필요하다.)

---

## 6. 패턴 4: 한 대가 아니라 전체가 같은 상황

샌프란시스코 정전은 성격이 조금 다르다.

Waymo 차량은 신호가 꺼진 교차로를 **사방 정지(4-way stop)**처럼 다루도록 설계돼 있었다. <br>
한 대만 보면 맞는 설계다.

문제는 **도시 전체가 동시에** 그 상황이 됐다는 거다. <br>
Waymo는 정전 규모 때문에 교차로 상태를 확인하느라 평소보다 오래 멈춰 있는 경우가 생겼다고 설명했다. <br>
차량 여러 대가 같은 교차로에 서 있는 장면도 보도됐다.

이건 개별 기능 테스트로는 안 보인다. <br>
**여러 대가 동시에 같은 예외 상황을 만날 때** 시스템 전체가 버티는지의 문제다.

- 원격 지원 요청이 한꺼번에 몰리면 관제가 감당하는가  
- 다 같이 멈추면, 다 같이 길을 막게 되지 않는가  
- 대량으로 "안전한 곳에 세우고 복귀" 같은 명령을 내릴 수 있는가  

배달 로봇도 관제사 한 명이 보는 로봇 수가 늘어나는 추세라, 남의 일이 아니다. <br>
통신 장애나 정전처럼 **지역 단위로 동시에 오는 상황**은 부하 테스트처럼 따로 설계해야 한다.

---

## 7. 정리

- 로보택시 리콜은 대부분 **소프트웨어 업데이트**고, 신고서는 **공개된 버그 리포트**다  
- 패턴 1: **처음엔 반응했다** → 판정은 시점이 아니라 **구간(언제까지 유지했나)**으로  
- 패턴 2: **드문 상황은 결국 온다** → 공개 사고 기록을 **시나리오 출처**로  
- 패턴 3: **고쳤다 ≠ 고쳐졌다** → 변형 시나리오 반복 + 운영 추적  
- 패턴 4: **전체가 동시에 같은 상황** → 관제와 시스템 단위의 부하 시험  

<br>

남의 사고를 보는 건 마음이 편한 일은 아니다. <br>
그래도 공개된 기록 덕분에, 우리는 같은 실수를 시험장에서 먼저 해볼 수 있다.

---

## 8. 참고자료

- [Part 573 Safety Recall Report 25E084 (Waymo) — NHTSA](https://static.nhtsa.gov/odi/rcl/2025/RCLRPT-25E084-7732.pdf)
- [Waymo to issue software recall over how robotaxis behave around school buses — TechCrunch (2025.12)](https://techcrunch.com/2025/12/05/waymo-to-issue-software-recall-over-how-robotaxis-behave-around-school-buses)
- [Power outage shows the robotaxi risk in emergencies — Axios (2025.12)](https://www.axios.com/2025/12/22/waymo-robotaxi-san-francisco-risk)
- [ODI Resume PE26001 (Waymo) — NHTSA](https://static.nhtsa.gov/odi/inv/2026/INOA-PE26001-10005.pdf)
- [Waymo recalls almost 3,800 robotaxis after flooding incident in San Antonio — Texas Public Radio (2026.05)](https://www.tpr.org/news/2026-05-13/waymo-recalls-almost-3-800-robotaxis-after-flooding-incident-in-san-antonio)
- [Waymo recalls nearly 4,000 robotaxis to stop them driving into highway construction zones — TechCrunch (2026.06)](https://techcrunch.com/2026/06/18/waymo-recalls-nearly-4000-robotaxis-to-stop-them-driving-into-highway-construction-zones)
- [Zoox issues software recall after a robotaxi got confused by heavy smoke — TechCrunch (2026.07)](https://techcrunch.com/2026/07/17/zoox-issues-software-recall-after-a-robotaxi-got-confused-by-heavy-smoke/)
- [Waymo recalls self-driving cars over closed freeway lanes, manual traffic control — Business Insurance (2026.11)](https://www.businessinsurance.com/waymo-recalls-self-driving-cars-over-closed-freeway-lanes-manual-traffic-control/)
- [Baidu robotaxi falls into construction pit in China, raising safety concerns — Reuters via Yahoo (2025.08)](https://tech.yahoo.com/transportation/articles/baidu-robotaxi-falls-construction-pit-105028172.html)

---
