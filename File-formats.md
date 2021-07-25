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
The top and bottom function are cloud of points. It is possible to define top and bottom as separate functions or as one function

If top and bottom are separate function the two files are needed with the following format
```
X1 Y1 V1
X2 Y2 V2
.  .  .
.  .  .
```
where X and Y are the coordinates of the cloud points and V is the elevation value.

If top and bottom is defined on the same file the only one file is needed with the following format
```
X1 Y1 T1 B1
X2 Y2 T2 B2
.  .  .  .
.  .  .  .
```
where T is the top and B the bottom elevation defined on point (X,Y). In that case Bottom options should left blank.

The second option is more efficient.

## ProcessorPolys and ExpandedPolys
The format for both files is the same
```
Nproc
ID1 n1
X1 Y1
X2 Y2
. .
. .
Xn1 Yn1
ID2 n2
X1 Y1
X2 Y2
. .
. .
Xn2 Yn2
. .
. .
```
where `Nproc` is the number of processors to use in the simulation
ID is the processor id which spans from `0 - Nproc-1`. n is the number of vertices to follow

## AttractFile
The attractors are described as vertical lines. The file format is
```
X1 Y1 T1 B1
X2 Y2 T2 B2
.  .  .  .
.  .  .  .
```
where X Y are the horizontal coordinates and T and B is the start and end of the line. This is used for well type attractors where T and B corresponds to the top and bottom of the screen length respectively

# InputOutput
## ParticleFile
The format of the particle file is the following
```
Eid Sid X Y Z
.   .   . . .
```
where `Eid` is the entity id, `Sid` is the streamline id, `x, y, z` are the coordinates of the initial particle location. The entity id is a way to group particles. For example all particles release from a certain elevation or subregion can have the same id. The Sid is a unique number within the Eid group. Therefore during particle tracking the pair Eid-Sid must define a single particle. If not the algorithm will never be able to catch it and the results will be weird.

Lines that start with `#` are comments. Empty lines are not allowed.

## WellFile
The well file has the following format:
```
Npart Nppl rad
Eid X Y T B
.   . . . .
```
where the first line consist of three parameters. `Npart` is the number of particles to release per well, `Nppl` is the number of particles per layer and `rad` is the distance from the well where the particles will be released. It is assumed that each well is a different entity and the streamline ids Sid will span from `0 - Npart-1` 


# Velocity
## Steady state
The format of the steady state velocity file is relatively simple as follows
```
X Y Z PROC VX VY VZ CONST DIAM RATIO
```
where:
 
`X Y Z`: are the coordinates of the point

`PROC`: is the id of the processor that owns the point. Note that each file list a number of points around the processor that are owned by other processors. However each processor should be aware if actually owns the point or not.

`VX VY VZ`: are the components of the velocity.

`CONST`: This is not used but has to be present. Just put 0 for all points.  If the files are prepared with the [redist](https://github.com/giorgk/redist) then this is the original processor id which does not affect the simulation anyway.

`DIAM`: In numerical simulations each velocity point corresponds to a cell or an element. This is the horizontal maximum distance between the element vertices.

`RATIO`: Is the ratio between DIAM and the average thickness of the element.

