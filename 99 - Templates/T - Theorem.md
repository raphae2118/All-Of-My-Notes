---
type: Theorem
course: <% (function() { let f = tp.file.find_tfile('Session Variable'); if(f) { let c = app.metadataCache.getFileCache(f); if(c?.frontmatter?.course) return c.frontmatter.course; } return 'Unassigned'; })() %>
chapter: <% (function() { let f = tp.file.find_tfile('Session Variable'); if(f) { let c = app.metadataCache.getFileCache(f); if(c?.frontmatter?.chapter) return c.frontmatter.chapter; } return 'Unassigned'; })() %>
tags:
created: <% tp.date.now("Do MMMM YYYY") %>
reviewed: false
prev: "<% (tp.config.active_file && tp.config.active_file.path !== tp.file.path(true)) ? `[[${tp.config.active_file.basename}]]` : (() => { const p = app.workspace.getLastOpenFiles().find(x => x !== tp.file.path(true)); const f = p ? app.vault.getAbstractFileByPath(p) : null; return f ? `[[${f.basename}]]` : ''; })() %>"
next:
---

## <% tp.file.title %>

## נוסח המשפט
 - #### תנאים
 - #### טענה
 - #### מוטיבציית הוכחה
 
### מאיפה זה בא
### לאן זה הולך


