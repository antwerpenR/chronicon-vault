TABLE WITHOUT ID
  link(file.name, title) as Year,
  am as AM,
  before_flood as "Before Flood",
  after_flood as "After Flood"
FROM #chronicon/year
WHERE before_flood OR after_flood
SORT year_astronomical ASC