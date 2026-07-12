```dataview
TABLE WITHOUT ID
  link(file.name, title) as Year,
  year_bce as "BCE",
  am as "AM",
  nemesis_cataclysm as "Nemesis"
FROM #chronicon/year
WHERE nemesis_cataclysm
SORT nemesis_cataclysm ASC
```