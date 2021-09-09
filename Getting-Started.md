The following is a guide on how to prepare the input files and how to read the results.

In the following examples we use matlab for processing the files. This guide assumes familiarity with matlab. In some cases we take advantage of the powerfull ways that data can be organized in structures. The matlab code is given without detailed explanation of the matlab commands.  

# [C2VSim](https://data.cnra.ca.gov/dataset/c2vsimfg-version-1-0)

The following guide shows how to prepare the files first for a Steady state simulation and then for transient state simulation. Since this is only a demo for the transient simulation we will use a very small domain. Note also to make things less complicated we assume that the groundwater aquifer is bounded on the top by the groundsurface. This is obviously not true and one should consider a steady state representation of the water table instead for top.

## Setup C2VSim simulation
The C2VSim can be downloaded from [here](https://data.cnra.ca.gov/dataset/c2vsimfg-version-1-0). The download includes only the inputs and one need to run the model to create the outputs.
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
Since the top and bottom elevations are both defined on the same XY nodes we will write one file with both elevations.

In the following snippets we use functions from [gwtools](https://github.com/UCD-GW-Nitrate/gwtools)

Read the Nodes where the elevation is set. 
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

Write both top and bottom elevation data in one file
```
fid = fopen('c2vsim_TopBottom.ich','w');
fprintf(fid, '%.3f %.3f %.4f %.4f\n', [X_3310 Y_3310 TopElev Bottom_elev]');
fclose(fid);
```

### Processors polygons
* Single processor
If the simulation is carried out on a single processor then the processor polys can be defined as the bounding box of the outline.
Just to avoid any potential situation where points may lay on the lines we offset the polygon by some amount. It's not important how much.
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
Read the velocity output file. we use for that one of the Matlab functions of [gwtools](https://github.com/UCD-GW-Nitrate/gwtools)
```
VelOut = readIWFM_Velocity(fullfile(c2vsim_path,'Results','C2VSimFG_GW_VELOUTFL.out'), 32537, 4);
```
The output is a structure that contains the coordinates of the 2D element barycenters where the velocity is defined. However the coordinates are in ft as well as in a different projection system.
```
[lat,lon] = projinv(projcrs(26910),VelOut.ND(:,1)*0.3048, VelOut.ND(:,2)*0.3048);
[BCX_3310, BCY_3310] = projfwd(projcrs(3310),lat, lon);
```
### Steady State flow field
First we will run a steady state particle tracking. We will average the velocities of the last decade of the simulation (10/2005 - 9/2015). 
```
for ii = 1:size(VelOut.VX,3)
    Vx_av(:,ii) = mean(VelOut.VX(:,385:504,ii),2);
    Vy_av(:,ii) = mean(VelOut.VY(:,385:504,ii),2);
    Vz_av(:,ii) = mean(VelOut.VZ(:,385:504,ii),2);
end
```

Calculate the elevation of the velocity nodes.

First compute the elevations of the element mesh nodes
```
ND_ELEV(:,1) = Strat(:,2)*0.3048;
ND_ELEV(:,2) = ND_ELEV(:,1) - sum(Strat(:,3:4),2)*0.3048;
ND_ELEV(:,3) = ND_ELEV(:,2) - sum(Strat(:,5:6),2)*0.3048;
ND_ELEV(:,4) = ND_ELEV(:,3) - sum(Strat(:,7:8),2)*0.3048;
ND_ELEV(:,5) = ND_ELEV(:,4) - sum(Strat(:,9:10),2)*0.3048;
```

Then calculate the elevation of the element barycenters, the diameter and the ratio.

In addition the following loop calculates some other quantities that will be used for the velocity conversion.
In particular we calculate i) the average distance between the element barycenter and the node elements and ii) the element area.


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

Next we have to convert the velocities to m/day. For the z component of the velocity this is straightforward as the z flow volume can be divided by the element area. For the x and y components we can only approximate the flow volume as there is not a definite cross-section that corresponds to the x and y direction.

We will approximate the cross-section by using the average element thickness and the average distance between the barycenter and the element nodes. 
```
Vx_av = Vx_av ./ (2.*av_dist.*av_thick);
Vy_av = Vy_av ./ (2.*av_dist.*av_thick);
Vz_av = Vz_av ./ elem_area;
```

The velocity values, especially the z components are very small e.g. 10^-5. Therefore we will multiply the values with a very large constant multiplier. During particle we have to reverse this by setting the multiplier equal to `1/mult`. 

Prepare and reshape the data for printing:
```
nvel_p = size(MSH_ELEV,1)*size(MSH_ELEV,2);
mult = 1000000;
VEL_DATA = [...
    repmat(BCX_3310,4,1) ... % X
    repmat(BCY_3310,4,1) ... % X
    reshape(MSH_ELEV, nvel_p, 1) ... % Z
    zeros(nvel_p,1) ... % Proc ID
    repmat(DIAM,4,1) ... % DIAM 
    reshape(bsxfun(@rdivide, DIAM, av_thick), nvel_p, 1) ... % RATIO
    reshape(Vx_av, nvel_p, 1)*mult ... % VX
    reshape(Vy_av, nvel_p, 1)*mult ... % VY
    reshape(Vz_av, nvel_p, 1)*mult ... % VZ
];
```
Last we can write the data to an ASCI file
```
fid = fopen('c2vsim_SS_05_15_vel_000.ich','w');
fprintf(fid, '%.3f %.3f %.3f %d %.2f %.2f %.5f %.5f %.5f\n', VEL_DATA');
fclose(fid);
```

Using ASCII file has the advantage that we can easily examine the printed files. Yet the loading times are quite large for very large velocity fields. To reduce the loading times we can print the data in an efficient HDF5 format as follows:
```
h5create('c2vsim_SS_05_15_000.h5','/XYZDR',[size(VEL_DATA,1) 5], 'Datatype','single');
h5write('c2vsim_SS_05_15_000.h5', '/XYZDR', VEL_DATA(:,[1 2 3 5 6]));
h5create('c2vsim_SS_05_15_000.h5','/PROC',[size(VEL_DATA,1) 1], 'Datatype','uint32');
h5write('c2vsim_SS_05_15_000.h5', '/PROC', VEL_DATA(:,4));
h5create('c2vsim_SS_05_15_000.h5','/VXYZ',[size(VEL_DATA,1) 3], 'Datatype','single');
h5write('c2vsim_SS_05_15_000.h5', '/VXYZ', VEL_DATA(:,[7 8 9]));
```

## Initialize particle positions
### Particle file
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
### Well file
In addition to single particles we will generate particles from hypothetical wells. 

We will generate 3 wells with `Eid` {100, 200, 300} and top 10 m below the top function and 50 m screen length. Note that we specify the realese time to 8022 days. This well be ignored in the steady state. 
```
plot(c2vsim_outline.X, c2vsim_outline.Y)
well_locations = ginput(3);
wtop = Ftop(well_locations(:,1), well_locations(:,2));
well_data = [ (100:100:300)' well_locations wtop - 10 wtop - 60 8022*ones(length(wtop),1)];
```
Write the data to file. We will release 20 particles per well organized into 4 layers at a distance of 10 m from the `x,y` well location
```
fid = fopen('CV_wells.ich','w');
fprintf(fid, '# Test well file\n');
fprintf(fid, '#\n');
fprintf(fid, '# These wells are all located in the TLB region\n');
fprintf(fid, '# Npart Nlay Rad\n');
fprintf(fid, '%d %d %.2f\n', [20 4 10.0]); 
fprintf(fid, '# Eid X Y T B RT\n');
fprintf(fid, '%d %.3f %.3f %.3f %.3f %.1f\n', well_data');
```

## Run and post process
To run the code set up the two configuration files the [model](https://github.com/giorgk/ichnos/blob/master/WikiExamples/c2vsim_config.ini) 
and the [velocity](https://github.com/giorgk/ichnos/blob/master/WikiExamples/c2vsim_vf_config.ini). 

For the step configuration we will set a large number for the `StepSizeTime` and 0 for the `nStepsTime`so that we can control the step size without taking into account the field velocity speed.

Then run the code as:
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

We run the code with two step configurations. One with `StepSize = 50` and one with  `StepSize = 500`

If we zoom into one of the wells we can see the cyan streamlines that correspond to 50 m step and the yellow streamlines(500 m). It is obvious that the particle trajectories with large Euler steps appear rather wiggly. 

 <img src="img/img1.png" alt="Streamlines around well" width="500"/>
 
In the next figure we focus on one of the locations where we release 4 streamlines at different depths. The cyan and yellow streamlines correspond to `Euler` with very small and large step respectively. The purple and the red correpond to `RK2` and `RK4` using the same large step, while the blue is based on `RK45`. We can see that the RK45 results in similar streamlines as the very fine Euler  

 <img src="img/img2.png" alt="Streamlines around well" width="500"/>

 ## Transient state
 In the next sections we will demonstrate how to prepare the input files for transient velocity fields. For the purpose of this demo we will not use the entire CV area but a small part of it. This will reduce the size of the files and make the data loading a bit faster.

### Set up subdomain
The domain for the transient state simulation will be the intersection between the model outline and the polygon which is set below
```
dbg_domain = [-112418,-67904;-62745,-2063;-44444,-24010;-94118,-122195];
simplify_threshold = 1000;
[xx,yy] = reducem(Xs{1,1}', Ys{1,1}', simplify_threshold);
poly1 = polyshape(xx, yy);
poly2 = polyshape(dbg_domain(:,1), dbg_domain(:,2));
polyout = intersect(poly1,poly2);
plot(polyout)
hold on
plot(Xs{1,1}, Ys{1,1})
```
 <img src="img/c2vsim_subdomain.png" alt="Streamlines around well" width="200"/>

 Print the domain to a file
 ```
fid = fopen('c2vsimFG_outlineDBG.ich' ,'w');
fprintf(fid, '%d %d\n',[size(polyout.Vertices,1) 1]);
fprintf(fid, '%.3f %.3f\n', polyout.Vertices');
fclose(fid);
 ```
### Prepare velocity
First read the velocity data
```
VelOut = readIWFM_Velocity(fullfile(c2vsim_path,'Results','C2VSimFG_GW_VELOUTFL.out'), 32537, 4);
```
Next convert the units from `ACFT/month` to `m^3/day`
```
days_per_month = eomday(VelOut.YMD(:,1), VelOut.YMD(:,2));
Vx_m3_day = VelOut.VX;
Vy_m3_day = VelOut.VY;
Vz_m3_day = VelOut.VZ;
for ii = 1:length(days_per_month)
    Vx_m3_day(:,ii,:) = 1233.48 .* Vx_m3_day(:,ii,:) ./ days_per_month(ii);
    Vy_m3_day(:,ii,:) = 1233.48 .* Vy_m3_day(:,ii,:) ./ days_per_month(ii);
    Vz_m3_day(:,ii,:) = 1233.48 .* Vz_m3_day(:,ii,:) ./ days_per_month(ii);
end
```
and then to `m/day`. Note that the code below uses data that have been calculated during the steady state preprocessing.
```
Vx_m_day = Vx_m3_day;
Vy_m_day = Vy_m3_day;
Vz_m_day = Vz_m3_day;
for ii = 1:size(Vx_m_day,2)
    for jj = 1:size(Vx_m_day,3)
        Vx_m_day(:,ii,jj) = Vx_m_day(:,ii,jj) ./ (2.*av_dist.*av_thick(:,jj));
        Vy_m_day(:,ii,jj) = Vy_m_day(:,ii,jj) ./ (2.*av_dist.*av_thick(:,jj));
        Vz_m_day(:,ii,jj) = Vz_m_day(:,ii,jj) ./ elem_area;
    end
end
```
In transient state the data are printed in multiple files. We refer to the file that containts the coordinates of the velocity points as the `XYZ` file. The following code puts all the data we need in a 2D array
```
nvel_p = size(MSH_ELEV,1)*size(MSH_ELEV,2);
XYZ_DATA = [...
    repmat(BCX_3310,4,1) ... % X
    repmat(BCY_3310,4,1) ... % X
    reshape(MSH_ELEV, nvel_p, 1) ... % Z
    zeros(nvel_p,1) ... % Proc ID
    repmat(DIAM,4,1) ... % DIAM 
    reshape(bsxfun(@rdivide, DIAM, av_thick), nvel_p, 1) ... % RATIO
];
```
We repeat a similar step for hte velocities
```
VX_DATA = [];
VY_DATA = [];
VZ_DATA = [];
for ii = 1:size(Vx_m_day,3)
    VX_DATA = [VX_DATA; Vx_m_day(:,:,ii)];
    VY_DATA = [VY_DATA; Vy_m_day(:,:,ii)];
    VZ_DATA = [VZ_DATA; Vz_m_day(:,:,ii)];
end
```
The next step is not nessecary if the simulation will use the entire CV domain and the one can proceed to writing the files. But for this example we will use a subdomain of the CV so we have to find the data that are inside the subdomain.
```
idx = find(inpolygon(XYZ_DATA(:,1),XYZ_DATA(:,2),dbg_domain(:,1), dbg_domain(:,2)));
XYZ_DATA = XYZ_DATA(idx,:);
VX_DATA = VX_DATA(idx,:);
VY_DATA = VY_DATA(idx,:);
VZ_DATA = VZ_DATA(idx,:);
```
- ASCII format

Write the `XYZ` file
```
prefix = 'c2vsim_TR_DBG_';
fid = fopen([prefix 'XYZ_000.ich'],'w');
fprintf(fid, '%.3f %.3f %.3f %d %.2f %.2f\n', XYZ_DATA');
fclose(fid);
```
and the velocity files
```
mult = 1000000;
frmt = ['%.5f' repmat(' %.5f',1,size(VX_DATA,2)-1) '\n'];

% VX
fid = fopen([prefix 'VX_000.ich'],'w');
fprintf(fid, frmt, mult*VX_DATA');
fclose(fid);
% VY
fid = fopen([prefix 'VY_000.ich'],'w');
fprintf(fid, frmt, mult*VY_DATA');
fclose(fid);
% VZ
fid = fopen([prefix 'VZ_000.ich'],'w');
fprintf(fid, frmt, mult*VZ_DATA');
fclose(fid);
```

- HDF5 format
For HDF5 format we write the data to a single file under different datasets as:
```
h5create([prefix '000.h5'],'/XYZDR',[size(XYZ_DATA,1) 5], 'Datatype','single');
h5write([prefix '000.h5'], '/XYZDR', XYZ_DATA(:,[1 2 3 5 6]));
h5create([prefix '000.h5'],'/PROC',[size(XYZ_DATA,1) 1], 'Datatype','uint32');
h5write([prefix '000.h5'], '/PROC', XYZ_DATA(:,4));
h5create([prefix '000.h5'],'/VX',[size(VX_DATA,1) size(VX_DATA,2)], 'Datatype','single');
h5write([prefix '000.h5'], '/VX', mult*VX_DATA);
h5create([prefix '000.h5'],'/VY',[size(VY_DATA,1) size(VY_DATA,2)], 'Datatype','single');
h5write([prefix '000.h5'], '/VY', mult*VY_DATA);
h5create([prefix '000.h5'],'/VZ',[size(VZ_DATA,1) size(VZ_DATA,2)], 'Datatype','single');
h5write([prefix '000.h5'], '/VZ', mult*VZ_DATA);
```

## Time step file
The time step file for C2Vsim is:
```
TimeSteps = [0; cumsum(days_per_month(1:length(days_per_month)-1))];
fid = fopen('c2vsim_STEP_monthly.ich','w');
fprintf(fid, '%.0f\n', TimeSteps);
fclose(fid);
```
### Prepare particles
The following code hand picks some particle locations inside the sub domain and sets the elevation 30 m below the top function. 
```
plot(polyout)
part_TR = ginput;
part_TR(:,3) = Ftop(part_TR(:,1),part_TR(:,2)) - 30;
```
and we write the particles to a file
```
fid = fopen('CV_particlesTR.ich','w');
fprintf(fid, '# Test particle file in transient velocity field\n');
fprintf(fid, '# Transient tracking requires the location and the release time in the field\n');
fprintf(fid, '# Eid Sid X Y Z Time\n');
fprintf(fid, '#\n');
fprintf(fid, '%d %d %.3f %.3f %.3f %.2f\n', [ones(size(part_TR,1),1) (1:size(part_TR,1))' part_TR 8022*ones(size(part_TR,1),1)]');
fclose(fid);
```
In transient state we have to setup the release time. The above snippet sets the release time to 8022. In the `TimeSteps` variable we see that 8022 is between the `264 - 265` step which is between `SEP - OCT/1995`. Therefore these particles will be released the `OCT 17/1995`. (The `SEP 30/1995` is the 8005 day. `8022 - 8005 = 17`)  

## Run the particle tracking
In transient state the steps size has to be at least as large as the time steps. The time steps are months therefore the steps will be generally very small. In fact they are going to be so small that Euler method will give very accurate and smooth results. For the simulation the model input file is the [c2vsim_config_TR.ini](https://github.com/giorgk/ichnos/blob/master/WikiExamples/c2vsim_config_TR.ini) and the velocity configuration is the [c2vsim_TRvf_config.ini](https://github.com/giorgk/ichnos/blob/master/WikiExamples/c2vsim_TRvf_config.ini).
Among the step configuration parameters only the `nStepsTime = 2` is the one that controls the step. Essentially the code takes 2 steps within a time step.

The following figure shows the streamlines using backward (red) and forward (blue) tracking, with an age limit of 10,000 days.

 <img src="img/img3.png" alt="Streamlines around well" width="500"/>

# CVHM

# NPSAT
