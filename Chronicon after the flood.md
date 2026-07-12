```dataview
TABLE WITHOUT ID
  link(file.name, title) as Year,
  am as AM,
  year_astronomical as Astro,
  after_flood as "After Flood"
FROM #chrono/post-diluvian
SORT year_astronomical ASC
```