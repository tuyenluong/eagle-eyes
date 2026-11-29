---
Creation_date: <% tp.file.creation_date() %>
Modification_date: <% tp.file.last_modified_date("dddd Do MMMM YYYY HH:mm:ss") %>
Indexes:
---

```dataview
table Creation_date, Modification_date
from [[<% tp.file.title %>]] sort Creation_date DESC
```
