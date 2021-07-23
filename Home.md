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
- ** BottomRadius**: same as **TopRadius** but for the bottom function. Leave blank if both top and bottom functions are defined on the same cloud points.
- ** BottomPower**: same as **TopPower** but for the bottom function. Leave blank if both top and bottom functions are defined on the same cloud points.
 


