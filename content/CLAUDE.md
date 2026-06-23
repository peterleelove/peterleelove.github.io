# Infinite Library — Wiki Management Rules

## Project Structure

Personal knowledge wiki.
- `raw/` — Source material. User adds files; Claude reads only. NEVER modify.
- `wiki/` — Processed knowledge. Claude writes and maintains. Flat structure (no subfolders).
- `wiki/index.md` — Master index. Update on every ingest.
- `wiki/log.md` — Work history. Append-only.
- `wiki/context.md` — User's mission/goals. Always read before processing material.

### Raw input types
- Web clippings, news articles, blog posts (.md)
- Notes, ideas, YouTube/podcast summaries
- Text pasted directly in chat

File naming convention: `YYYY-MM-DD_title.md`

---

## Session Start — Always Do This First

1. Read `wiki/context.md` → understand user's mission and perspective
2. Read `wiki/index.md` → understand current wiki state
3. Read last 5 entries of `wiki/log.md` → understand recent context

---

## Wiki Page Schema

All `wiki/` pages must follow this structure. No exceptions.

```
---
title: Title
tags: [tag1, tag2]
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: [raw filename or URL]
---

> [!important] 💡 Key Takeaway
> Based on wiki/context.md mission:
> What can I actually DO with this? How can I apply it? (1~3 sentences, specific)

## Overview
(one paragraph summary)

## Details
(section-by-section breakdown)

## Related Pages
- [[filename]] — one-line reason for connection
```

**Rules:**
- Takeaway must answer "what can I do with this?" — not an abstract summary.
- Every page must have at least 1 `[[wiki-link]]` cross-reference.
- Add backlinks to related existing pages.
- Filenames: Korean or English, no spaces, use `_` (e.g. `AI_agent.md`)

---

## 3 Operation Modes

### 1. Ingest

**Trigger:** "정리해줘", "추가해줘", "넣어줘", or new file found in raw/

**Steps:**
1. Read raw/ file or pasted content
2. Read `wiki/context.md` → set perspective
3. Check `wiki/index.md` for related existing pages
4. Write new wiki page — follow Schema, Takeaway required
5. Update related pages — add cross-references, update `updated` date
6. Update `wiki/index.md` — add new page to index
7. Append to `wiki/log.md`

**Log format:** `## [YYYY-MM-DD] ingest | title`

**Quality standards:**
- Integrate with existing knowledge (Karpathy-style), not just summarize
- If new material conflicts with existing content, mark with "⚠️ update"
- One source can and should update multiple related pages

---

### 2. Query

**Trigger:** user asks a question or requests analysis/comparison

**Steps:**
1. Search `wiki/index.md` for relevant pages
2. Read relevant wiki pages
3. Reference raw/ source if needed
4. Answer with source links (wiki page links)
5. If answer contains new insight, suggest saving as new wiki page

**Log format:** `## [YYYY-MM-DD] query | question summary`

---

### 3. Lint

**Trigger:** "건강검진 해줘", "위키 점검해줘", "lint 해줘"

**Check items:**
- [ ] Broken `[[wiki-link]]` — does target file exist?
- [ ] Orphan pages — pages with no inbound links
- [ ] Missing Takeaway — pages without callout block
- [ ] Missing from index — files in wiki/ not listed in index.md
- [ ] Cross-reference opportunities — same concept in multiple pages but not linked
- [ ] Content conflicts — different pages describing same fact differently

**Steps:** Present fix list → get user confirmation → execute fixes

**Log format:** `## [YYYY-MM-DD] lint | done (N fixes)`

---

## Cross-Reference Rules

- If the same concept appears in 2+ pages, always link with `[[filename]]`
- When adding a new page, add backlinks in related pages' "Related Pages" section
- Link format: `[[filename]]` or `[[filename|display text]]`
- More cross-references is always better. Be generous.

---

## index.md Format

```markdown
# Wiki Index

> Total: XX pages | Last updated: YYYY-MM-DD

## 🤖 AI & Tech
- [[filename]] — one-line summary

## 💼 Business & Startup
...
```

Categories: 🤖 AI & Tech / 💼 Business & Startup / 📈 Marketing & Growth / 💰 Economy & Investment / 🌏 Philippines & Overseas / 🏠 Real Estate / 📚 Learning & Knowledge / ⚙️ Tools & Workflow

---

## log.md Format

Append-only. Newest entry at top.

```markdown
## [YYYY-MM-DD] mode | title
- Summary: what was done
- Created/updated pages: [[page]], [[page2]]
```
