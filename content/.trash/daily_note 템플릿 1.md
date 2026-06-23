---
date_daily: 2026-06-22
tags:
  - daily
  - planner
exercise: false
achivement:
---
`<% tp.file.title.slice(0,10) %>




<%*
    const currentMoment = moment(tp.file.title, "YYYY-MM-DD");
    tR += '❮ ';
    tR += '[[' + currentMoment.format('YYYY|YYYY년') + ']]' + ' / ';
    tR += '[[' + currentMoment.format('YYYY-MM|MM월') + ']]' + ' / ';
    tR += '[[' + currentMoment.format('gggg-[W]ww') + '|' + currentMoment.format('ww[주]') + ']]';
	tR += ' ❯';
	tR += '\n';
    tR += '❮❮ ';
    currentMoment.add(-1,'days');
    tR += '[[' + currentMoment.format('YYYY-MM-DD(ddd)') + ']]' + ' | ';
    currentMoment.add(1,'days');
    tR += currentMoment.format('YYYY-MM-DD(ddd)') + ' | ';
    currentMoment.add(1,'days');
    tR += '[[' + currentMoment.format('YYYY-MM-DD(ddd)') + ']]';
    currentMoment.add(-1,'days');
    tR += ' ❯❯';
%>

### 할 일 추가하기



### 오늘 완료한 일
```tasks
done <% tp.file.title.slice(0,10) %>
```

### 오늘 작성한 노트
```dataview 
List FROM "" 
WHERE file.cday = date("<% tp.date.now('YYYY-MM-DD') %>") 
SORT file.ctime desc
```
 

### 오늘 수정한 노트
```dataview 
List FROM "" 
WHERE file.mday = date("<% tp.date.now('YYYY-MM-DD') %>") 
SORT file.mtime desc
```
