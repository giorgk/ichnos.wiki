Welcome to the Ichnos wiki!

Here you can find all the information to run Ichnos.

The following sections describe the available options of [model](https://github.com/giorgk/ichnos/wiki#model-configuration-file) and [velocity](https://github.com/giorgk/ichnos/wiki#velocity-configuration-file) configuration files.

To get started with Ichnos check the [Getting Started](https://github.com/giorgk/ichnos/wiki/Getting-Started) which contains a few guides about how to prepare the input files, run the tracking simulation and read the results.

# Run Ichnos
The following is a list of input arguments to Ichnos executable.
* -v : prints the version and exits.
* -h : prints the list of options and exits.
* -c config.ini : Runs the model using the parameters described in the config.ini file.
* -g : Runs the model with the goal to assemble the particles from the various files. This is used as a second step in multiprocessing simulations.
* -n `Nproc`: This is required during the gather mode. `Nproc` is the number of processors used in particle tracking. 
* -i `Niter` : This is required during the gather mode. `Niter` is the number of iterations.


# Configuration files
The configuration files are all ASCII. 
While any extension works, it is recommended to use the extension `*.ini` because the configuration file uses the `*.ini` format and most editors know how to display the files in a readable format.

There are two important configuration files. The [model configuration file](https://github.com/giorgk/ichnos/wiki#model-configuration-file) which sets the parameters for the particle tracking options, the description of the domain, the input output files etc. The second file is the [velocity configuration file](https://github.com/giorgk/ichnos/wiki#velocity-configuration-file) which sets all the data to describe the velocity field.

# Model Configuration file
The file is divided into several sections. The sections can be listed in any order. To set a section use the following format
```
[sectionName]
```
Lines that start with `#` are ignored and can be used for comments.

_Not all the options are mandatory but most of them are. Options that expect strings as input e.g. filenames can be empty. However, the options that take scalar values but they are not required, they should either not be listed at all or if they are listed should have dummy values._

## Section Velocity
The Velocity section contains the following options
- **XYZType**: Defines the type of the structure that supports the velocity. Typically, the velocity is defined on points or elements or faces etc. At this point there are 2 types avaliable:
    * __CLOUD__: This represents a cloud of points where the velocity is defined, without any further information about how the points are connected.
    * __IWFM__: (_NOT FULLY DEBUGGED_) This corresponds to IWFM type of velocity field where the velocity is defined on the barycenters of the elements and it is constant within each element.
- **Type**: Defines the velocity type. It must be a keyword from the following:
    * __STEADY__: This for steady state velocity fields.
    * __TRANS__: This is used for transient state velocity fields.
    * __STOCH__: This is a used for stochastic velocity type (Experimental).
- **ConfigFile**: This is velocity configuration file. Similarly to the main configuration file it is recommended to use the extension *.ini. 

The section should look like the following:
```
[Velocity]
XYZType = CLOUD
Type = STEADY
ConfigFile = path\to\velocityConfig.ini
```

## Section Domain
This section sets options about the domain of the flow field

Since Ichnos was developed with groundwater flow fields in mind, it is assumed that the flow domains are defined by a horizontal polygon along x and y.
The vertical boundaries are defined as top and bottom 2D functions.

Requires the following options
- **Outline**: The file name that contains the information of the horizontal polygon. The format of the file is described [here](https://github.com/giorgk/ichnos/wiki/File-formats#outline).
- **TopFile**: This is the file name that contains the information for the top boundary of the domain. The format is described [here](https://github.com/giorgk/ichnos/wiki/File-formats#top-and-bottom).
- **TopRadius**: The search radius for the top elevation function. The top and bottom elevation functions are defined as a cloud of 2D points. To calculate the top or bottom elevation, Ichnos finds all the points of the cloud within the search radius and performs inverse distance weighted interpolation.
- **TopPower**: Is the power of the IDW interpolation. The default value of 3 is a good choice. The higher the power is, the closer to nearest neighbor the interpolation will be. Yet, lower values are not recommended.
- **BottomFile**: This is identical to the **TopFile** option. However it is possible to leave this blank if both top and bottom functions are defined on the same cloud points. See details [here](https://github.com/giorgk/ichnos/wiki/File-formats#top-and-bottom)
- **BottomRadius**: same as **TopRadius** but for the bottom function. If both top and bottom functions are defined on the same cloud of points set the same value as TopRadius.
- **BottomPower**: same as **TopPower** but for the bottom function. If both top and bottom functions are defined on the same cloud of points set the same value as TopPower.
- **ProcessorPolys**: If more than one processor is used for the simulation this file describes the boundaries of the processor domains. The format is described [here](https://github.com/giorgk/ichnos/wiki/File-formats#processorpolys-and-expandedpolys)
- **ExpandedPolys**: If more than one processor is used for the simulation this file describes extended boundaries. These are essentially the ProcessorPolys expanded by a buffer distance which allows the particles to change processors more smoothly. The format is described [here](https://github.com/giorgk/ichnos/wiki/File-formats#processorpolys-and-expandedpolys)

The section should look like the following:
```
[Domain]
Outline = path\to\outline.ich
TopFile = path\to\topfunc.ich
TopRadius = 300
TopPower = 3
BottomFile = path\to\bottomfunc.ich
BottomRadius = 500
BottomPower = 3
ProcessorPolys = path\to\proc_subdomains.ich
ExpandedPolys = path\to\exp_subdomains.ich
```

## Section StepConfig
The step configuration options are the following:
- **Method**: This sets the method to calculate the next step. Valid options are:
    - Euler: The most simple/faster but not so accurate Euler method. Requires 1 velocity calculation per step but the step size has to be quite small. This is also recommended for transient state velocity fields where the step size is very small.
    - RK2: 2nd order Runge-Kutta. Requires 2 velocity calculations per step.
    - RK4:  4nd order Runge-Kutta. Requires 4 velocity calculations per step. Its more time-consuming but the step can be a bit larger.
    - RK45: Adaptive Runge-Kutta. Requires 6 velocity calculations per step. Adapts the step according to the error. If the error is small can take larger steps. If the error is large reduces the step and reevaluates. It's more advance but requires more parameter to configure.
- **Direction**: Defines the direction of tracing.  Negative values indicate backward tracing and positive values (including 0) indicate forward particle tracking.
- **StepSize**: The length of the step size. In case of RK45 this is only the initial step.
- **StepSizeTime**: The length of the step size in time units.
- **nSteps**: The number of steps to take within the area of influence of the closest point.
- **nStepsTime**: The number of steps to divide the time steps. This is meaningful in transient state velocity fields.  
- **minExitStepSize** When the particles are about to exit the domain it's a good practice to reduce the step. This is particularly important for the RK45 where the step can get quite large. This set the maximum step size when the particle is about to leave the domain.

See also the [Step Control](https://github.com/giorgk/ichnos/wiki/Step-control) section for additional discussion regarding the step size configuration.

The section should look like the following:
```
[StepConfig]
Method = Euler
Direction = -1
StepSize = 50
StepSizeTime = 50
nSteps = 4
nStepsTime = 2
minExitStepSize = 0.1
```
## Section AdaptStep
This is a list of parameters to further configure the step size when the adaptive method RK45 is selected. These are all ignored for the other methods

- **MaxStepSize**: This is the maximum step size. Even if the error is very small the step will never get greater than this
- **MinStepSize**: This is the minimum step size. Even if the error is greater than the tolerance the step will not get any smaller. If the error is greater than tolerance and the step size is already minimum the algorithm will print a warning and continue by accepting the new point regardless of the error.
- **increasRatechange** When the error is small and the step size can increase this is the maximum allowable increase (DOUBLE CHECK THAT)
- **limitUpperDecreaseStep** 
- **Tolerance** If the error is less than the tolerance the step size increases. If the error is higher than the tolerance the step size decreases

The section should look like the following:
```
[AdaptStep]
MaxStepSize = 15
MinStepSize = 0.1
increasRatechange = 1.5
limitUpperDecreaseStep = 0.75
Tolerance = 0.1
```

## Section StoppingCriteria
The following is a list of stopping criteria to avoid the algorithm run forever if the particles are stuck somewhere for example
- **MaxIterationsPerStreamline**: Maximum number of step per streamline.
- **MaxProcessorExchanges**: Maximum number of times a particle is allowed to change processors.
- **AgeLimit**:If the particle exceed this limit stop particle tracking. Negative means no limit.
- **Stuckiter**: Every time step the code calculates the bounding box of the streamline. The bounding box should always expand. If for a consecutive number of iterations there is no expansion of the bounding box the particle tracking stops.
- **AttractFile**: If we want the particles to stop near some features of the domain such as wells we can define a list of attractors which have the property to attract the particles and terminate their paths. Currently, only wells can be defined as attractors. The format for the attractors file is described [here](https://github.com/giorgk/ichnos/wiki/File-formats#attractfile). This should be left black if no attractors are needed.
- **AttractRadius**: If the particle approach any attractor closer that this distance it will terminate particle tracing.

The section should look like the following:
```
[StoppingCriteria]
MaxIterationsPerStreamline = 1000
MaxProcessorExchanges = 50
AgeLimit = 100
Stuckiter = 10
AttractFile = path\to\atractfile.ich
AttractRadius = 30
```  

## Section InputOutput
This is a list of options that define the input particles and the output files

- **PartilceFile**: A file with the initial position of the particles. The format is described [here](https://github.com/giorgk/ichnos/wiki/File-formats#particlefile)
- **WellFile**: Instead of setting the particles we can set the locations of the well screen and let the code generate the initial particle locations around the well screen. The format of the file is described [here](https://github.com/giorgk/ichnos/wiki/File-formats#wellfile)
- **OutputFile**: This is a prefix for the output files
- **ParticlesInParallel**: Lets suppose that you want to run 1 million particles. Running them at once will produce a huge output file. Instead, one can set how many particles to run simultaneously (in practice this is not simultaneously) and print one output file for a group of N particles.
- **GatherOneFile** 

The section should look like the following:
```
[InputOutput]
PartilceFile = path\to\particles.ich
WellFile = path\to\wells.ich
OutputFile = path\to\out_prefix_
ParticlesInParallel = 5000
GatherOneFile = 0
```

## Section Other
The parameters that cannot fit to any category are specified under this section.
- **Version**: This is the version number of the executable. As the code evolves each version may have different parameter options. To make sure that there is no mismatch between input files and executables the code test if the version specified here is the correct one.
- **Nrealizations**: This is the number of realizations. It is used in stochastic simulations.

 
# Velocity configuration file
The velocity configuration file depends on the type of the velocity.

Similar to the model configuration file this file is split into sections

## Section Velocity
The first 3 options define the name of the file that the velocity is printed. Depending on the type of velocity field the naming convention and the format of the files are slightly different.

### Steady state
- ASCII & HDF format

For steady state the velocity files contains both the XYZ coordinates and other point info as well as the velocity. The filename should strictly follow the naming convention: `Prefix_#####.ext` e.g. `examp1_v2_new_0000.vel` or `example1__004.ich`. The format of the velocity file for the steady state is given [here](https://github.com/giorgk/ichnos/wiki/File-formats#velocity)

### Transient state
- ASCII format

For transient state velocity fields the point coordinates and the velocities are printed into different files. The file with the XYZ data should have the format `Prefix_XYZ_#####.ext` while the velocity is printed into 3 different files with filename format `Prefix_VX_#####.ext`, `Prefix_VY_#####.ext` and `Prefix_VZ_#####.ext` for the x, y, z component of velocity respectively.

-HDF5 format

In HDF5 format all the data are printed into one file under different dataset names. Therefore, the filename of the velocity should be similar to the steady state case `Prefix_#####.ext`.


- **Prefix**: This is the prefix of the velocity files. It can also be the full path if the files live in a different folder. The prefix in the above examples are `examp1_v2_new_` and `example1__` respectively.
- **LeadingZeros**: The second part of the velocity name is the processor id. For single processor simulations this should be always 0. This parameter controls the length of the number. For the examples above this should be set to 4 and 3 respectively.
- **Suffix**: This is the extension of the file. It can be anything such as .txt, .dat, .vel, .ich etc. for HDF5 the suffix should always be `.h5` (lower case)
- **Type** Defines the velocity type. It must be a keyword from the following:
    * __STEADY__: This is for steady state velocity fields.
    * __TRANS__: This is used for transient state velocity fields.
    * __STOCH__: This is a used for stochastic velocity type (Experimental).
    
    Note that this parameter is also defined on the model configuration file. Both files should have the same type.
- **TimeStepFile**: The name of the file which contains the time steps.
- **TimeInterp**: Interpolation time between the time steps. Valid options are :
    * __NEAREST__: During a time step the velocity is constant. Between `t1` and `t2` the velocity is set equal to `v1`.
    * __LINEAR__: The velocity is linearly interpolated between the time steps. 
- **RepeatTime**: This is a double number that corresponds to the units of the time step file. In transient velocity fields the simulation range is limited. For example C2VSim is around 40 years. Given that the groundwater velocities are rather slow, 40 years are almost never enough for the particles to exit the domain. This parameter controls what happen after the particle has exceeded the last time step. The last time step in backward tracing is the first step. Setting this parameter to zero will continue tracing the particles using constant velocity equal to the last step. Any other number will force tracing to loop `N` times. For example if the time units are days, setting this parameter to 365 the tracing will continue by repeating the last year of the velocity field.    
- **Multiplier**: The velocities will be multiplied by this value before they are used. Sometimes codes multiply the groundwater velocity with large numbers to increase the precision. This multiplier is used to reverse that. For example if the velocity is 0.00004335701, then one need to store 12 digits. If we multiply this by 100000 the number will be 4.335701 where we have the same precision with fewer digits to store in the ASCII files. This value is multiplied with the velocity therefore if the printed values have been multiplied by 1000 then the multiplier should be 0.001.
- **Scale**: Not a very useful parameter. Maybe it will be removed but it should always be set to 1. 
- **Power**: The velocities are defined as a cloud of 3D points. This parameter is the power of [IDW](https://en.wikipedia.org/wiki/Inverse_distance_weighting).
- **InitDiameter**: This is the search radius of the IDW interpolation. However, during particle tracking this changes depending on the density of velocity points found around the particle. The algorithm needs a starting value. This value should be set so that even in the coarser areas at least 3-4 velocity points can be found.
- **InitRatio**: It is the ratio between the elements diameter and z extend. This should be close to an average ratio. It is used only as a starting value and it will be ignored afterwards.
- **UseGraph**: It is possible to use a graph with the cloud connectivity. This has the advantage that the IDW interpolation will always use fewer and the correct points from the cloud. The downside is that requires the preparation of a rather complicated file especially in multi-processor simulations.

The section should look like the following:
```
[Velocity]
Prefix = path\to\Vel_05_15_new_
LeadingZeros = 4
Suffix = .ich
Type = TRANS
TimeStepFile = c2vsim_STEP_monthly.ich
TimeInterp = NEAREST
RepeatTime = 365
Multiplier = 1
Scale = 1
Power = 3
InitDiameter = 3000
InitRatio = 70
```
## Section Porosity
At the moment the porosity can be set as a scalar.
- **Value**: A scalar value. 

The section should look like the following:
```
[Porosity]
Value = 0.1
```

## Section General
These are few general options
- **OwnerThreshold**: In multiprocessor simulation it is possible that a particle is moving in some overlapping areas between the processors. This parameter is a percent indicating when the running processor should stop tracing the particle. If the processor owns the particle with a percent less that OwnerThreshold then the tracing will stop for the processor and will resume to the next processor during the next particle exchange. It's good idea to avoid frequent exchanges. So its better to use values less than 0.5.
- **Threshold**: If the distance between the particle position and a point from the velocity cloud is closer than this threshold the IDW will assign the value of that point. If not it will perform IDW interpolation.
- **FrequencyStat**: every FrequencyStat velocity calculations the program will print some stats about how long it takes to do velocity calculations. This is useful in very large velocity fields for debugging purposes.

The section should look like the following:
```
[General]
OwnerThreshold = 0.15
Threshold = 0.001
FrequencyStat = 1000
```

## Section IWFM
This section is needed if the IWFM support structure is desired instead of cloud.
The parameters of IWFM section are the following:
- **NodeFile**: The name of the file that contains the node coordinates. The coordinates must use the same coordinate system as the rest of the file. The format is given [here](https://github.com/giorgk/ichnos/wiki/File-formats#nodes-file)
- **ElevationFile**: The name of the file that contains the layer elevations at the nodes of the previous file. The format is given [here](https://github.com/giorgk/ichnos/wiki/File-formats#elevation-file)
- **Meshfile**: The name of the file that contains the indices of the mesh elements and the processor they belong to. The format is given [here](https://github.com/giorgk/ichnos/wiki/File-formats#mesh-file)
- **Nlayers**: The number of layers.
- **Diameter**: The code performs a circle search around the particle position to identify a list of nearby elements. This is the diameter of the circle.
- **Power**: This is the power of the IDW. Here it is only used for approximating the processor ownership. Any value between 2-3 should be fine.
- **Threshold** This is a threshold of the IDW.

The parameters `Scale`, `Power`,`InitDiameter` and `InitRatio` of the velocity section are not used in the case of IWFM type.

