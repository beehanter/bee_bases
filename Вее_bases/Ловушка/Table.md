```dataview
TABLE
dateformat(date, "yyyy-MM-dd") AS date,
place,
beekeeper,
tree,
height,
letok_orient,
letok_forma,
coordinates,
foto,
video,
track,
info
FROM "Ловушка"
SORT file.name ASC

```