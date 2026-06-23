---
title: 개발자 도구로 CSS변경하기
date: 2024-03-29
tags:
  - knowledge
  - obsidian
  - program
  - css
  - cording
---

목차

- [[개발자 도구로 CSS변경하기#개발자 도구 열기|개발자 도구 열기]]
- [[개발자 도구로 CSS변경하기#CSS 수정]]CSS 수정]]


옵시디언은 Electron 프레임워크를 활용해 구축된 애플리케이션으로, 웹 개발자 도구과 유사한 인터페이스와 기능을 제공합니다.

---

## 개발자 도구 열기

**Ctrl+Shift+I** (MacOS는 **Cmd+Opt+I**) 단축키를 이용해 개발자 도구를 열 수 있습니다. 개발자 도구로 HTML 구조를 검사하고, CSS 스타일을 수정할 수 있으며, Dataview와 Templater같은 스크립트 작업시 발생하는 문제를 디버깅하는 용도로 사용할 수 있습니다.

![옵시디언 활용/옵시디언 심화](https://blog.kakaocdn.net/dn/DtmHy/btsEKF2HhqQ/BhCRyA7DLxQs8mUKRkT1D1/img.jpg)

**Ctrl+Shift+I** 를 눌러 개발자 도구가 열립니다. 개발자 도구의 상단은 Html의 구조를, 하단엔 css요소가 출력됩니다.

---

## CSS 수정

![옵시디언 활용/옵시디언 심화](https://blog.kakaocdn.net/dn/QKK2j/btsEFPep32X/1VAcJL2vOGqrgdVGGN779K/img.jpg)

예를 들어 여기서 헤딩의 색상을 변경하려면 이 화살표를 클릭합니다.

![옵시디언 활용/옵시디언 심화](https://blog.kakaocdn.net/dn/k04km/btsEEEktAvj/6QpmEEJclSqZRkmIZkixr0/img.jpg)

그런 다음, 수정하려는 요소에 마우스를 가져가 클릭합니다.

![옵시디언 활용/옵시디언 심화](https://blog.kakaocdn.net/dn/zIVv8/btsEEHapRcM/kfJCOJuodDGCwzKV1PzK30/img.jpg)

개발자 도구의 html과 css의 내용이 헤딩에 관한 내용으로 변경이 됩니다.

![옵시디언 활용/옵시디언 심화](https://blog.kakaocdn.net/dn/bqTUIl/btsEF5affYr/kYcIURTigxNgU112uWOIz0/img.jpg)

여기서 color를 blue로 바꿔줍니다.  
(여기서 변경하는 건 확인용도일 뿐, 실제로 바뀌는건 아닙니다. 실제로 적용시킬려면 CSS snippet에 저장을 해야됩니다.)

![옵시디언 활용/옵시디언 심화](https://blog.kakaocdn.net/dn/mz7Y8/btsEE1sRQXM/usxKBRK6dxG7emvwswM7x1/img.gif)

변경한 요소가 잘 적용되는 것을 확인하면 해당 요소를 복사합니다. `Edit Css snippet` 명령어로 CSS snippet을 불러와서 변경한 요소를 추가해줍니다.([[CSS Editor]] 플러그인이 설치되어있어야 됩니다.)