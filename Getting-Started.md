# Getting Started
The following is a guide on how to prepare the input files and how to read the results.

In the following examples we use matlab for processing the files  

# [C2VSim](https://data.cnra.ca.gov/dataset/c2vsimfg-version-1-0)

## Setup C2VSim simulation
The C2VSim can be downloaded from the link on the header. The download includes only the inputs and one need to run the model to create the outputs.
Yet by default the velocity is not printed. To print the velocity field you need to set the filename under the parameter `VELOUTFL` under the main Groundwater input file. (For version 1 the name of this file is C2VSimFG_Groundwater1974.dat). For this tutorial we assume that we set the name of the velocity output as `C2VSimFG_GW_VELOUTFL.out`

## Domain configuration

### Domain outline
For the domain files we have converted the nodes and elements files to a polygon shapefile. In a GIS software, the elements shapefile was dissolved to a single polygon that is the outline of the domain It has also been re-projected to 3310.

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
Since the top and bottom elevation is defined on the same XY nodes we will write one file with both elevations.

In the following snippets we use functions from [gwtools](https://github.com/UCD-GW-Nitrate/gwtools)

First read the Nodes where the elevation is set. 
```
c2vsim_path = fullfile('path','to','C2VsimV1','c2vsim-working');
ND = readIWFM_Nodes(fullfile(c2vsim_path,'Preprocessor','C2VSimFG_Nodes.dat'));
```
The coordinates of the original file are in the EPSG:26910. Here we convert them to EPSG:3310.
```
[lat,lon] = projinv(projcrs(26910),ND(:,1), ND(:,2));
[X_3310, Y_3310] = projfwd(projcrs(3310),lat, lon);
```

Read the Elevation data. Note that the elevation data are in feet so we convert them to meters
```
Strat = readIWFM_Stratigraphy(fullfile(c2vsim_path,'Preprocessor','C2VSimFG_Stratigraphy.dat'), size(ND,1), 105);
TopElev = Strat(:,2) * 0.3048; 
Bottom_elev = (Strat(:,2) - sum(Strat(:,3:end),2)) * 0.3048;
```

Last write both top and bottom elevation in one file
```
fid = fopen('c2vsim_TopBottom.ich','w');
fprintf(fid, '%.3f %.3f %.4f %.4f\n', [X_3310 Y_3310 TopElev Bottom_elev]');
fclose(fid);
```

### Processors polygons
* Single processor
If the simulation is carried out on a single processor then the processor polys can be defined as the bounding box of the outline.
Just to avoid any potential situation where points may lay on the lines we offset the polygon by some amount. It's not important how much
```
offset = 1000;
proc_poly = [min(Xs{1,1}) - offset min(Ys{1,1}) - offset; ...
             min(Xs{1,1}) - offset max(Ys{1,1}) + offset; ...
             max(Xs{1,1}) + offset max(Ys{1,1}) + offset; ...
             max(Xs{1,1}) + offset min(Ys{1,1}) - offset];
fid = fopen('c2vsim_Single_proc_poly.ich', 'w');
fprintf(fid, '%d\n', 1);
fprintf(fid, '%d %d\n', [0 size(proc_poly,1)]);
fprintf(fid, '%.2f %.2f\n', proc_poly');
fclose(fid);
```
 

# CVHM

# NPSAT
