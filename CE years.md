```dataview
TABLE WITHOUT ID
  link(file.name, title) as Year,
  am as "AM",
  year_astronomical as "Astro Yr"
FROM #chronicon/ce
SORT year_astronomical ASC
```