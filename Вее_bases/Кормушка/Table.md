```dataview
TABLE
dateformat(date, "yyyy-MM-dd") AS date,
time,
place,
beekeeper,
update,
foto,
video,
bee,
start_time,
return_time,
coordinates,
info
FROM "Feeder"
SORT date ASC

```