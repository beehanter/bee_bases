```dataview
TABLE
dateformat(дата, "yyyy-MM-dd") AS дата,
участок,
пчеловод,
дерево,
материал,
type,
height,
letok_orient,
diametr_out,
diametr_in,
height_koloda,
координаты,
foto,
video,
track,
осмотр,
info
FROM "Дупло"
SORT file.name ASC

```