# Domain
## Outline
The outline can be defined by a number of polygons. The polygons can describe areas inside or outside (e.g.) holes the domain.
The format of the file is the following
```
n1 INOUT
X1 Y1
X2 Y2
. .
. .
Xn1 Yn1
n2 INOUT
X1 Y1
X2 Y2
. .
. .
Xn2 Yn2
. .
. .
```
where `n1 n2` etc is the number of vertices of the polygon to follow and INOUT is 1 if the polygon describes area of the domain or 0 if its a hole.
Then n lines follow with the X and Y coordinates.

This pattern is repeated for all the polygons that the outline consist of.
** It is recommended to keep the outline as simple as possible**.      

## Top and Bottom

## ProcessorPolys and ExpandedPolys

## AttractFile

