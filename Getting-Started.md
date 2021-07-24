# Getting Started
The following is a guide on how to prepare the input files and how to read the results.

In the following examples we use matlab for processing the files  

# [C2VSim](https://data.cnra.ca.gov/dataset/c2vsimfg-version-1-0)

## Setup C2VSim simulation
The C2VSim can be downloaded from the link on the header. The download includes only the inputs and one need to run the model to create the outputs.
Yet by default the velocity is not printed. To print the velocity field you need to set the filename under the parameter `VELOUTFL` under the main Groundwater input file. (For version 1 the name of this file is C2VSimFG_Groundwater1974.dat). For this tutorial we assume that we set the name of the velocity output as `C2VSimFG_GW_VELOUTFL.out`

## Domain configuration

### Domain outline
For the domain files we have converted the nodes and elements files to a polygon shapefile. In a GIS software, the elements shapefile was dissolved to a single polygon that is the outline of the domain.

First we read the shapefile and split the polygon because the outline consists of several rings
```
c2vsim_outline = shaperead('C2VsimMesh_Outline_3310.shp'); 
[Xs, Ys] = polysplit(c2vsim_outline.X, c2vsim_outline.Y);
```  
Next we write the outline to the file after each subpolygon has been simplified. The simplify threshold requires some experimentation
```
simplify_threshold = 1000;
fid = fopen('c2vsimFG_outline.ich' ,'w');
for ii = 1:length(Xs)
    [xx,yy] = reducem(Xs{ii,1}', Ys{ii,1}', simplify_threshold);
    fprintf(fid, '%d %d\n',[length(xx) ispolycw(xx,yy)]);
    fprintf(fid, '%.3f %.3f\n', [xx yy]');
end
fclose(fid);
```

### Top - Bottom function
 


# CVHM

# NPSAT
