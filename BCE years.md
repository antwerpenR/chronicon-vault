
###`BCE Years.md` and`CE Years.md`
```dataview
TABLE WITHOUT ID
  link(file.name, title) as Year,
  am as "AM",
  year_astronomical as "Astro Yr"
FROM #chronicon/bce
SORT year_astronomical ASC