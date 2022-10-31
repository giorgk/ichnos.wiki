# Set up input files for Element based interpolation with MESH2D structure type
The first step is to setup C2VSim to generate the required data. This is described [here](https://github.com/giorgk/ichnos/wiki/C2VSIM-single-processor#setup-c2vsim-simulation)


Set some common paths
```
c2vsim_path = fullfile('path','to','C2VsimV1','c2vsim-working');
input_files_path = fullfile('path','to','input','files');
```

## Mesh data
Make sure that the `matlab` folder of the [gwtools](https://github.com/UCD-GW-Nitrate/gwtools) can be found the path list of Matlab.

### Node file
Read Node file and convert the data to [EPSG 3310](https://epsg.io/?q=3310). 
By default, C2VSim uses [EPSG 26910](https://epsg.io/?q=26910)
```
ND = readIWFM_Nodes(fullfile(c2vsim_path,'Preprocessor',"C2VSimFG_Nodes.dat"));
[lat,lon] = projinv(projcrs(26910),ND(:,1), ND(:,2));
[ND_3310(:,1), ND_3310(:,2)] = projfwd(projcrs(3310),lat, lon);
```
Write the input file
```
fid = fopen(fullfile(input_files_path,'c2vsim_Nodes.ich'),'w');
fprintf(fid,'%.3f %.3f\n', ND_3310');
fclose(fid);
```

### Mesh file
Read the mesh data and write the mesh file
```
MSH = readIWFM_Elements(fullfile(c2vsim_path,'Preprocessor',"C2VSimFG_Elements.dat"), 32537, 142);
MSH(:,[1 6]) = [];
fid = fopen(fullfile(input_files_path,'c2vsim_MSH.ich'),'w');
fprintf(fid,'%d %d %d %d %d\n', [MSH ones(size(MSH,1),1)]');
fclose(fid);
```

### Elevation file
Read the data and convert to meters
```
STRAT = readIWFM_Stratigraphy(fullfile(c2vsim_path,'Preprocessor',"C2VSimFG_Stratigraphy.dat"), size(ND,1), 4, 105);
ft2m = 0.3048;
Lay(:,1) = STRAT(:,2)*ft2m;
cnt = 3;
for ii = 2:5
    Lay(:,ii) = Lay(:,ii-1) - sum(STRAT(:,cnt:cnt+1),2)*ft2m;
    cnt = cnt+2;
end
```
Write the input file
```
fid = fopen(fullfile(input_files_path,'c2vsim_ELEV.ich'),'w');
fprintf(fid,'%.3f %.3f %.3f %.3f %.3f\n', Lay');
fclose(fid);
```

## Domain Data
### Domain outline
To prepare the outline of the domain [see here](https://github.com/giorgk/ichnos/wiki/C2VSIM-single-processor#domain-outline)

### Top and Bottom
Here we will use the mesh type to set up the top and bottom elevation functions. 
In addition, we will use as top function the average water table elevation of the last decade.

Read or load the groundwater heads
```
Heads = readIWFM_headalloutput(fullfile(c2vsim_path,'Results',"C2VSimFG_GW_HeadAll.out"), size(ND,1), 4, 505, 1);
```
or
```
load(fullfile(c2vsim_path,"GW_Heads.mat"));
```
Calculate average head for the last decade
```
Head_av = zeros(size(ND_3310,1),1);
for ii = 386:505
    Head_av = Head_av + Heads{ii,2}(:,1)*ft2m;
end
Head_av = Head_av/length(386:505);
```

Set the heads with values above the ground surface, equal to ground surface
```
idx = find(Head_av > Lay(:,1));
Head_av(idx,:) = Lay(idx,1);
```
Write the data as a MESH2D function
```
fid = fopen(fullfile(input_files_path,'c2vsim_Top_MESH.ich'),'w');
fprintf(fid, 'MESH2D\n');
fprintf(fid, '%d %d %.2f\n', [size(ND_3310,1) size(MSH,1) 3000]);
fprintf(fid,'%.3f %.3f %.3f %.3f\n', [ND_3310 Head_av Lay(:,end)]');
fprintf(fid,'%d %d %d %d\n', MSH');
fclose(fid);
```

## Velocity data
First read/load the Velocity
```
VelOut = readIWFM_Velocity(fullfile(c2vsim_path,'Results','C2VSimFG_GW_VELOUTFL.out'), 32537, 4, 1000);
```
or
```
load(fullfile(c2vsim_path,'..','GW_Velocity.mat'));
```
### STEADY STATE
Create an average velocity flow field for the last decade of the simulation
```
for ii = 1:size(VelOut.VX,3)
    Vx_av(:,ii) = mean(VelOut.VX(:,385:504,ii),2);
    Vy_av(:,ii) = mean(VelOut.VY(:,385:504,ii),2);
    Vz_av(:,ii) = mean(VelOut.VZ(:,385:504,ii),2);
end
```
Convert the velocity units from FT/MON to m/day.
```
Vx_av = Vx_av .* (0.3048/30.437);
Vy_av = Vy_av .* (0.3048/30.437);
Vz_av = Vz_av .* (0.3048/30.437);
```
Prepare and reshape the data for printing:
```
nvel_p = size(Vz_av,1)*size(Vz_av,2);
mult = 1000000;
VEL_DATA = [
    reshape(Vx_av, nvel_p, 1)*mult ... % VX
    reshape(Vy_av, nvel_p, 1)*mult ... % VY
    reshape(Vz_av, nvel_p, 1)*mult ... % VZ
];
```
Print the velocity file
- ASCII format
```
fid = fopen(fullfile(input_files_path,'c2vsim_VelELEM_SS_000.ich'),'w');
fprintf(fid,'%.3f %.3f %.3f\n', VEL_DATA');
fclose(fid);
```
- HDF5 format
```
fname = fullfile(input_files_path,'c2vsim_VelELEM_SS_000.h5');
h5create(fname,'/VXYZ',[size(VEL_DATA,1) 3], 'Datatype','single');
h5write(fname, '/VXYZ', VEL_DATA);
```

To run Ichnos on a single processor execute the following on a terminal
```
ichnos.exe -c c2vsim_MESH2D_ELEM_SS_config.ini
```
The links point to the [main input file](https://raw.githubusercontent.com/wiki/giorgk/ichnos/Mwrkspc/input_files01/c2vsim_MESH2D_ELEM_SS_config.ini) and the [velocity configuration file](https://raw.githubusercontent.com/wiki/giorgk/ichnos/Mwrkspc/input_files01/c2vsim_MESH2D_ELEM_SS_vf.ini)


Read the results in matlab as
```
s = readICHNOStraj(fullfile('input_files01','OUT_ELEM','MESH2D_SS_ELEM_iter_0000.traj'));
```
If the number of particles is very large you can run the code in multi core mode as 
```
C:\"Program Files\Microsoft MPI"\Bin\mpiexec.exe -n 4 ichnos.exe -c c2vsim_MESH2D_ELEM_SS_config.ini
```
The above command runs the program on 4 processors and the results are printed into 4 files.

#### TRANSIENT STATE
In transient state each velocity component is a separate 2D matrix so that the first rows correspond to the data of the first layer then the second etc...
We will use data from the last decade of the simulation.
```
days_per_month = eomday(VelOut.YMD(:,1), VelOut.YMD(:,2));
Vx_m_day = VelOut.VX;
Vy_m_day = VelOut.VY;
Vz_m_day = VelOut.VZ;
for ii = 1:length(days_per_month)
    Vx_m_day(:,ii,:) = 0.3048 .* Vx_m_day(:,ii,:) ./ days_per_month(ii);
    Vy_m_day(:,ii,:) = 0.3048 .* Vy_m_day(:,ii,:) ./ days_per_month(ii);
    Vz_m_day(:,ii,:) = 0.3048 .* Vz_m_day(:,ii,:) ./ days_per_month(ii);
end
```
```
VX = [];
VY = [];
VZ = [];
for ii = 1:4
    VX = [VX; VelOut.VX(:,385:504,ii)];
    VY = [VY; VelOut.VY(:,385:504,ii)];
    VZ = [VZ; VelOut.VZ(:,385:504,ii)];
end
```
- ASCII   
For ASCII format each component is a separate file with the correct suffix (e.g. prefixV#_procid.suffix)
```
% VX
frmt = ['%.3f' repmat(' %.3f',1,119) '\n'];
fid = fopen(fullfile(input_files_path,'c2vsim_VelELEM_TR_VX_000.ich'),'w');
fprintf(fid,frmt, VX');
fclose(fid);

% VY
fid = fopen(fullfile(input_files_path,'c2vsim_VelELEM_TR_VY_000.ich'),'w');
fprintf(fid,frmt, VY');
fclose(fid);

% VZ
fid = fopen(fullfile(input_files_path,'c2vsim_VelELEM_TR_VZ_000.ich'),'w');
fprintf(fid,frmt, VZ');
fclose(fid);
```

- HDF5   
For HDF5 format all velocity components are printed into one file under different datasets:
```
prefix = fullfile('input_files01','c2vsim_VelELEM_TR_');
h5create([prefix '000.h5'],'/VX',[size(VX,1) size(VX,2)], 'Datatype','single');
h5write([prefix '000.h5'], '/VX', mult*VX);
h5create([prefix '000.h5'],'/VY',[size(VY,1) size(VY,2)], 'Datatype','single');
h5write([prefix '000.h5'], '/VY', mult*VY);
h5create([prefix '000.h5'],'/VZ',[size(VZ,1) size(VZ,2)], 'Datatype','single');
h5write([prefix '000.h5'], '/VZ', mult*VZ);
```

The model runs in a similar way as in the steady state:
```
ichnos.exe -c c2vsim_MESH2D_ELEM_TR_config.ini
```
The links point to the [main input file](https://raw.githubusercontent.com/wiki/giorgk/ichnos/Mwrkspc/input_files01/c2vsim_MESH2D_ELEM_TR_config.ini) and the [velocity configuration file](https://raw.githubusercontent.com/wiki/giorgk/ichnos/Mwrkspc/input_files01/c2vsim_MESH2D_ELEM_TR_vf.ini)
