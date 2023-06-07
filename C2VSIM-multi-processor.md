C2VSIM multiprocessor

In this guide we will create the files to run C2VSim in a multiprocessor mode where each processor traces a part of subdomain.   
First make sure you have completed the [C2Vsim setup](https://github.com/giorgk/ichnos/wiki/C2VSIM-single-processor#setup-c2vsim-simulation) to generated the required files, eg. velocity and groundwater heads.

## Domain configuration
### Domain outline
See [here](https://github.com/giorgk/ichnos/wiki/C2VSIM-single-processor#domain-outline)
### Top - Bottom function
See [here](https://github.com/giorgk/ichnos/wiki/C2VSIM-single-processor#top---bottom-function)

### Processors polygons

In multi-core simulation each core contains a subset of the velocity cloud. The processor polygon file contains the boundaries of the 2D polygons that split the entire domain. Ideally the split should be done in a way that each processor contains roughly the same number of velocity points. However, for demonstration purposes here we will split the domain into 4 subdomains using a rather simplistic way.

Read the data ([see more](https://github.com/giorgk/ichnos/wiki/C2VSIM-single-processor#domain-outline))
```
c2vsim_outline = shaperead('path\to\C2VsimMesh_Outline_3310.shp'); 
[Xs, Ys] = polysplit(c2vsim_outline.X, c2vsim_outline.Y);
simplify_threshold = 1000;
[xx,yy] = reducem(Xs{1,1}', Ys{1,1}', simplify_threshold);
```
Split the domain into 4 equal parts along the y direction
```
Dy = (max(yy) - min(yy))/4;
ymin = min(yy);
for ii = 1:4
    proc_poly(ii,1).id = ii-1;
    proc_poly(ii,1).x = [min(xx) max(xx) max(xx) min(xx)]';
    proc_poly(ii,1).y = [ymin ymin ymin+Dy ymin+Dy]';
    ymin = ymin + Dy;
end
```
Let's visualize the subdomains
```
hold on
plot(xx,yy,LineWidth=2)
for ii = 1:4
    plot(proc_poly(ii,1).x([1 2 3 4 1]), proc_poly(ii,1).y([1 2 3 4 1]),'--k',LineWidth=2) 
end
axis equal off
```
<img src="img/cv_split_4_subdomains.png" alt="URFs for well 4" width="200"/>

The velocity points can be then associated with a processor id.   
:information_source: The processor ids always start with 0.

#### Setup buffer zone
 For the **CLOUD** type each processor contains a number of points that are within the processor polygon and a number of points around the processor polygons if they exist. These points are defined by the offseting outwards the processor polygons by a considering a buffer distance. The buffer is an important parameter. To set a reasonable buffer value examine an area with low density of velocity points and set the buffer so that there are at least 2 layers of velocity points outside the processor polygons.

In our example we set the buffer distance to 5 km. The extended polygons are the calculated as
```
buffer = 5000;
for ii = 1:4
    ext_poly(ii,1).x = proc_poly(ii,1).x + [-buffer; buffer; buffer ; -buffer ];
    ext_poly(ii,1).y = proc_poly(ii,1).y + [-buffer; -buffer; buffer ; buffer ];
end
```
The following snippet plots the velocity points, the processor polygons and the extended polygons with buffer = 5000. We have also zoom to a low density area and we can see that at least two layers of velocity points are included in the buffer zone.  
(Before executing the code make sure you have load the velocity and calculated the BCX_3310 and BCY_3310 variables [see here](https://github.com/giorgk/ichnos/wiki/C2VSIM-single-processor#velocity-field-configuration))
```
clf
hold on
plot(BCX_3310, BCY_3310,'.')
plot(xx,yy,'linewidth',2)
for ii = 1:4
    plot(proc_poly(ii,1).x([1 2 3 4 1]), proc_poly(ii,1).y([1 2 3 4 1]),'--k','linewidth',1) 
    plot(ext_poly(ii,1).x([1 2 3 4 1]), ext_poly(ii,1).y([1 2 3 4 1]),':r','linewidth',1) 
end
axis equal
axis off
```
<img src="img/cv_split_4_subdomains_ext.png" alt="URFs for well 4" width="400"/>


Now we can print the data into a file
```
fid = fopen(fullfile(input_files_path, 'c2vsim_4proc_polys.ich'), 'w');
fprintf(fid,'%d\n', length(proc_poly));
for ii = 1:length(proc_poly)
   fprintf(fid, '%d %d\n', [proc_poly(ii,1).id length(proc_poly(ii,1).x)]); 
   fprintf(fid, '%.2f %.2f\n', [proc_poly(ii,1).x proc_poly(ii,1).y]');
end
fclose(fid);
```

## Velocity configuration
The preprocessing steps are identical with the steps described in the [single processor example](https://github.com/giorgk/ichnos/wiki/C2VSIM-single-processor#velocity-field-configuration).

Follow the steps up to the point where `VEL_DATA` variable is assembled. (This is just before printing the ASCII files).
### Steady state
The velocity fields will be printed into `nproc` files. Each file will contain the data that lay inside the extended polygons. However before that we have to assign the processor id for each velocity point.
```
for ii = 1:length(proc_poly)
    in = inpolygon(VEL_DATA(:,1), VEL_DATA(:,2), proc_poly(ii,1).x, proc_poly(ii,1).y);
    VEL_DATA(in,4) = proc_poly(ii,1).id;
end
```

Let's first inspect visually the processor id assignment
```
figure()
clf
hold on
for ii = 1:length(proc_poly)
    idx = VEL_DATA(:,4) == proc_poly(ii,1).id;
    plot3(VEL_DATA(idx,1), VEL_DATA(idx,2), VEL_DATA(idx,3),'.')
end
axis off
view(-12,62)
```
<img src="img/CV_vel_pnts_multi.png" alt="Velocity points by processor" width="500"/>

---------------------------------
#### **Point Cloud without Graph** 
If there is no graph we can write the data into separate files for each processor. Note that each file contains the data for the extended processor polygons.
The data can be either ASCII or HDF5  
- ASCII 
```
for ii = 1:length(ext_poly)
    in = inpolygon(VEL_DATA(:,1), VEL_DATA(:,2), ext_poly(ii,1).x, ext_poly(ii,1).y);
    fid = fopen(fullfile('input_files03',['c2vsim_VelCLOUD_SSM_' num2str(ii-1,'%04d') '.ich']),'w');
    fprintf(fid, '%.3f %.3f %.3f %d %.2f %.2f %.5f %.5f %.5f\n', VEL_DATA(in,:)');
    fclose(fid);
end
```
- HDF5
```
for ii = 1:length(ext_poly)
    in = inpolygon(VEL_DATA(:,1), VEL_DATA(:,2), ext_poly(ii,1).x, ext_poly(ii,1).y);
    h5create(['c2vsim_SS_05_15_4proc_' num2str(ii-1,'%04d') '.h5'],'/XYZDR',[sum(in) 5], 'Datatype','single');
    h5write(['c2vsim_SS_05_15_4proc_' num2str(ii-1,'%04d') '.h5'], '/XYZDR', VEL_DATA(in,[1 2 3 5 6]));
    h5create(['c2vsim_SS_05_15_4proc_' num2str(ii-1,'%04d') '.h5'],'/PROC',[sum(in) 1], 'Datatype','uint32');
    h5write(['c2vsim_SS_05_15_4proc_' num2str(ii-1,'%04d') '.h5'], '/PROC', VEL_DATA(in,4));
    h5create(['c2vsim_SS_05_15_4proc_' num2str(ii-1,'%04d') '.h5'],'/VXYZ',[sum(in) 3], 'Datatype','single');
    h5write(['c2vsim_SS_05_15_4proc_' num2str(ii-1,'%04d') '.h5'], '/VXYZ', VEL_DATA(in,[7 8 9]));
end
```
--------------------------
#### **Point Cloud with Graph** 
To execute the following snippet you need to run the code snippets from the [single processor graph guide](https://github.com/giorgk/ichnos/wiki/C2VSIM-single-processor#graph-file). Run the first two code snippets to generate the `mesh3D_graph` variable.

In multi-processing the generation of the graph is quite complex because we have to reassign the ids of the nodes within the graph. The loop has several nested loops and it is quite time-consuming. But you need to do it only once.
```
for ii = 1:length(proc_poly)
    % find the velocity nodes in the processor ii
    idx = find(inpolygon(VEL_DATA(:,1), VEL_DATA(:,2), proc_poly(ii,1).x, proc_poly(ii,1).y));
    %Find 2 layers of nodes around those points
    idx1 = [];
    for j = 1:length(idx)
        idx1 = [idx1;mesh3D_graph{idx(j)}];
    end
    idx1 = unique(idx1);
    idx2 = [];
    for j = 1:length(idx1)
        idx2 = [idx2;mesh3D_graph{idx1(j)}];
    end
    idx2 = unique(idx2);
    proc_VEL_DATA = VEL_DATA(idx2,:);
    % find the processor ids for each velocity node
    for k = 1:length(proc_poly)
        in = inpolygon(proc_VEL_DATA(:,1), proc_VEL_DATA(:,2), proc_poly(k,1).x, proc_poly(k,1).y);
        proc_VEL_DATA(in,4) = k-1;
    end
    
    % reassign the graphs
    proc_graph = [];
    proc_graph{length(idx2), 1} = [];
    for j = 1:length(idx2)
        for k = 1:length(mesh3D_graph{idx2(j)})
            new_idx = find(idx2 == mesh3D_graph{idx2(j)}(k));
            proc_graph{j,1} = [proc_graph{j,1};new_idx];
        end
    end
    
    % Print the velocity file
    fn = fullfile(input_files_path, ['c2vsim_VelCLOUD_SSMG_' num2str(ii-1,'%04d') '.h5']);
    if exist(fn,'file') == 2
        delete(fn);
    end
    
    Ndata = size(proc_VEL_DATA,1);
    
    h5create(fn,'/XYZDR',[Ndata 5], 'Datatype','single');
    h5write(fn, '/XYZDR', proc_VEL_DATA(:,[1 2 3 5 6]));
    h5create(fn,'/PROC',[Ndata 1], 'Datatype','uint32');
    h5write(fn, '/PROC', proc_VEL_DATA(:,4));
    h5create(fn,'/VXYZ',[Ndata 3], 'Datatype','single');
    h5write(fn, '/VXYZ', proc_VEL_DATA(:,[7 8 9]));
    
    % Print the Graph file
    fid = fopen(fullfile(input_files_path, ['c2vsim_VelCLOUD_SSMG_' num2str(ii-1,'%04d') '.grph']), 'w');
    for jj = 1:length(proc_graph)
        fprintf(fid, '%.2f %.2f %.2f', proc_VEL_DATA(jj,1:3));
        fprintf(fid, '%d %d', [length(proc_graph{jj}) 1]);
        fprintf(fid, ' %d', [proc_graph{jj}' jj] - 1);
        fprintf(fid, '\n');
    end
    fclose(fid);
end
```


## Initial particle positions
In this example we will randomly generate 2000 particles across the entire Central Valley and we will trace them forward starting at 3 m below the ground surface. The following code generates particles that are at least 4 km apart.
```
nParticles = 2000;
min_dist = 4000;
cnt = 0;
xmin = min(xx);
xmax = max(xx);
ymin = min(yy);
ymax = max(yy);
cv_shape = polyshape(c2vsim_outline.X, c2vsim_outline.Y);
cv_buff = polybuffer(cv_shape,-5000);
particles = [];
while cnt < nParticles
   xr = xmin + (xmax - xmin)*rand; 
   yr = ymin + (ymax - ymin)*rand; 
   in = cv_buff.isinterior(xr, yr);
   if in
       if cnt == 0
           particles = [particles; xr yr];
           cnt = cnt + 1;
       else
           dst = pdist2(particles, [xr yr]);
           if min(dst) > min_dist
               particles = [particles; xr yr];
               cnt = cnt + 1;
           end
       end
   end
end
```
Next we calculate the starting elevation
```
for ii = 1:size(particles,1)
    [c, d] = sort(sqrt((X_3310(:,1) - particles(ii,1)).^2 + (Y_3310(:,1) - particles(ii,2)).^2));
    idx = find(c <= 4000);
    w = 1./(c(idx).^3);
    w = w/sum(w);
    particles(ii,3) = sum(w.*TopElev(d(idx))) - 3;
end 
```
and last we write them to a file
```
fid = fopen(fullfile(input_files_path,'CV_scattered_particles.ich'),'w');
fprintf(fid, '# Scattered particles 50 and 100 m below gse\n');
fprintf(fid, '#\n');
fprintf(fid, '%d %d %.3f %.3f %.3f 0\n', [ones(size(particles,1),1) [1:size(particles,1)]' particles]');
fclose(fid);
```
You can get the particle input file [here](https://raw.githubusercontent.com/wiki/giorgk/ichnos/Mwrkspc/input_files03/CV_scattered_particles.dat).

## Run particle tracking
To run the code set up the two configuration files, the  main configuration file [c2vsim_CLOUD_SSM_config.ini](https://raw.githubusercontent.com/wiki/giorgk/ichnos/Mwrkspc/input_files03/c2vsim_CLOUD_SSM_config.ini) 
and the velocity configuration file [c2vsim_CLOUD_SSM_vf.ini](https://raw.githubusercontent.com/wiki/giorgk/ichnos/Mwrkspc/input_files03/c2vsim_CLOUD_SSM_vf.ini).
To run the code in parallel use the following command
```
C:\"Program Files\Microsoft MPI"\Bin\mpiexec.exe -n 4 ichnos.exe -c c2vsim_CLOUD_SSM_config.ini
```

In the following run we set the parameter `ParticlesInParallel = 500` which will force Ichnos to trace particles into groups of 500s. The purpose of this parameter is to avoid printing a large number of data into a single file which is not easy to manage.

The number after the `-n` argument is the number of processors to use. Needless to say that this number has to be consistent with the input files.

### Output without graph
The output of particle tracking code after reading the input files when graph is enabled is the following.
```
Tracing particles...
||    Simulating from 0 - 499 out of 2000
||              Number of active particles: 18 --------
||              Number of active particles: 1 --------
||              Number of active particles: 0 --------
||    Simulating from 500 - 999 out of 2000
||              Number of active particles: 13 --------
||              Number of active particles: 2 --------
||              Number of active particles: 1 --------
||              Number of active particles: 1 --------
||              Number of active particles: 1 --------
||              Number of active particles: 1 --------
||              Number of active particles: 1 --------
||              Number of active particles: 1 --------
||              Number of active particles: 0 --------
||    Simulating from 1000 - 1499 out of 2000
||              Number of active particles: 16 --------
||              Number of active particles: 0 --------
||    Simulating from 1500 - 1999 out of 2000
||              Number of active particles: 16 --------
||              Number of active particles: 0 --------
Particle tracking completed. You can now gather the streamlines by running:
./ichnos -c c2vsim_CLOUD_SSM_config.ini -g -n 4 -i 4
Ichnos Finished at Fri Oct 28 15:50:20 2022
```
In this example we set the option `ParticlesInParallel = 500` under the section [InputOutput](https://github.com/giorgk/ichnos/wiki#section-inputoutput). Therefore, Ichnos started simulating the first 500 particles. 482 particles terminated their paths within the locally owned velocity field. 18 of them continued their paths in an adjacent processor where the particle tracking terminated for the 17 and 1 particle required one more exchange. Once the tracking was completed for the first 500 particles their trajectories were printed into files and the code continued to trace the next 500 particles.   
We can see that during the second group of 500 streamlines there was one that exchanged processors 9 time. This is common when the streamlines are traced between the borders of the subomains.


### Gather mode
Up to this point each processor has printed the particle trajectories in separate files. Nevertheless, there are particles that their trajectories have been printed in multiple files.
To join the particle trajectories we have to run the code in `gather` mode. At the very end, the code provides an important information about the gather command and the appropriate parameters.

Run in gather mode as
```
./ichnos -c c2vsim_config_multi.ini -g -n 4 -i 4
```
Note that in the gather mode the code should run using one processor only. The output of the code is similar to the following
```
Reading input data...
--> Configuration file: c2vsim_CLOUD_SSM_config.ini
Reading ... OUT_01/CLOUD_SSM_ireal_0000_iter_0000_proc_0000.traj
Reading ... OUT_01/CLOUD_SSM_ireal_0000_iter_0000_proc_0001.traj
Reading ... OUT_01/CLOUD_SSM_ireal_0000_iter_0000_proc_0002.traj
Reading ... OUT_01/CLOUD_SSM_ireal_0000_iter_0000_proc_0003.traj
Reading ... OUT_01/CLOUD_SSM_ireal_0000_iter_0001_proc_0000.traj
Reading ... OUT_01/CLOUD_SSM_ireal_0000_iter_0001_proc_0001.traj
Reading ... OUT_01/CLOUD_SSM_ireal_0000_iter_0001_proc_0002.traj
Reading ... OUT_01/CLOUD_SSM_ireal_0000_iter_0001_proc_0003.traj
Reading ... OUT_01/CLOUD_SSM_ireal_0000_iter_0002_proc_0000.traj
Reading ... OUT_01/CLOUD_SSM_ireal_0000_iter_0002_proc_0001.traj
Reading ... OUT_01/CLOUD_SSM_ireal_0000_iter_0002_proc_0002.traj
Reading ... OUT_01/CLOUD_SSM_ireal_0000_iter_0002_proc_0003.traj
Reading ... OUT_01/CLOUD_SSM_ireal_0000_iter_0003_proc_0000.traj
Reading ... OUT_01/CLOUD_SSM_ireal_0000_iter_0003_proc_0001.traj
Reading ... OUT_01/CLOUD_SSM_ireal_0000_iter_0003_proc_0002.traj
Reading ... OUT_01/CLOUD_SSM_ireal_0000_iter_0003_proc_0003.traj
Ichnos Finished at Thu Oct 27 02:46:07 2022
```
This will generate 4 files with name `prefix_ireal_0000_gather_iter_####.traj` where the `iter` number will be from 0 to the `-i` flag minus 1 e.g 0000, 0001, 0002, 0003

The following figure shows the trajectories of the particles coloured according to their velocity and travel time.
<img src="img/CVmapVelTime.png" alt="URFs for well 4" width="600"/>
