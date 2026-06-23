---
cssclasses:
  - dashboard
banner: "![[갤럭시 와일드.jpeg]]"
bammer_x: "0.5"
banner_y: "0"
---
 ## multi-column
>> [!note]
>> #### 지금도 늦지않았다.
>> 지금부터라도 나의 제2의 두뇌를 만들어나가보자.
>^note
---


>> [!done|wide-3] - 최근 노트
>> #### 최근 수정한 노트
>>  ```dataview
>>  list
>>  from "inbox"
>> sort file.mtime desc
>>  limit 5
>>  ```
---

>> [!todo|wide-3]- to do
>> #### 오늘 할일
>> ```tasks
>> due today
>> hide backlink
>> hide due date
>> hide edit button
>> ```


## 영화
- -🎥 영화_완료
	- [[리뷰_영화_20세기 소녀]]
- -📹볼 영화
	- [[리뷰_영화_도그데이즈]]

## 학습
- 💻 코딩 공부
	- [[임베드 파일(Embed files)]]
	- [[프론트매터]]
- 💜 Obsidian
	- [[두 번째 뇌(Second Brain) 구축하기]]
	- [[MOC(Maps of Content)의 개요와 활용법]]

## Vault Info
- 🗄️ Recent file updates
 `$=dv.list(dv.pages('').sort(f=>f.file.mtime.ts,"desc").limit(4).file.link)`
- 🔖 Tagged:  favorite 
 `$=dv.list(dv.pages('#favorite').sort(f=>f.file.name,"desc").limit(4).file.link)`
- 〽️ Stats
	-  File Count: `$=dv.pages().length`
	-  Personal recipes: `$=dv.pages('"Family/Recipes"').length`


[!multi-column]
>> [!blank-container]
>> ## Backlog 🚧
>> ```dataview
>>  TABLE WITHOUT ID link(file.link, title) AS "File",
>>    bar AS "Status" FROM #todo OR #backlog AND !#dailynote AND -"templates" SORT file.ctime LIMIT 10
>> ```
>
>> [!blank-container]
>> ## Recently Created 🐣
>> ```dataview
>>  TABLE WITHOUT ID link(file.link, title) as "File", length(file.inlinks) AS "Mentions"
>>  FROM "" SORT file.ctime DESC LIMIT 10
>> ```
>
>> [!blank-container]
>> ## Review ⬅️
>> ```dataview
>>  TABLE WITHOUT ID link(file.link, title) AS "File", sr-due as "Due" FROM #review WHERE sr-due <= date(today) SORT sr-due LIMIT 10
>> ```
