```dataview
TABLE WITHOUT ID
  link(file.name, title) as Year,
  year_astronomical as Astro,
  am as AM,
  before_armageddon as BA,
  before_flood as BF,
  after_flood as AF,
  nemesis_cataclysm as Nemesis,
  phoenix_year as Phoenix,
  capture_of_luna as Luna,
  anno_pyramid as Pyramid,
  usa_ephraim as "USA Ephraim",
  jewish_calendar as Jewish,
  has_index as Idx
FROM #chronicon/year
SORT year_astronomical ASC
```