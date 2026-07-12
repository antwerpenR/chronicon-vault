---
tags: [chronicon/era]
---

# Before the Flood

Years from creation to the Flood, i.e. AM 1–1656.

```dataview
TABLE WITHOUT ID
  link(file.name, title) as Year,
  am as "AM",
  before_flood as "Before Flood"
FROM #chronicon/year
WHERE am <= 1656
SORT am ASC