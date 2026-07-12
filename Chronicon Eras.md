```dataview
TABLE WITHOUT ID
  key as Era,
  length(rows) as "Years",
  min(rows.year_astronomical) as "From",
  max(rows.year_astronomical) as "To"
FROM #chronicon/year
GROUP BY era
SORT key ASC
```