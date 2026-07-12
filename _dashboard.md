---
tags: [chronicon/dashboard]
---

# Chronicon Dashboard

## Quick navigation
- [[Chronicon Master Index]]
- [[Chronicon Master Index|All years]]
- [[Chronicon before the flood]]
- [[Chronicon after the flood]]
- [[BCE Years]]
- [[CE Years]]
- [[Chronicon Nemesis Events|Nemesis events]]

- 


## By tag

```dataview
TABLE WITHOUT ID
  tag as Tag,
  length(rows) as Notes
FROM #chronicon/year
FLATTEN file.tags as tag
WHERE contains(tag, "chronicon/")
GROUP BY tag
SORT tag ASC