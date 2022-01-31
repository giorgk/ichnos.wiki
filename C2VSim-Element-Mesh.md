# Setting up input files for Element based interpolation with Mesh2D structure
The first step is to setup C2VSim to generate the required data. This is described [here](https://github.com/giorgk/ichnos/wiki/C2VSIM-single-processor#setup-c2vsim-simulation)


Let's now set some common paths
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
STRAT = readIWFM_Stratigraphy(fullfile(c2vsim_path,'Preprocessor',"C2VSimFG_Stratigraphy.dat"), size(ND,1), 105);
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
Here we will use the mesh type to set up the top and bottom function. 
In addition, we will use as top function the average water table elevation of the last decade.

Read the groundwater heads
```
Heads = readIWFM_headalloutput(fullfile(c2vsim_path,'Results',"C2VSimFG_GW_HeadAll.out"));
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
First read the Velocity
```
VelOut = readIWFM_Velocity(fullfile(c2vsim_path,'Results','C2VSimFG_GW_VELOUTFL.out'), 32537, 4, 1000);
```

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
```
fid = fopen(fullfile(input_files_path,'c2vsim_VelELEM_SS_000.ich'),'w');
fprintf(fid,'%.3f %.3f %.3f\n', VEL_DATA');
fclose(fid);
```

