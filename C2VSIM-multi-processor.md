C2VSIM multiprocessor

Before preparing the input data setup the C2VSim. This is identical to single processing and it is described [here](https://github.com/giorgk/ichnos/wiki/C2VSIM-single-processor#setup-c2vsim-simulation).

## Domain configuration
### Domain outline
See [here](https://github.com/giorgk/ichnos/wiki/C2VSIM-single-processor#domain-outline)
### Top - Bottom function
See [here](https://github.com/giorgk/ichnos/wiki/C2VSIM-single-processor#top---bottom-function)

### Processors polygons

In multi-core simulation each core contains a subset of the velocity cloud. The processor polygon file contains the boundaries of the 2D polygons that split the entire domain. Ideally the split should be so that each processor contains roughly the same number of velocity points. However, for demonstration purposes here we will split the domain into 4 subdomains using a rather simplistic way.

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
    proc_poly(ii,1).x = [min(xx) max(xx) max(xx) min(xx)]';
    proc_poly(ii,1).y = [ymin ymin ymin+Dy ymin+Dy]';
    ymin = ymin + Dy;
end
```
Let's visualize the subdomains
```
hold on
plot(xx,yy)
for ii = 1:4
    plot(proc_poly(ii,1).x([1 2 3 4 1]), proc_poly(ii,1).y([1 2 3 4 1])) 
end
```
<img src="img/cv_split_4_subdomains.png" alt="URFs for well 4" width="200"/>

The velocity points are then associated with a processor id.


#### **Point Cloud without Graph** 
 For **Cloud** type without graph, each processor contains a number of points that lie inside and around the processor polygon. These points are defined by the extended processor polygons. To define the extended polygons we set a buffer value and offset outwards the processor polygons. The buffer is an important parameter. A rule of thumb to set an appropriate value is to examine an area with low density of velocity points and set the buffer so that there are at least 2 velocity nodes outside the processor polygon.

In our example we set the buffer width to 5 km. The extended polygons are the calculated as
```
buffer = 5000;
for ii = 1:4
    ext_poly(ii,1).x = proc_poly(ii,1).x + [-buffer; buffer; buffer ; -buffer ];
    ext_poly(ii,1).y = proc_poly(ii,1).y + [-buffer; -buffer; buffer ; buffer ];
end
```
The following snippet plots the velocity points the processor polygons and the extended polygons with buffer = 5000. We have also zoom to a low density area and we can see that at least two velocity points are included in the buffer zone.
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

Last we can print the data into the files
- Processor polygon file
```
fid = fopen(fullfile(input_files_path, 'c2vsim_4proc_polys.ich'), 'w');
fprintf(fid,'%d\n', length(proc_poly));
for ii = 1:length(proc_poly)
   fprintf(fid, '%d %d\n', [ii-1 length(proc_poly(ii,1).x)]); 
   fprintf(fid, '%.2f %.2f\n', [proc_poly(ii,1).x proc_poly(ii,1).y]');
end
fclose(fid);
```
- Extended polygon file (In the current version this is not use)
```
fid = fopen(fullfile(input_files_path, 'c2vsim_4ext_polys.ich'), 'w');
fprintf(fid,'%d\n', length(ext_poly));
for ii = 1:length(ext_poly)
   fprintf(fid, '%d %d\n', [ii-1 length(ext_poly(ii,1).x)]); 
   fprintf(fid, '%.2f %.2f\n', [ext_poly(ii,1).x ext_poly(ii,1).y]');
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
    VEL_DATA(in,4) = ii - 1;
end
```
#### **Point Cloud without Graph** 
Next we can write the data as either ASCII or HDF5  
- ASCII 
```
for ii = 1:length(ext_poly)
    in = inpolygon(VEL_DATA(:,1), VEL_DATA(:,2), ext_poly(ii,1).x, ext_poly(ii,1).y);
    fid = fopen(['c2vsim_SS_05_15_4proc_' num2str(ii-1,'%04d') '.ich'],'w');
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

#### **Point Cloud with Graph** 
In multi-processing the generation of a graph is a bit complex because we have to reassign the ids of the nodes. However, we do not need to assign a buffer for an extended polygon as the following loop takes care of that. The loop has many nested loops and it is quite time-consuming. But you need to do it only once.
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
    fn = fullfile(input_files_path, ['c2vsim_SS_05_15_4proc_' num2str(ii-1,'%04d') '.h5']);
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
    fid = fopen(fullfile(input_files_path, ['c2vsim_SS_05_15_4proc_' num2str(ii-1,'%04d') '.grph']), 'w');
    for jj = 1:length(proc_graph)
        fprintf(fid, '%d', length(proc_graph{jj}));
        fprintf(fid, ' %d', proc_graph{jj});
        fprintf(fid, '\n');
    end
    fclose(fid);
    
end
```


## Initial particle positions
In this example we will randomly generate 1000 particles across the entire Central Valley and we will trace them backwards starting 50 and 100 m below the ground surface. The following code generates particles that are at least 5 km apart.
```
nParticles = 1000;
min_dist = 5000;
cnt = 0;
xmin = min(xx);
xmax = max(xx);
ymin = min(yy);
ymax = max(yy);
cv_shape = polyshape(c2vsim_outline.X, c2vsim_outline.Y);
particles = [];
while cnt < nParticles
   xr = xmin + (xmax - xmin)*rand; 
   yr = ymin + (ymax - ymin)*rand; 
   in = cv_shape.isinterior(xr, yr);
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
Ftop = scatteredInterpolant(X_3310, Y_3310, TopElev, 'linear');
Fbot = scatteredInterpolant(X_3310, Y_3310, Bottom_elev, 'linear');
pTop = Ftop(particles(:,1),particles(:,2));
pBot = Fbot(particles(:,1),particles(:,2));
idx = find(pTop - 100 > pBot);
particles(idx,3) = pTop(idx) - 50; 
particles(idx,4) = pTop(idx) - 100;
idx = find(pTop - 100 < pBot);
particles(idx,3) = pBot(idx) +10;
particles(idx,4) = (pTop(idx) + pBot(idx))/2;
particles = [particles(:,[1 2 4]); particles(:,[1 2 3])];
```
and last we write them to a file
```
fid = fopen(fullfile(input_files_path,'CV_scattered_particles.ich'),'w');
fprintf(fid, '# Scattered particles 50 and 100 m below gse\n');
fprintf(fid, '#\n');
fprintf(fid, '%d %d %.3f %.3f %.3f 0\n', [ones(size(particles,1),1) [1:size(particles,1)]' particles]');
fclose(fid);
```
## Run particle tracking
To run the code set up the two configuration files, the  main configuration file [c2vsim_CLOUD_config_multi.ini](https://github.com/giorgk/ichnos/blob/master/WikiExamples/CLOUD/c2vsim_CLOUD_config_multi.ini) 
and the velocity configuration file [c2vsim_CLOUD_vf_mulit.ini](https://github.com/giorgk/ichnos/blob/master/WikiExamples/CLOUD/c2vsim_CLOUD_vf_mulit.ini).
To run the code in parallel use the following command
```
C:\"Program Files\Microsoft MPI"\Bin\mpiexec.exe -n 4 ichnos.exe -c c2vsim_CLOUD_config_multi.ini
```
The number after the `-n` argument is the number of processors to use. Needless to say that this number has to be consistent with the input files.

### Output without graph
The output of particle tracking code after finishing reading the input files will be similar to this.
```
Tracing particles...
||    Simulating from 0 - 299 out of 1000
||              Number of active particles: 2 --------
||              Number of active particles: 0 --------
||    Simulating from 300 - 599 out of 1000
I have found 2 points around (-22168.6,-77833.4,49.2548) within the initial diameter of 3000. Consider increasing the Initial diameter
I have found 2 points around (-18377.3,-87159.4,49.6828) within the initial diameter of 3000. Consider increasing the Initial diameter
I have found 2 points around (-133816,140754,25.5416) within the initial diameter of 3000. Consider increasing the Initial diameter
||              Number of active particles: 5 --------
||              Number of active particles: 0 --------
||    Simulating from 600 - 899 out of 1000
||              Number of active particles: 4 --------
||              Number of active particles: 0 --------
||    Simulating from 900 - 999 out of 1000
||              Number of active particles: 1 --------
||              Number of active particles: 0 --------
Particle tracking completed. You can now gather the streamlines by running:
./ichnos -c c2vsim_config_multi.ini -g -n 4 -i 4
Ichnos Finished at Fri Sep 10 13:30:08 2021
```
In this example we set the option `ParticlesInParallel = 300` under the section [InputOutput](https://github.com/giorgk/ichnos/wiki#section-inputoutput). Therefore, Ichnos started simulating the first 300 particles. 298 particles terminated their paths within the locally owned the processor velocity field. 2 of them required to continue their paths in a nearby processor. This process continue until all particles have been traced.

In the above output we see a warning that only 2 points were found in the vicinity of the current particle position. This warning requires further examination. For example in our case we clearly see that more than 3 points lie inside the circle with 3 km diameter. The algorithm however found only 2 because the particle position was very close to the top boundary and only 2 velocity points were close to that elevation. In this case the initial diameter should not be changed.

<img src="img/warning_example.png" alt="URFs for well 4" width="400"/>

### Output with graph
Using graph the initial diameter is not used and therefore there is no need for guessing an appropriate value.

### Gather mode
Up to this point each processor has printed the particle trajectories in separate files. Nevertheless, there are particles that their trajectories have been printed in multiple files.
To join the particle trajectories we have to run the code in `gather` mode. At the very end the code provides an important hint about the gather command and the appropriate parameters.

Run in gather mode as
```
./ichnos -c c2vsim_config_multi.ini -g -n 4 -i 4
```
Note that in the gather mode we run the code using one processor only. The output of the code is similar to the following
```
Reading ... c2vsim_SS_multi__ireal_0000_iter_0000_proc_0000.traj
Reading ... c2vsim_SS_multi__ireal_0000_iter_0000_proc_0001.traj
Reading ... c2vsim_SS_multi__ireal_0000_iter_0000_proc_0002.traj
Reading ... c2vsim_SS_multi__ireal_0000_iter_0000_proc_0003.traj
Reading ... c2vsim_SS_multi__ireal_0000_iter_0001_proc_0000.traj
Reading ... c2vsim_SS_multi__ireal_0000_iter_0001_proc_0001.traj
Reading ... c2vsim_SS_multi__ireal_0000_iter_0001_proc_0002.traj
Reading ... c2vsim_SS_multi__ireal_0000_iter_0001_proc_0003.traj
Reading ... c2vsim_SS_multi__ireal_0000_iter_0002_proc_0000.traj
Reading ... c2vsim_SS_multi__ireal_0000_iter_0002_proc_0001.traj
Reading ... c2vsim_SS_multi__ireal_0000_iter_0002_proc_0002.traj
Reading ... c2vsim_SS_multi__ireal_0000_iter_0002_proc_0003.traj
Reading ... c2vsim_SS_multi__ireal_0000_iter_0003_proc_0000.traj
Reading ... c2vsim_SS_multi__ireal_0000_iter_0003_proc_0001.traj
Reading ... c2vsim_SS_multi__ireal_0000_iter_0003_proc_0002.traj
Reading ... c2vsim_SS_multi__ireal_0000_iter_0003_proc_0003.traj
```
This will generate 4 files with name `prefix_ireal_0000_gather_iter_####.traj` where the `iter` number will be from 0 to the `-i` flag minus 1 e.g 0000, 0001, 0002, 0003

The following figure shows the trajectories of some particles in the area around Kaweah and Kings river.
<img src="img/img4.png" alt="URFs for well 4" width="600"/>
