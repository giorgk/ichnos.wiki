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

## Velocity field configuration
First we have to read the velocity output file. Using one of the Matlab functions of [gwtools](https://github.com/UCD-GW-Nitrate/gwtools)
```
VelOut = readIWFM_Velocity(fullfile(c2vsim_path,'Results','C2VSimFG_GW_VELOUTFL.out'), 32537, 4);
```
The output contain the coordinates of the 2D element barycenters where the velocity is defined. However the coordinates are in ft as well as in a different projection
```
[lat,lon] = projinv(projcrs(26910),VelOut.ND(:,1)*0.3048, VelOut.ND(:,2)*0.3048);
[BCX_3310, BCY_3310] = projfwd(projcrs(3310),lat, lon);
```

First we will run a steady state tracing. We are going to average the velocities of the last decade of the simulation. 
```
for ii = 1:size(VelOut.VX,3)
    Vx_av(:,ii) = mean(VelOut.VX(:,385:504,ii),2);
    Vy_av(:,ii) = mean(VelOut.VY(:,385:504,ii),2);
    Vz_av(:,ii) = mean(VelOut.VZ(:,385:504,ii),2);
end
```

Calculate the elevation of the velocity nodes.

First calculate the elevations of the element mesh nodes
```
ND_ELEV(:,1) = Strat(:,2)*0.3048;
ND_ELEV(:,2) = ND_ELEV(:,1) - sum(Strat(:,3:4),2)*0.3048;
ND_ELEV(:,3) = ND_ELEV(:,2) - sum(Strat(:,5:6),2)*0.3048;
ND_ELEV(:,4) = ND_ELEV(:,3) - sum(Strat(:,7:8),2)*0.3048;
ND_ELEV(:,5) = ND_ELEV(:,4) - sum(Strat(:,9:10),2)*0.3048;
```

Next calculate the elevation of the elements barycenter the diameter and the ratio.

In addition the following loop calculates some other quantities that will be used for the velocity conversion.
In particular we calculate the average distance between the element barycenter and the node elements and the element area.


```
msh = readIWFM_Elements(fullfile(c2vsim_path,'Preprocessor','C2VSimFG_Elements.dat'), 32537, 142);
for ii = 1:size(msh,1)
    nv = 4;
    if msh(ii,5) == 0
        nv = 3;
    end
    for j = 1:4
        t = mean(ND_ELEV(msh(ii,2:nv+1),j));
        b = mean(ND_ELEV(msh(ii,2:nv+1),j+1));
        MSH_ELEV(ii,j) = (t + b)/2;
        av_thick(ii,j) =  mean(ND_ELEV(msh(ii,2:nv+1),j) - ND_ELEV(msh(ii,2:nv+1),j+1));
    end

    DIAM(ii,1) = max(pdist([X_3310(msh(ii,2:nv+1)) Y_3310(msh(ii,2:nv+1))]));
    
    av_dist(ii,1) = mean(sqrt((X_3310(msh(ii,2:nv+1))-BCX_3310(ii,1)).^2 + ...
        (Y_3310(msh(ii,2:nv+1))-BCY_3310(ii,1)).^2));
    elem_area(ii,1) = polyarea(X_3310(msh(ii,2:nv+1)), Y_3310(msh(ii,2:nv+1)));
end
```

Convert the velocity units from AC-FT/month to m^3/day.
```
days_per_month = mean(eomday(VelOut.YMD(385:504,1), VelOut.YMD(385:504,2)));
Vx_av = 1233.48 .* Vx_av ./ days_per_month;
Vy_av = 1233.48 .* Vy_av ./ days_per_month;
Vz_av = 1233.48 .* Vz_av ./ days_per_month;
```

Next we have to convert the velocities to m/day. For the z component of the velocity this is straightforward as the z velocity can be divided by the element area. For the x and y components we can only approximate this as there is not a definite cross-section that corresponds to the x and y direction.

We will approximate the cross-section by using the average element thickness and the average distance between the barycenter and the element nodes. 
```
Vx_av = Vx_av ./ (2.*av_dist.*av_thick);
Vy_av = Vy_av ./ (2.*av_dist.*av_thick);
Vz_av = Vz_av ./ elem_area;
```

The velocity values, especially the z components are very small e.g. 10^-5. Therefore we will multiply the values with a very large constant multiplier.
Reshape the data for printing
```
nvel_p = size(MSH_ELEV,1)*size(MSH_ELEV,2);
mult = 1000000;
VEL_DATA = [...
    repmat(BCX_3310,4,1) ... % X
    repmat(BCY_3310,4,1) ... % X
    reshape(MSH_ELEV, nvel_p, 1) ... % Z
    zeros(nvel_p,1) ... % Proc ID
    reshape(Vx_av, nvel_p, 1)*mult ... % VX
    reshape(Vy_av, nvel_p, 1)*mult ... % VY
    reshape(Vz_av, nvel_p, 1)*mult ... % VZ
    repmat(DIAM,4,1) ... % DIAM 
    reshape(bsxfun(@rdivide, DIAM, av_thick), nvel_p, 1) ... % RATIO
];
```
Last we can write the data to a file
```
fid = fopen('c2vsim_SS_05_15_vel_000.ich','w');
fprintf(fid, '%.3f %.3f %.3f %d %.5f %.5f %.5f 0 %.2f %.2f\n', VEL_DATA');
fclose(fid);
```

Next we will generate a few particles to trace within the steady state field. Typically the locations of the particles depend on the study. For the purpose of this tutorial we will manually select 20 locations in x and y
```
plot(c2vsim_outline.X, c2vsim_outline.Y)
particles_locations = ginput(20);
```
Calculate the top elevation at these locations
```
Ftop = scatteredInterpolant(X_3310, Y_3310, TopElev, 'linear');
pTop = Ftop(particles_locations(:,1),particles_locations(:,2));
```

In each location we will release 4 particles with 10 m apart in the vertical direction. As you can see the particles are grouped in 4 entities with ids 10, 20, 30, 40. Within each entity the streamline ids span from 1-20.  
```
particleData = [ ...
    10*ones(length(pTop),1) (1:length(pTop))' particles_locations pTop - 10];
particleData = [particleData; ...
    20*ones(length(pTop),1) (1:length(pTop))' particles_locations pTop - 20];
particleData = [particleData; ...
    30*ones(length(pTop),1) (1:length(pTop))' particles_locations pTop - 30];
particleData = [particleData; ...
    40*ones(length(pTop),1) (1:length(pTop))' particles_locations pTop - 40];
```

Print the particles to a file.
```
fid = fopen('CV_particles.ich','w');
fprintf(fid, '# Test particle file\n');
fprintf(fid, '#\n');
fprintf(fid, '%d %d %.3f %.3f %.3f\n', particleData');
```

To run the code set up the two configuration files the [model](https://github.com/giorgk/ichnos/blob/master/WikiExamples/c2vsim_config.ini) 
and the [velocity](https://github.com/giorgk/ichnos/blob/master/WikiExamples/c2vsim_vf_config.ini). Then run the code as:
```
ichnos.exe -c c2vsim_config.ini
``` 

To read the results in matlab you can use one of the functions of [gwtools](https://github.com/UCD-GW-Nitrate/gwtools)
```
S = readICHNOStraj('c2vsim_out01__ireal_0000_iter_0000_proc_0000.traj');
```
The following snippet plots the streamlines.
```
clf
hold on
for ii = 1:length(S)
    plot3(S(ii,1).p(:,1), S(ii,1).p(:,2), S(ii,1).p(:,3),'-')
end
plot(c2vsim_outline.X, c2vsim_outline.Y, 'linewidth',2)
axis equal
axis off
```
<img src="img/c2vsim_out01.png" alt="URFs for well 4" width="300"/>
 


# CVHM

# NPSAT
