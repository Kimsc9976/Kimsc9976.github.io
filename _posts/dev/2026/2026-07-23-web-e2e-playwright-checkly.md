---
layout: post
title: Web E2E - 어떤 흐름부터 자동화할까, 그리고 배포 후에는
category: dev
date: 2026-07-23
---

* TOC
{:toc}

---

## 1. 자동화할 게 너무 많다

2025년 상반기에 반년 정도, 로봇이 아니라 커머스 플랫폼에서 웹 QA를 했다. <br>
인쇄 상품을 파는 곳이었는데, 상품군이 정말 많았다. <br>
명함, 스티커, 현수막, 포스터… 상품마다 옵션도 다르고 주문 흐름도 조금씩 다르다.

E2E 자동화를 하자고 마음먹으면 제일 먼저 막히는 게 이거다.

> **"뭐부터 하지?"**

전부 하면 좋겠지만, 전부 하면 유지보수하다 끝난다. <br>
E2E 테스트는 만들 때보다 **고칠 때** 시간이 더 든다. <br>
UI 하나 바뀌면 수십 개가 깨진다.

이 글은 그때 자동화 대상을 고른 방법과, <br>
그 테스트를 배포 후 운영 환경까지 가져간 방법에 대한 정리다. <br>
도구 얘기는 지금(2026년) 기준으로 조금 보탰다.

---

## 2. 기준은 사용자 행동 데이터

기능 목록을 펴놓고 중요해 보이는 것부터 고르면 금방 문제가 생긴다. <br>
"중요해 보이는 것"은 사람마다 다르다. <br>
기획자는 새 기능이, 개발자는 복잡한 기능이, QA는 버그가 많이 났던 기능이 중요해 보인다.

그래서 기준을 **사용자가 실제로 많이 지나가는 흐름**으로 잡았다.

행동 데이터(분석 도구의 이벤트, 퍼널)를 보면 이런 게 나온다.

- 어떤 상품군에 사용자가 많이 들어오는지  
- 상품 상세 → 옵션 선택 → 장바구니 → 결제까지 어디서 많이 빠지는지  
- 사용자가 실제로 많이 쓰는 옵션 조합이 뭔지  

이걸 보면 우선순위가 숫자로 정해진다. <br>
**많이 지나가는 길이 깨지면 가장 많은 사람이 영향을 받는다.** <br>
자동화 대상 1순위는 거기다.

부수 효과도 있다. <br>
"왜 이 테스트부터 만들어요?"라는 질문에 데이터로 답할 수 있게 된다.

---

## 3. 시나리오는 제품군 단위로 묶는다

상품이 계속 늘어나는 서비스에서 테스트를 상품마다 따로 만들면 감당이 안 된다. <br>
그래서 **흐름은 공통, 상품 정보는 데이터**로 분리했다.

```ts
// 흐름은 하나, 상품군은 데이터로 넘긴다
const productGroups = [
  { name: '명함', path: '/business-card', option: '기본형' },
  { name: '스티커', path: '/sticker', option: '원형' },
];

for (const product of productGroups) {
  test(`${product.name} - 옵션 선택부터 장바구니까지`, { tag: '@critical' }, async ({ page }) => {
    await page.goto(product.path);
    await page.getByRole('button', { name: product.option }).click();
    await page.getByRole('button', { name: '장바구니 담기' }).click();
    await expect(page.getByText('장바구니에 담겼습니다')).toBeVisible();
  });
}
```

(실제 코드는 아니고 구조를 보여주려고 단순화한 예시다.)

이렇게 해두면 상품군이 하나 늘어날 때 **데이터 한 줄**만 추가하면 된다. <br>
흐름 자체가 바뀔 때만 테스트 코드를 고친다.

같이 지키면 좋은 습관도 있다.

- **셀렉터는 역할과 텍스트 기준** — `getByRole`, `getByText` 위주. CSS 클래스는 디자인 바뀌면 같이 바뀐다  
- **태그로 묶는다** — `@critical`, `@smoke` 같은 태그로 실행 범위를 나눈다  
- **테스트 하나는 흐름 하나** — 실패했을 때 어디가 깨졌는지 이름만 보고 알 수 있게  

Playwright는 1.42부터 `test()`에 `tag` 옵션을 줄 수 있어서, <br>
`npx playwright test --grep @critical`처럼 태그로 골라 돌리기 편하다.

---

## 4. 배포 전까지만 보면 반쪽이다

릴리즈마다 회귀 테스트를 돌리니 배포 전 품질은 확실히 좋아졌다. <br>
근데 여전히 비는 구간이 있었다.

**배포 후 운영 환경.**

- 운영에만 있는 설정, 운영에만 붙어 있는 외부 서비스(결제 등)  
- 배포 후 며칠 지나서 생기는 문제 (캐시, 데이터 누적)  
- 다른 팀의 배포가 우리 흐름을 깨는 경우  

이건 QA 환경에서 아무리 돌려도 안 보인다. <br>
그래서 **같은 테스트를 운영에서도 주기적으로 돌리기로** 했다. <br>
이게 Synthetic Monitoring이다. ([Shift Right 글](/log/qa/2026/07/09/shift-right/)에서 정리한 활동 중 하나다.)

---

## 5. Checkly로 운영 감시하기

그때 쓴 도구가 **Checkly**다. <br>
Playwright로 짠 체크를 운영 환경에서 정해진 주기로 돌리고, 실패하면 알림을 준다.

지금은 이게 한 단계 더 편해졌다. <br>
2025년 10월에 정식 출시된 **Playwright Check Suites**를 쓰면, <br>
배포 전 회귀용으로 만든 Playwright 테스트 스위트를 그대로 가져와서 <br>
`@critical` 태그 붙은 것만 골라 운영 감시로 돌릴 수 있다. **테스트 코드를 새로 짤 필요가 없다.**

설정은 저장소 안의 `checkly.config.ts`에 코드로 둔다. 대략 이런 모양이다.

```ts
// checkly.config.ts (구조 예시, 정확한 옵션은 공식 문서 참고)
import { defineConfig } from 'checkly';

export default defineConfig({
  projectName: 'shop-monitoring',
  logicalId: 'shop-monitoring',
  checks: {
    playwrightConfigPath: './playwright.config.ts',
    playwrightChecks: [
      {
        name: '핵심 주문 흐름',
        logicalId: 'critical-flows',
        pwTags: '@critical',
      },
    ],
  },
});
```

모니터링 설정이 코드로 저장소에 같이 있으니 <br>
테스트가 바뀌면 감시 대상도 같이 바뀌고, 리뷰도 같이 받는다.

### 운영에서 돌릴 때 조심할 것

운영 환경은 진짜 사용자가 있는 곳이라 조심할 게 꽤 있다.

- **결제는 끝까지 안 간다** — 결제 직전 단계까지만 확인하거나, 테스트 계정·테스트 결제 수단을 따로 둔다  
- **테스트 데이터가 운영 지표를 오염시키지 않게** — 테스트 계정 주문은 통계와 정산에서 빠지게  
- **알림은 적게, 정확하게** — 한 번 실패로 바로 알림을 보내면 양치기 소년이 된다. 재시도 정책을 정한다  
- **너무 길게 만들지 않는다** — 한 번 실행이 길면 주기를 짧게 못 가져간다. 핵심 흐름만  

참고로 Checkly 문서 기준으로 Playwright Check Suites에는 Checkly 자체의 재시도 전략이 적용되지 않고, <br>
Playwright 설정의 `retries`로 조절한다고 되어 있다. <br>
(재시도를 어떻게 다룰지는 [Flaky Test 글](/log/dev/2026/06/25/flaky-test/)에서 정리한 내용과 같다. 재시도로 통과한 건 따로 기록한다.)

---

## 6. 운영 감시가 QA에 준 것

운영에서 같은 흐름을 계속 돌리기 시작하니 바뀐 게 있다.

- 배포 후 이상을 **사용자 문의보다 먼저** 알게 된다  
- "QA 환경에선 됐는데 운영에선 안 된다"를 **증거와 함께** 말할 수 있다  
- 운영에서 실패한 흐름은 그대로 **배포 전 테스트의 우선순위**가 된다  

마지막이 제일 중요했다. <br>
운영에서 본 문제가 다시 배포 전 테스트로 돌아가는 루프가 생긴다. <br>
결국 QA 범위가 "릴리즈 전 검증"에서 "배포 후 운영"까지 넓어진 셈이다.

---

## 7. 정리

- E2E 자동화 대상은 **사용자 행동 데이터**로 고른다. 많이 지나가는 길부터  
- 시나리오는 **흐름은 코드, 상품은 데이터**로 분리한다  
- 셀렉터는 **역할·텍스트 기준**, 실행 범위는 **태그**로 나눈다  
- 같은 테스트를 **운영에서도 주기적으로** 돌린다 (Synthetic Monitoring)  
- 운영에서 돌릴 땐 **결제·데이터 오염·알림 피로**를 먼저 챙긴다  

<br>

지금은 다시 로봇을 테스트하고 있지만, 이때 배운 게 그대로 이어지고 있다. <br>
"사용자가 실제로 어떻게 쓰는가"에서 시작하는 것, <br>
그리고 배포 후에도 같은 기준으로 계속 확인하는 것.

대상이 웹 화면에서 인도 위 로봇으로 바뀌었을 뿐이다.

---

## 8. 참고자료

- [Playwright — Test annotations & tags](https://playwright.dev/docs/test-annotations)
- [Playwright — Locators](https://playwright.dev/docs/locators)
- [Introducing The Next Phase Of Synthetic Monitoring: Playwright Check Suites — Checkly Blog](https://www.checklyhq.com/blog/playwright-check-suite-launch)
- [Playwright Check Suite (Constructs) — Checkly Docs](https://www.checklyhq.com/docs/constructs/playwright-check/)

---
