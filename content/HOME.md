---
cssclasses:
  - dashboard
banner: "![[갤럭시.jpg]]"
banner_y: 0.38
---

# Infinite Library

> [!multi-column]
>
>> [!blank-container]
>> ##### 📚 Knowledge
>> - [[_Index_of_AI|AI & 기술]]
>> - [[_Index_of_Marketing|마케팅]]
>> - [[_Index_of_Economy|경제]]
>> - [[_Index_of_Obsidian|Obsidian]]
>> - [[_Index_of_Language|언어 · 영어]]
>> - [[_Index_of_Blog|블로그]]
>> - [[_Index_of_Word|단어 · 표현]]
>>
>> ##### 💼 Projects
>> - [[_Index_of_Business|🇵🇭 필리핀 비즈니스]]
>> - [[_Index_of_Real_estate|🏠 부동산]]
>> - [[_Index_of_Inbox|📥 Inbox]]
>
>> [!blank-container]
>> ##### 📅 Journal
>> - [[_Index_of_Daily|일간 노트]]
>> - [[_Index_of_Weekly|주간 리뷰]]
>> - [[_Index_of_Monthly|월간 리뷰]]
>> - [[_Index_of_Tasklist|할 일 목록]]
>>
>> ##### 🎬 Reviews
>> - [[_Index_of_Movie|영화]]
>> - [[_Index_of_Books|도서]]
>>
>> ##### ⚙️ System
>> - [[_Index_of_Templates|템플릿]]
>> - [[_Index_of_Omnivore|Omnivore]]

---

> [!multi-column]
>
>> [!abstract]+ 🕐 최근 수정
>> ```dataview
>> TABLE WITHOUT ID
>>   file.link AS "노트",
>>   dateformat(file.mtime, "MM-dd HH:mm") AS "수정"
>> FROM "" AND !".trash" AND !"System" AND !".obsidian" AND !"banner"
>> WHERE file.name != "HOME" AND !contains(file.name, "_Index_of_") AND !contains(file.name, "infinite library")
>> SORT file.mtime DESC
>> LIMIT 8
>> ```
>
>> [!todo]+ ✅ 할 일
>> ```tasks
>> not done
>> sort by due
>> hide backlink
>> hide due date
>> hide edit button
>> hide priority
>> limit 10
>> ```
>
>> [!done]+ 🎬 최근 리뷰
>> ```dataview
>> TABLE WITHOUT ID
>>   file.link AS "제목",
>>   star AS "⭐",
>>   watch_date AS "날짜"
>> FROM "Reviews"
>> WHERE watch_date != null OR star != null
>> SORT file.mtime DESC
>> LIMIT 8
>> ```
