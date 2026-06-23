---
title: Git 플러그인
date: 2024-03-29
tags:
  - knowledge
  - obsidian
  - git
  - plugin
  - program
---

목차

- [[Git 플러그인#개요|개요]]
- [[Git 플러그인#주요 기능|주요 기능]]
- [[Git 플러그인#동기화 설정|동기화 설정]]
- [[Git 플러그인#Git 설정 방법|Git 설정 방법]]
- [[Git 플러그인#Git 플러그인 설정|GIt 플러그인 설정]]

---

## 개요

Git(구 Obsidian Git) 플러그인은 옵시디언 라이브러리를 버전 관리하고 동기화할 수 있는 플러그인입니다. Git은 소프트웨어 개발에서 널리 사용되는 분산 버전 관리 시스템으로, 여러 사용자가 작업하는 프로젝트에서도 변경 사항을 효율적으로 관리할 수 있습니다. Git 플러그인은 이런 이점을 이용해 개인 지식 관리 시스템에도 적용하게 해줍니다.

Plugin Info

|           |                                                        |              |
| --------- | ------------------------------------------------------ | ------------ |
| 플러그인 명    | Git                                                    |              |
| 플러그인 설명   | Github으로 동기화                                          |              |
| 플러그인 분류   |[[데이터관리, 동기화]]([[커뮤니티 플러그인 사전#^022797]])
| Github 링크 | [Github 링크](https://github.com/denolehov/obsidian-git) |              |
| 옵시디언 링크   | [플러그인 링크](obsidian://show-plugin?id=obsidian-git)      |              |
| 별점        | ⭐⭐                                                     |              |

---

## 주요 기능

- **버전 관리**: 노트의 이전 버전을 쉽게 복원하고 변경 사항을 추적할 수 있습니다.
- **백업**: Git 리포지토리를 사용하여 노트의 백업을 생성하고 관리할 수 있습니다.

---

## 동기화 설정

### Git 설정 방법

1. **github.com 가입**
2. **GitHub desktop app 설치**: [https://desktop.github.com/](https://desktop.github.com/) 에서 다운로드 후 설치합니다.
3. 앱을 실행합니다. File 메뉴에서 `New repository`(**Ctrl+N**)를 클릭하거나 `Create a new repository` 버튼을 클릭합니다.

![옵시디언 플러그인/커뮤니티 플러그인](https://blog.kakaocdn.net/dn/dYYehX/btsERzBkHTz/uo0SFrbnqhPKhzPkKsMAqk/img.jpg)

4. 리포지토리의 이름과 경로를 설정합니다. 경로는 옵시디언 Vault의 경로로 설정합니다.

![옵시디언 플러그인/커뮤니티 플러그인](https://blog.kakaocdn.net/dn/bFplEN/btsEF3ktXGV/P9ZXGWrWEb7PnroFGCdOUK/img.jpg)

5. Publish repository를 클릭합니다.  
    ![](https://blog.kakaocdn.net/dn/c2CjR7/btsEGSpk59S/iQc6GLmqw40qJtQSFVh661/img.jpg)
6. 새창이 뜨면 Publish repository를 클릭합니다. (Keep this code private을 체크한 상태여야 비공개로 사용할 수 있습니다.)

![옵시디언 플러그인/커뮤니티 플러그인](https://blog.kakaocdn.net/dn/eieBdd/btsERjSSvD0/TArW0mbeX5xiEoXUd0AKQk/img.jpg)

7. Fetch origin이 잘되면 Github에서 설정은 완료된겁니다.

![옵시디언 플러그인/커뮤니티 플러그인](https://blog.kakaocdn.net/dn/oPam0/btsEKDSCSRI/LhV4aw8Bh4RkNKPscbfAMK/img.jpg)

### Git 플러그인 설정

![옵시디언 플러그인/커뮤니티 플러그인](https://blog.kakaocdn.net/dn/zBSQA/btsFg34Xo7U/yGcyB9VPC6ZxgNzf2vf7X0/img.png)

옵시디언의 git 플러그인 설정에서 `Vault backup interval`을 설정해줍니다. 0으로 설정할 경우, 수동으로 동기화를 진행합니다.
