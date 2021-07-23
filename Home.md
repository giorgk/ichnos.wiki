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
## Section Velocity
The Velocity section contains the following options
- Type. Defines the velocity type. It must be a keyword from the following

|Keyword|Description|
|STEADY| Set this for steady state velocity fields |

