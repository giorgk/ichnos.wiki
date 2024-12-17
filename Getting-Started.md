# Getting started with Ichnos
The following is a list of guides on how to prepare the input files, run the simulations and read the results.

In the following examples we use matlab for the file preparation. These guides assume familiarity with matlab. In some cases we take advantage of the powerful ways that data can be organized in structures. The matlab code is given without explanation on the matlab commands.

There are two support main structures for the velocity data.
The __CLOUD__ structure and the __MESH2D__ structure. The __CLOUD__ structure assumes that the velocity data points is a cloud of points. The __MESH2D__ structure assumes that the velocity points are defined on a finite element mesh or grid structure. 

:information_source:Note   
The __MESH2D__ can be used for the cases where the 3D mesh is created by extruding in the vertical direction a 2D mesh.

The input data depend on the structure type. Here we have grouped the data preparation into these two categories

# Simple examples
First we have prepared an example that shows how to prepare the input files for a simple hypothetical domain where the velocity data are not derived by a numerical simulation code but from a random noise.

The first example shows the preparation of input files for the `CLOUD` and `MESH2D` with `NODE` and `ELEMENT` interpolation

- [Simple Example](https://github.com/giorgk/ichnos/wiki/Simple-Example)

The second example focuses on the `FACE` interpolation with `MESH2D`

- [Simple Face Example](https://github.com/giorgk/ichnos/wiki/Simple-Face-Example)


# Examples based on groundwater numerical codes


## CLOUD
The data preparation is slightly different depending on the number of processors used.
### Examples based on C2VSim
- [C2VSim on a single processor or as threaded (steady and transient)](https://github.com/giorgk/ichnos/wiki/C2VSIM-single-processor)

- [SVSim on a single processor (steady and transient)](https://github.com/giorgk/ichnos/wiki/SVSim-cloud)

- [C2VSim on multi processors](https://github.com/giorgk/ichnos/wiki/C2VSIM-multi-processor)
<!-- - :construction: [C2VSim Coarse Grid (Based on IWFM3.02)](https://github.com/giorgk/ichnos/wiki/C2VSim-Coarse-Grid) (Coming soon). -->

<!-- ### Hypothetical example (Coming soon)
- :construction: [Based on Modflow simulation]()
- :construction: [Based on AMR simulation code]()

### Examples based on CVHM (Coming soon)
- :construction: [CVHM multi processor](https://github.com/giorgk/ichnos/wiki/CVHM-(multi-processors)) -->


## MESH2D
For the MESH2D structure type Ichnos supports three types of interpolation.
1. __Element__ The velocity is constant within the elements
2. __Node__ The velocity is defined on the corners of the elements
3. __Face__ The velocity is defined on the faces of the elements.
### Examples based on C2VSim
- [C2VSim on a single processor or as thread](https://github.com/giorgk/ichnos/wiki/C2VSim-Element-Mesh)
- [C2VSim on multi processors](https://github.com/giorgk/ichnos/wiki/C2VSim-MESH2D-Element-Multi-processor)
<!-- - :construction: [C2VSim using face interpolation](https://github.com/giorgk/ichnos/wiki/C2VSim-Element-Mesh) (TODO) -->

### Examples based on Hydrogeosphere/Tecplot
- [Based on a Hydrogeosphere Simulation](https://github.com/giorgk/ichnos/wiki/HGS-example)
<!-- - [C2VSim Tecplot output]() -->

### Face Interpolation example
Among all interpolation options that are available at Ichnos the `FACE` interpolation is probably the most difficult to prepare. It is highly recommended to go through the [Simple Face Example](https://github.com/giorgk/ichnos/wiki/Simple-Face-Example) before delving into the following Modflow based example


 - [Hypothetical Modflow](https://github.com/giorgk/ichnos/wiki/Modflow-example)</br> This example is based on a hypothetical modflow simulation and shows how to read the Modflow velocity and prepare the Ichnos input files.   

### Examples based on CVHM2 (Modflow)
- [Element interpolation](https://github.com/giorgk/ichnos/wiki/CVHM2-element-single-proc)



_______________________
<!-- (OUTDATED)

The following three tutorials show how to prepare the files for each type. In all cases we use the C2VSim fine grid model.

- [Element Interpolation example](https://github.com/giorgk/ichnos/wiki/C2VSim-Element-Mesh)
- [Node Interpolation example](https://github.com/giorgk/ichnos/wiki/C2VSim-Node-Mesh)

:x: I've found an error in the C2VSim simulation setup therefore the following guide has to be updated :x:
- [Face Interpolation example](https://github.com/giorgk/ichnos/wiki/C2VSim-Face-Mesh)
 -->
