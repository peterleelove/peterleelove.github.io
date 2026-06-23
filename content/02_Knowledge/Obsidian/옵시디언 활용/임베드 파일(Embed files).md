---
title: Embed files
date: 2024-03-27
tags:
  - knowledge
  - program
  - cording
  - obsidian
---

목차

- [[임베드 파일(Embed files)|임베드(Embed) 란?]]
- [[임베드 파일(Embed files)#옵시디언에서 임베드 하기|옵시디언에서 임베드 하기]]
- [[임베드 파일(Embed files)#노트 임베드|노트 임베드]]
- [[임베드 파일(Embed files)#이미지 임베드|이미지 임베드]]
- [[임베드 파일(Embed files)#오디오 파일 임베드|오디오 파일 임베드]]
- [[임베드 파일(Embed files)#PDF 임베드|PDF 임베드]]
- [[임베드 파일(Embed files)#List 임베드|List 임베드]]
- [[임베드 파일(Embed files)#캔버스 임베드|임베드 파일(Embed files]]

---

## 임베드(Embed) 란?

문서나 파일에 다른 문서, 이미지, 비디오, 오디오 파일 등을 직접 삽입하는 것을 말합니다. 원본 문서를 떠나지 않고도 추가된 콘텐츠를 볼 수 있습니다.

![옵시디언 활용/옵시디언 기초](https://blog.kakaocdn.net/dn/Op6Nb/btsEjTHB3Jz/0LP1kKDdiEsJdzwUCS8gy0/img.jpg)

임베드의 예시

---

## 옵시디언에서 임베드 하기

### 노트 임베드

```markdown
Copy![[노트 이름]]
```

다른 노트를 임베드할 때 `![[노트 이름]]`를 사용합니다.

```markdown
Copy![[노트 이름#헤딩]]

![[노트 이름#^블록ID]]
```

특정 헤딩이나 블록을 임베드할 때 `![[노트 이름#헤딩]]`, `![[노트 이름#^블록ID]]` 사용합니다.

> 블록 아이디란? [블록 링크](https://kaminik.tistory.com/entry/%EC%98%B5%EC%8B%9C%EB%94%94%EC%96%B8%EC%9D%98-%EA%B8%B0%EC%B4%88-11-%EB%A7%81%ED%81%ACLink#%EB%B8%94%EB%A1%9D_%EB%A7%81%ED%81%AC(Block_Links)) 참고하세요

### 이미지 임베드

```markdown
Copy![[image.jpg]]
```

이미지의 임베드는 `![[이미지 이름.확장자]]`을 사용합니다.

```javascript
Copy![[image.jpg|640x480]]
![제목|640x480](image.jpg)
```

크기를 조정하려면 이미지 이름 뒤에 `|너비x높이`를 추가합니다.

```javascript
Copy![[image.jpg|100]]
![제목|100](image.jpg)
```

너비만 지정하면 이미지는 원래의 종횡비를 유지합니다.

### 오디오 파일 임베드

```markdown
Copy![[audio.mp3]]
```

오디오 파일의 임베드는 `![[오디오파일이름.확장자]]`을 사용합니다. 임베드된 오디오 파일은 오디오 플레이어로 표시됩니다.

### PDF 임베드

```markdown
Copy![[파일명.pdf]]
```

PDF의 임베드는 `![[파일명.pdf]]`를 사용합니다.

```markdown
Copy![[파일명.pdf#page=3]]
```

특정 페이지를 열려면 `#page=페이지번호`을 추가합니다.

```markdown
Copy![[파일명.pdf#height=600]]
```

뷰어 높이를 변경할려면 `#height=숫자`를 추가합니다.

### List 임베드

```markdown
Copy- list 1
- list 2
- list 3

^my-list
```

리스트를 임베드하려면, 먼저 소스노트에 블록ID를 생성합니다.

```markdown
Copy![[노트명#^my-list]]
```

블록ID를 사용하여 임베드합니다.

### 캔버스 임베드

```markdown
Copy![[파일명.canvas]]
```

캔버스를 임베드할 때 `![[파일명.canvas]]`를 사용합니다.

---
