---
title: Admonition
date: 2024-03-31
tags:
  - knowledge
  - obsidian
  - plugin
---

목차

1. [[learning/obsidian/플러그인/커뮤니티 플러그인/Admonition#개요|개요]]
2. [[learning/obsidian/플러그인/커뮤니티 플러그인/Admonition#사용 방법|사용 방법]]
    1. [[learning/obsidian/플러그인/커뮤니티 플러그인/Admonition#사용 방법#기본 사용방법|기본 사용방법]]
    2. [[learning/obsidian/플러그인/커뮤니티 플러그인/Admonition#사용 방법#제목 설정|제목 설정]]
    3. [[learning/obsidian/플러그인/커뮤니티 플러그인/Admonition#사용 방법#제목 없음|제목 없음]]
    4. [[learning/obsidian/플러그인/커뮤니티 플러그인/Admonition#사용 방법#폴딩 기능|폴딩 기능]]
    5. [[learning/obsidian/플러그인/커뮤니티 플러그인/Admonition#사용 방법#아이콘 변경|아이콘 변경]]
    6. [[learning/obsidian/플러그인/커뮤니티 플러그인/Admonition#사용 방법#색상 변경|색상 변경]]
3. [[learning/obsidian/플러그인/커뮤니티 플러그인/Admonition#Admonition의 타입 식별자|Admonition의 타입 식별자]]
4. [[learning/obsidian/플러그인/커뮤니티 플러그인/Admonition#관련 플러그인|관련 플러그인]]

---

## 개요

Admonition 플러그인은 콜아웃과 비슷한 역할을 하는 플러그인으로 텍스트 블록을 강조하거나 숨길 수 있게 해주어 노트를 보다 예쁘게 꾸밀 수 있는 기능입니다.   
  
Admonition 플러그인은 콜아웃보다 먼저 개발되었으며, 콜아웃의 많은 기능이 Admonition을 기반으로 합니다. 따라서 기본 기능과 타입 식별자는 두 플러그인에서 동일하게 사용됩니다.

Plugin Info

|   |   |
|---|---|
|플러그인 명|Admonition|
|플러그인 설명|코드블럭 형식으로 콜아웃을 만드는 플러그인|
|플러그인 분류|[입력 지원](https://kaminik.tistory.com/pages/%EC%98%B5%EC%8B%9C%EB%94%94%EC%96%B8-%ED%94%8C%EB%9F%AC%EA%B7%B8%EC%9D%B8-%EC%82%AC%EC%A0%84#4._%EC%9E%85%EB%A0%A5_%EC%A7%80%EC%9B%90)|
|Github 링크|[Github 링크](https://github.com/javalent/admonitions)|
|옵시디언 링크|[플러그인 링크](obsidian://show-plugin?id=obsidian-admonition)|
|별점|⭐⭐|

---

## 사용 방법

### 기본 사용방법

````sql
Copy```ad-info
내용
```
````

![옵시디언 플러그인/커뮤니티 플러그인](https://blog.kakaocdn.net/dn/lnclG/btsEAU0SjEX/9CGrYKQUWlowkFGHVjAOvK/img.jpg)

### 제목 설정

````sql
Copy```ad-info
title: 제목
내용
```
````

![옵시디언 플러그인/커뮤니티 플러그인](https://blog.kakaocdn.net/dn/digqLY/btsEAh29eLd/vxVBVwAW5qbMpbtXt0Xwkk/img.jpg)

### 제목 없음

````sql
Copy```ad-info
title: 
내용
```
````

title의 값을 비워두면 제목 부분이 출력되지 않습니다. 

![옵시디언 플러그인/커뮤니티 플러그인](https://blog.kakaocdn.net/dn/nVGli/btsEA3iYRg0/No405BWjZ8s3PEVCl9nMXK/img.jpg)

### 폴딩 기능

````sql
Copy```ad-info
collapse: open
내용
```
````

collapse에 open, close를 추가합니다. open은 기본적으로 펴지게하고, close는 기본으로 접혀있습니다.

![옵시디언 플러그인/커뮤니티 플러그인](https://blog.kakaocdn.net/dn/vZJMO/btsEAXwzRRM/ywAIRIiAWWHzEhTDHziaf0/img.png)

### 아이콘 변경

````sql
Copy```ad-info
icon: triforce
내용
```
````

기본 아이콘을 변경할 수 있습니다. 아이콘 이름은 FontAwesome 또는 RPGA wesome의 아이콘 이름이어야 하며 그렇지 않으면 작동하지 않습니다.

### 색상 변경

````sql
Copy```ad-info
color: 200, 200, 200
내용
```
````

색상을 변경할려면 RGB 트라이어드 값을 사용하면 됩니다. RGB 트라이어드는 쉼표로 구분된 세 개의 정수로 입력해야 하며 0에서 255 사이여야 합니다.

---

## Admonition의 타입 식별자

- ad-note, ad-info, ad-todo (파란색)
- ad-abstract, ad-summary, ad-tldr, ad-tip, ad-hint, ad-important (하늘색)
- ad-success, ad-check, ad-done (녹색)
- ad-question, ad-help, ad-faq, ad-warning, ad-caution, ad-attention (주황색)
- ad-failure, ad-fail, ad-missing, ad-danger, ad-error, ad-bug (빨간색)
- ad-example (보라색)
- ad-quote, ad-cite (회색)

---

## 관련 플러그인

[[커뮤니티 플러그인 사전#콜아웃|콜아웃(Callout)]]
> 
> 콜아웃이란? 콜아웃은 텍스트 블록을 강조하거나 숨길 수 있게 해주어 노트를 보다 예쁘게 꾸밀 수 있는 기능입니다. 노트의 요약을 콜아웃으로 표시하거나 추가적인 맥락을 제공
> 
> Admonition과 Callout은 비슷한 플러그인이라 장단이 있다고 보긴 어렵습니다. 간단히 사용할 땐 admonition을, multi column으로 나눠서 사용할 때는 Callout을 사용하시면 되겠습니다.
