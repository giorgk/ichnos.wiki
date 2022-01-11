# Getting started with Ichnos
The following is a list of guides on how to prepare the input files run the simulations and read the results.

In the following examples we use matlab for processing the files. This guide assumes familiarity with matlab. In some cases we take advantage of the powerful ways that data can be organized in structures. The matlab code is given without detailed explanation on the matlab commands.

There are two support structures for the velocity data.
The __Cloud__ structure and the __Mesh__ structure. The __Cloud__ structure assumes that the velocity data points is a cloud of points. The __Mesh__ structure assumes that the velocity points are defined on a finite element mesh structure.

The input data depend on the structure type. Here we have grouped the data preparation into these two categories

## Cloud
The data preparation is slightly different depending on the number of processors used.
### Examples based on C2VSim
- [C2VSim single processor](https://github.com/giorgk/ichnos/wiki/C2VSIM-single-processor)

:x: I've found an error in the C2VSim simulation setup therefore the following guides have to be updated :x:
- [C2VSim multi processor](https://github.com/giorgk/ichnos/wiki/C2VSIM-multi-processor)
- [C2VSim Coarse Grid (Based on IWFM3.02)](https://github.com/giorgk/ichnos/wiki/C2VSim-Coarse-Grid) (Coming soon).

### Examples based on CVHM
- [CVHM multi processor](https://github.com/giorgk/ichnos/wiki/CVHM-(multi-processors)) (Coming soon)

### Examples using our AMR simulation code [NPSAT](https://github.com/UCD-GW-Nitrate/npsat_engine)

## Mesh
For the mesh structure type Ichnos supports three types of interpolation.

1. __Element__ The velocity is constant within the elements
2. __Node__ The velocity is defined on the corners of the elements
3. __Face__ The velocity is defined on the faces of the elements.

The following three tutorials show how to prepare the files for each type. In all cases we use the C2VSim fine grid model.

:x: I've found an error in the C2VSim simulation setup therefore the following guides have to be updated :x:
- [Element Interpolation example](https://github.com/giorgk/ichnos/wiki/C2VSim-Element-Mesh)
- [Node Interpolation example](https://github.com/giorgk/ichnos/wiki/C2VSim-Node-Mesh)
- [Face Interpolation example](https://github.com/giorgk/ichnos/wiki/C2VSim-Face-Mesh)

