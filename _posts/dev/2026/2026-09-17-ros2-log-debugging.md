---
layout: post
title: ROS 2 로그 - 숫자 코드를 사람이 읽을 수 있게
category: dev
date: 2026-09-17
---

* TOC
{:toc}

---

## 1. "fail_reason: 3"

로봇 이슈를 분석하다 보면 이런 걸 자주 본다.

```
planner_status: 2
fail_reason: 3
crosswalk_phase: 5
```

이게 무슨 뜻인지는 명세 문서를 열어봐야 안다. <br>
명세를 열어도 버전마다 조금씩 다르다. <br>
그리고 같은 로그를 개발, QA, 운영이 **각자 다르게 읽는다.**

- 개발: "3이면 경로가 막힌 거죠"  
- 운영: "3은 위치가 튄 거 아니었어요?"  
- QA: (명세 문서 찾는 중)  

ROS 2 기반 로봇의 상태 정보는 대부분 토픽 메시지 안의 숫자 코드로 흘러간다. <br>
기계한테는 효율적인데, 사람한테는 불친절하다.

이 글은 로봇 로그를 **사람이 읽을 수 있는 상태**로 만드는 방법, <br>
그리고 그걸 위해 쓸 수 있는 도구들에 대한 정리다.

---

## 2. 기본 도구들

ROS 2에는 기본으로 쓸 수 있는 도구가 꽤 있다.

### 2.1 CLI

```bash
ros2 topic list                  # 어떤 토픽이 있는지
ros2 topic echo /some/status     # 메시지 내용 보기
ros2 topic hz /some/sensor       # 주기 확인
ros2 node list                   # 살아 있는 노드
```

빠르게 확인할 땐 이게 제일 편하다. <br>
근데 토픽 여러 개를 동시에 보거나, 시간 흐름을 보기엔 한계가 있다.

### 2.2 rosbag2

로봇 로그 분석의 핵심은 결국 **rosbag**이다. <br>
토픽 메시지를 시간 순서대로 녹화해두고, 나중에 그대로 다시 재생할 수 있다.

```bash
ros2 bag record -a -o run_0917          # 전체 토픽 녹화
ros2 bag info run_0917                  # 녹화 정보 확인
ros2 bag play run_0917                  # 재생
```

참고로 ROS 2 Iron부터 rosbag2의 기본 저장 형식이 **MCAP**으로 바뀌었다. <br>
그 전 기본값이던 SQLite3(`.db3`)도 여전히 쓸 수 있다. <br>
MCAP은 메시지 스키마를 파일 안에 같이 저장해서, ROS 2 워크스페이스 밖의 도구에서도 내용을 읽을 수 있다는 장점이 있다.

전체 토픽을 다 녹화하면 용량이 금방 커진다. <br>
현장 시험에서는 **필요한 토픽만 골라서** 녹화하는 기준을 미리 정해두는 게 좋다.

### 2.3 시각화 도구

- **RViz2** — 3D로 로봇, 센서 데이터, 경로를 본다. 공간 문제를 볼 때 기본  
- **rqt** — 플러그인 방식의 GUI 도구 모음. 직접 플러그인을 만들어 붙일 수도 있다  
- **PlotJuggler** — 시계열 그래프. 속도, 거리 같은 값이 시간에 따라 어떻게 변하는지 볼 때 좋다  
- **Foxglove / Lichtblick** — 웹 기반 종합 시각화 도구  

Foxglove는 2.0을 내면서 오픈소스 에디션(Foxglove Studio) 개발을 중단했다. <br>
그 오픈소스 버전을 포크해서 이어가는 프로젝트가 **Lichtblick**이다 (MPL-2.0). <br>
무료로 쓸 도구가 필요하면 Lichtblick을 보면 된다.

---

## 3. 근데 도구가 있어도 안 읽힌다

이 도구들은 다 좋은데, 하나가 빠져 있다.

> **숫자 코드의 의미**

`fail_reason: 3`을 그래프로 그려도 3은 3이다. <br>
그 의미는 우리 회사 명세 안에만 있다.

그래서 결국 필요했던 건 **도메인 지식을 붙인 도구**였다. <br>
범용 시각화 도구 위에, 우리 로봇의 명세를 얹은 것.

직접 만들었던 디버깅 도구가 하던 일은 크게 세 가지였다.

- 로봇에 연결해서 토픽을 실시간으로 구독한다  
- 숫자 코드를 **명세 기준 설명**으로 바꿔서 보여준다 (경로 계획 실패 사유, 횡단보도 주행 단계 같은 것)  
- 원격 관제 상태 같은 **운영 핵심 정보를 한 화면**에 모은다  

거창한 기능은 아니다. <br>
근데 이게 생기고 나서 개발, QA, 운영이 같은 화면을 보고 같은 말을 하게 됐다. <br>
결국 세 부서가 표준 디버깅 도구로 쓰게 됐다.

---

## 4. 코드를 설명으로 바꾸는 가장 단순한 형태

원리는 정말 단순하다. 구독하고, 매핑하고, 보여준다.

```python
# 구조 예시: 토픽 이름과 코드 값은 가상의 것이다
import rclpy
from rclpy.node import Node
from std_msgs.msg import UInt8

FAIL_REASON = {
    0: "정상",
    1: "목적지가 지도 밖",
    2: "경로가 장애물로 막힘",
    3: "위치 추정 불안정",
}


class StatusDecoder(Node):
    def __init__(self):
        super().__init__("status_decoder")
        self.create_subscription(UInt8, "/planner/fail_reason", self.on_reason, 10)

    def on_reason(self, msg):
        text = FAIL_REASON.get(msg.data, f"알 수 없는 코드 {msg.data} (명세 확인 필요)")
        self.get_logger().info(f"경로 계획: {text}")


def main():
    rclpy.init()
    rclpy.spin(StatusDecoder())


if __name__ == "__main__":
    main()
```

여기서 중요한 건 마지막 줄 같은 처리다.

> **모르는 코드가 오면 조용히 넘기지 말고, 모른다고 보여준다.**

로봇 SW가 업데이트되면 코드가 추가되거나 바뀐다. <br>
도구가 모르는 코드를 빈칸으로 두면, 사람은 "아무 문제 없음"으로 읽는다.

---

## 5. 명세는 코드 밖으로 뺀다

위 예시처럼 매핑을 코드에 박아두면 금방 문제가 생긴다.

- 로봇 SW 버전이 바뀌면 코드 의미가 바뀐다  
- 옛날 rosbag을 열면 **지금 명세로** 해석해버린다  
- 도구를 다시 배포해야 명세가 반영된다  

그래서 매핑은 **버전별 명세 파일**로 분리하는 게 낫다.

```yaml
# spec/fail_reason/v2.3.yaml (예시)
version: "2.3"
codes:
  0: 정상
  1: 목적지가 지도 밖
  2: 경로가 장애물로 막힘
  3: 위치 추정 불안정
  4: 횡단보도 신호 대기 초과   # 2.3에서 추가
```

그리고 로그를 읽을 때 **그 로그를 만든 버전의 명세**로 해석한다. <br>
이거 하나로 "옛날 로그를 지금 기준으로 잘못 읽는" 일이 사라진다.

비슷한 문제를 인지 결과를 검증할 때도 겪었다. <br>
클래스 번호의 의미가 버전마다 달랐는데, 그걸 모르고 비교하면 버전 간 결과가 엉뚱하게 나온다. <br>
결국 **결과는 그 결과를 만든 버전의 정의로 읽는다**가 원칙이 됐다.

---

## 6. 실시간과 사후 분석을 같은 화면에서

디버깅 도구를 만들 때 신경 쓴 게 하나 더 있다.

> **실시간 모니터링과 rosbag 사후 분석을 같은 화면으로**

현장에서 실시간으로 볼 때와, 사무실에서 rosbag을 열어볼 때 화면이 다르면 <br>
사람들이 두 가지를 따로 배워야 한다. <br>
현장 담당자가 본 화면과 개발자가 본 화면이 달라서 대화가 안 맞기도 한다.

입력만 다르고(실시간 토픽 / rosbag 재생) 화면은 같게 만들면, <br>
"현장에서 이 화면 이 값이었어요"가 그대로 전달된다.

---

## 7. 그 외에 유용했던 것들

- **원격 접속 기능** — 현장에서 기체 설정을 확인하고 파라미터를 바꿀 수 있으면 시험 준비 시간이 확 줄어든다  
- **메시지 구조 변경 추적** — 로봇 SW 업데이트로 메시지 구조가 바뀌면 도구도 같이 고쳐야 한다. 릴리즈 노트에 메시지 변경 항목이 따로 있으면 추적이 훨씬 쉬워진다  
- **녹화 기준 문서화** — 어떤 상황에서 어떤 토픽을 녹화할지 정해두면, 이슈가 터졌을 때 "그 토픽 안 땄어요"가 줄어든다  

---

## 8. 정리

- ROS 2 로그의 상당 부분은 **숫자 코드**라서, 의미를 붙이지 않으면 부서마다 다르게 읽힌다  
- 기본 도구: CLI, **rosbag2** (Iron부터 MCAP 기본), RViz2, rqt, PlotJuggler, Foxglove/Lichtblick  
- 범용 도구 위에 **도메인 명세를 얹은 도구**가 결국 필요하다  
- 모르는 코드는 **모른다고 보여준다**  
- 명세는 **버전별 파일**로 분리하고, 로그는 **그 로그를 만든 버전**으로 읽는다  
- 실시간과 사후 분석은 **같은 화면**으로  

<br>

로그를 잘 읽게 만드는 건 화려한 작업이 아니다. <br>
근데 이슈 하나를 분석하는 데 걸리는 시간이 줄어들고, <br>
무엇보다 **부서끼리 같은 말을 하게** 된다.

그게 디버깅 도구가 주는 제일 큰 가치라고 본다.

---

## 9. 참고자료

- [MCAP as the ROS 2 Default Bag Format — Foxglove](https://foxglove.dev/blog/mcap-as-the-ros2-default-bag-format)
- [rosbag2_storage_mcap — ROS 2 Documentation (Jazzy)](https://docs.ros.org/en/jazzy/p/rosbag2_storage_mcap/)
- [Foxglove 2.0 - integrated UI, new pricing, and open source changes — Open Robotics Discourse](https://discourse.openrobotics.org/t/foxglove-2-0-integrated-ui-new-pricing-and-open-source-changes/36583)
- [Lichtblick — Connecting to ROS 2](https://lichtblick-suite.github.io/docs/connecting-to-data/ros2.html)
- [PlotJuggler — GitHub](https://github.com/facontidavide/PlotJuggler)

---
