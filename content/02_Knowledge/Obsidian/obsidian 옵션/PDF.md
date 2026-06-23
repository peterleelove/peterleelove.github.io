---
title: PDF
date: 2024-03-27
tags:
  - knowledge
  - document
  - program
  - obsidian
  - file
---



목차

- [[PDF#PDF파일을 링크하는 방법|PDF파일을 링크하는 방법]]
- [[PDF#내장 PDF 뷰어|내장 PDF 뷰어]]
- [[PDF#embed 기능|embed 기능]]
- [[PDF#Dark 테마에 맞게 색 반전시키기|Dark 테마에 맞게 색 반전시키기]]
- [[PDF#하이라이트와 주석|하이라이트와 주석]]
- [[PDF#Dataview 플러그인 사용|Dataview 플러그인 사용]]
- [[PDF#PDF로 내보내기|PDF로 내보내기]]
- [[PDF#사용하기|사용하기]]
- [[PDF#페이지 나누기|페이지 나누기]]
- [[PDF#테마와 CSS|테마와 CSS]]


옵시디언에서 PDF 파일을 효율적으로 활용하는 방법에는 여러 가지가 있습니다. PDF 파일을 직접 옵시디언 내에서 보거나, 노트와 연동하여 주석을 추가하는 것부터 시작해, PDF 내용을 자동으로 추출하여 노트로 변환하는 고급 기능까지 다양한 작업을 수행할 수 있습니다. 이번 시간에는 옵시디언에서 PDF를 사용하는 몇 가지 기본적인 방법과 팁을 소개하겠습니다.

---

## PDF파일을 [[링크]]하는 방법

옵시디언에 PDF 파일을 불러오려면, 파일을 옵시디언 창으로 Drag & Drop 하기만 하면 됩니다. PDF 파일이 라이브러리에 추가되어 바로 볼 수 있습니다. Drag & Drop말고도 직접 [[링크]]하는 방법이 있습니다.

```markdown
Copy[[파일명.pdf]]
```

이 방법은 pdf파일 [[링크]]만 되고 pdf파일을 볼 순 없습니다.

---

## 내장 PDF 뷰어

### embed 기능

```markdown
Copy![[[[[[파일]]]]명.pdf]]
```

embed기능인 !를 넣어서 활성화 해주면 옵시디언의 내장 PDF뷰어로 볼 수 있습니다.

```markdown
Copy![PDF 이름](파일 경로#page=번호)
![[[[파일]] 경로#page=번호]]
```

내부 [[링크]] 기능을 사용하여 해당 PDF의 특정 페이지를 직접 열 수 있습니다.

```markdown
Copy![[[[파일]]명.pdf#height=600]]
```

뷰어 높이를 변경할려면 `#height=숫자`를 추가합니다.

>
> [[임베드 파일(Embed files)|임베드 파일(Embed files)]]
> 

### Dark 테마에 맞게 색 반전시키기

![옵시디언 활용/옵시디언 기초](https://blog.kakaocdn.net/dn/oGBfB/btsEWybgVE9/dgGktXzI7rd2A8vSFQ1rGk/img.jpg)

내장 PDF 뷰어에서 Adapt to theme를 선택하면 테마에 맞에 색상이 반전됩니다.

```markdown
Copy.theme-dark {
   .pdf-container {
   filter: invert(90%);
   }
}
```

CSS를 이용해 색상을 반전하는 방법도 있습니다.

---

## 하이라이트와 주석

`Annotator`, `pandoc`, `zotero`같은 플러그인으로 하이라이트와 주석을 사용할 수 있습니다.

---

## Dataview 플러그인 사용

````markdown
Copy```dataviewjs
const pdfFiles = app.vault.getFiles().filter(file => file.extension === 'pdf' && file.path.includes('폴더명'))
dv.list(pdfFiles.map(file => dv.fileLink(file.path)))
```
````

PDF 파일들을 관리하는 데 Dataview 플러그인을 활용할 수 있습니다.

---

## PDF로 내보내기

옵시디언 노트는 PDF로 내보내기 기능으로 다른 사람과 공유 및 출력을 할 수 있습니다.

### 사용하기

![옵시디언 활용/옵시디언 기초](https://blog.kakaocdn.net/dn/cT2UTs/btsETjl6EIk/b8UhoCiAtOczA5yDBjSYZk/img.jpg)

노트에서 명령어 `Export to PDF...`를 실행하거나, 노트의 오른쪽 메뉴에서 `Export to PDF...`를 클릭합니다.

![옵시디언 활용/옵시디언 기초](https://blog.kakaocdn.net/dn/sm7fI/btsEVGVanQu/orlSaTKXfMro3OOukmRPKk/img.jpg)

새 창이 열리면 세부 설정을 정한 후, `Export to PDF` 버튼을 클릭해 PDF를 생성합니다.

### 페이지 나누기

```markdown
Copy<div style="page-break-after: always;"></div>
```

`page-break-after: always`는 문서의 인쇄 또는 PDF 변환 시 특정 요소 뒤에 페이지 나누기를 강제하는 데 사용되는 CSS요소입니다. 옵시디언에서도 같은 요소로 페이지를 나눌 수 있습니다. 위 Div는 옵시디언에서 시각적으로 보이지 않으니,

```markdown
Copy<hr style="page-break-after: always;">
```

구분선으로 변경하셔서 사용하셔도 됩니다.

### 테마와 CSS

![옵시디언 활용/옵시디언 기초](https://blog.kakaocdn.net/dn/clR6sU/btsERmRqEf4/VXKkJup8j1NbHMPLoBHzPK/img.jpg)

AnuPpuccin과 minimal에서 내보낸 PDF 비교

PDF로 내보내기는 옵시디언의 테마와 CSS영향을 받습니다. 테마를 변경하면 PDF의 시각적 체계도 바뀝니다.