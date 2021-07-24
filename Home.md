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

# Configuration files
The configuration files are ASCII files. 
While any extension works, it is recommended to use the extension *.ini because the configuration file uses the *.ini format and most editors know how to display the files in a readable format.

There are two important configuration files. The [model configuration file]() which sets the parameters for the particle tracking options the domain the input output files etc. The second file is the [velocity configuration file]() which sets all the information to describe the velocity field.

# Model Configuration file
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
- **TopRadius**: The search radius for the top elevation function. The top and bottom elevation functions are defined as a cloud of 2D points. To calculate the top or bottom elevation, Ichnos finds all the points of the cloud within the search radius and performs inverse distance weighted interpolation.
- **TopPower**: Is the power of the IDW interpolation. The default value of 3 is a good choice. The higher the power is, the closer to nearest neighbor the interpolation will be. Yet, lower values are not recommended.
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
## AdaptStep
This is a list of parameters to further configure the step size when the adaptive method RK45 is selected. These are all ignored for the other methods

- **UpdateStepSize**: 
- **MaxStepSize**: This is the maximum step size. Even if the error is very small the step will never get greater than this
- **MinStepSize**: This is the minimum step size. Even if the error is greater than the tolerance the step will not get any smaller. If the error is greater than tolerance and the step size is already minimum the algorithm will print a warning and continue by accepting the new point regardless of the error.
- **increasRatechange** When the error is small and the step size can increase this is the maximum allowable increase (DOUBLE CHECK THAT)
- **limitUpperDecreaseStep** 
- **Tolerance** If the error is less than the tolerance the step size increases. If the error is higher than the tolerance the step size decreases

The section should look like the following:
```
[AdaptStep]
UpdateStepSize = 1
MaxStepSize = 15
MinStepSize = 0.1
increasRatechange = 1.5
limitUpperDecreaseStep = 0.75
Tolerance = 0.1
```

## StoppingCriteria
The following is a list of stopping criteria to avoid the algorithm run forever if the particles are stuck somewhere for example
- **MaxIterationsPerStreamline**: Maximum number of step per streamline
- **MaxProcessorExchanges**: Maximum number of times a particle is allowed to change processors
- **AgeLimit**:If the particle exceed this limit stop particle tracking. Negative means no limit
- **Stuckiter**: Every time step the code calculates the bounding box of the streamline. The bounding box should always expand. If for a consecutive number of iterations there is no expansion of the bounding box the particle tracking stops.

The section should look like the following:
```
[StoppingCriteria]
MaxIterationsPerStreamline = 1000
MaxProcessorExchanges = 50
AgeLimit = 100
Stuckiter = 10
```  

## InputOutput
This is a list of options that define the input particles and the output files

- **PartilceFile**: A file with the initial position of the particles. The format is described [here](https://github.com/giorgk/ichnos/wiki/File-formats#particlefile)
- **WellFile**: Instead of setting the particles we can set the locations of the well screen and let the code generate the initial particle locations around the well screen. The format of the file is described [here](https://github.com/giorgk/ichnos/wiki/File-formats#wellfile)
- **OutputFile**: This is a prefix for the output files
- **ParticlesInParallel**: Lets suppose that you want to run 1 million particles. Running them at once will produce a huge output file. Instead one can set how many particles to run simultaneously (in practice this is not simultaneously) and print one output file for a group of N particles.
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
 


