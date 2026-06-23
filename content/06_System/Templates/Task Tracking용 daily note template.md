### Wiseman says,

<% tp.web.daily_quote() %>

​

<% tp.file.include("[[Daily Note/" + tp.date.now("YYYY-MM-DD", -1, tp.file.title, "YYYY-MM-DD") + "#Projects]]") %>

### What I need to do today

- [x]

***

### Not done yet

```dataviewjs

dv.taskList(dv.pages('-"Templates"').file.tasks

.where(t => !t.completed && !t.text.includes("@frank") &&

!t.text.includes("#task")

))

```

***

### Make me calm

<% tp.web.random_picture("720") %>