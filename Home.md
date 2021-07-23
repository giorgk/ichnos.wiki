Welcome to the Ichnos wiki!

Here you can find all the information to run Ichnos.

# Run Ichnos
The following is a list of input arguments that Ichnos understands.
* -v : prints the version and exits.
* -h : prints the list of options and exits.
* -c config.ini : Runs the model using the parameters described in the config.ini file.
* -g : Runs the model with the goal to assemble the particles from the various files. This is used in multi processing simulations.
* -n `Nproc`: This is required during the gather mode. `Nproc` is the number of processors used in particle tracking. 
* -i `Niter` : This is required during the gather mode. `Niter` is the number of iterations.

# Configuration options
The configuration options are defined in an ASCII file. 
While any extension works fine it is recommended to use the extension *.ini because the configuration file uses the ini format and most editor know how to display the files in a readable format.

The file is divided into several sections. The sections can be listed in any order. To set a section use the following format
```
[sectionName]
```
Lines that start with `#` are ignored and can be used for comments.

## Section Velocity
The Velocity section contains the following options
- **Type**: Defines the velocity type. It must be a keyword from the following:
    * __STEADY__ Set this for steady state velocity fields
    * __TRANS__ This is used for transient state velocity fields (Coming very soon...)
    * __STOCH__ This is a used for stochastic velocity type (Experimental)
- **ConfigFile**: This the velocity configuration file. Similarly to the main configuration file it is recommended to use the extension *.ini 

The section should look like the following:
```
[Velocity]
Type = STEADY
ConfigFile = path\to\velocityConfig.ini
```

## Section Domain
This section sets options about the domain of the flow field

Since Ichnos  was developed with groundwater flow fields in mind, it is assumed that the flow domains are defined by a horizontal polygon along x and y.
The vertical boundaries are defined as top and bottom 2D functions.

Requires the following options
- **Outline**: The file name that contains the information of the horizontal polygon. The format of the file is described [here](https://github.com/giorgk/ichnos/wiki/File-formats#outline)
- **TopFile**: This is the file name that contains the information for the top boundary of the domain. The format is described [here](https://github.com/giorgk/ichnos/wiki/File-formats#top-and-bottom)
- **TopRadius**: The search radius for the top elevation function. The top and bottom elevation functions are defined by a cloud of 2D points. To calculate the top or bottom elevation Ichnos finds all the points of the cloud within the search radius and performs inverse distance weighted interpolation.
- **TopPower**: Is the power of the IDW interpolation. The default value of 3 is a good choice. The higher values the closer to nearest neighbor the interpolation will be. Yet, lower values are not recommended.
- **BottomFile**: This is identical to the **TopFile** option. However it is possible to leave this blank if both top and bottom functions are defined on the same cloud points. See details [here](https://github.com/giorgk/ichnos/wiki/File-formats#top-and-bottom)
- **BottomRadius**: same as **TopRadius** but for the bottom function. Leave blank if both top and bottom functions are defined on the same cloud points.
- **BottomPower**: same as **TopPower** but for the bottom function. Leave blank if both top and bottom functions are defined on the same cloud points.
- **ProcessorPolys**: If more that one processor is used for the simulation this file describes the boundaries of the processor domains. The format is described [here](https://github.com/giorgk/ichnos/wiki/File-formats#processorpolys-and-expandedpolys)
- **ExpandedPolys**: If more that one processor is used for the simulation this file describes extended boundaries. These are essentially the ProcessorPolys expanded by a buffer distance which allows the particles to change processors more smoothly. The format is described [here](https://github.com/giorgk/ichnos/wiki/File-formats#processorpolys-and-expandedpolys)
- **AttractFile**: If we want the particles to stop near some features of the domain such as wells we can define a list of attractors which have the property to attract the particles and terminate their paths. Currently only wells can be defined as attractors. The format for the attractors file is described [here](https://github.com/giorgk/ichnos/wiki/File-formats#attractfile). This should be left black if no attractors are needed.
- **AttractRadius**: If the particle approach any attractor closer that this distance it will terminate particle tracing.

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
AttractFile = path\to\atractfile.ich
AttractRadius = 30
```

## StepConfig
The step configuration options are the following:
- **Method**: This sets the method to calculate the next step. Valid options are:
    - Euler: The most simple/faster but not so accurate Euler method. Requires 1 velocity calculation per step but the step size has to be quite small.
    - RK2: 2nd order Runge-Kutta. Requires 2 velocity calculations per step.
    - RK4:  4nd order Runge-Kutta. Requires 4 velocity calculations per step. Its more time consuming but the step can be a bit larger.
    - RK45: Adaptive Runge-Kutta. Requires 6 velocity calculations per step. Can adapt the step according to the error. If the error is small can take larger steps. If the error is large reduces the step and reevaluates. It's more advance but requires more parameter to configure.
- **Direction**: Defines the direction of tracking 0 is backward and 1 is forward.
- **StepSize**: The length of the step size. In case of RK45 this is only the initial step.
- **minExitStepSize** When the particles are about to exit the domain its a good practice to reduce the step. This is particularly important for the RK45 where the step can get quite large. This set the maximum step size if the particle is about to leave the domain. For easier control this is defined as percent of the StepSize parameter.

The section should look like the following:
```
[StepConfig]
Method = RK45
Direction = 0
StepSize = 50
minExitStepSize = 0.2
```


 


