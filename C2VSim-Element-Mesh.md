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
VelOut = readIWFM_Velocity(fullfile(c2vsim_path,'Results','C2VSimFG_GW_VELOUTFL.out'), 32537, 4);
```
Calculate the element and face areas. These will be used later
```
el_area = zeros(size(MSH,1),1);
face_area = zeros(size(MSH,1),4);
BC_elem = zeros(size(MSH,1),2);
for ii = 1:size(MSH,1)
    n = 4;
    if MSH(ii,4) == 0
        n = 3;
    end
    BC_elem(ii,:) = [mean(ND_3310(MSH(ii,1:n),1)) mean(ND_3310(MSH(ii,1:n),2))];
    el_area(ii,1) = polyarea(ND_3310(MSH(ii,1:n),1), ND_3310(MSH(ii,1:n),2));
    
    bc_lay = mean(Lay(MSH(ii,1:n),:));
    bc_lay = abs(diff(bc_lay));
    
    tmp_area = zeros(length(bc_lay),1);
    for j = 1:n
        dst = pdist([BC_elem(ii,:); ND_3310(MSH(ii,j),:)]);
        nd_lay = abs(diff(Lay(MSH(ii,j),:)));
        xx = [0 dst dst 0];
        for ilay = 1:length(bc_lay)
            yy = [0 0 nd_lay(ilay) bc_lay(ilay)];
            tmp_area(ilay,1) = tmp_area(ilay,1) + polyarea(xx,yy);
        end
    end
    face_area(ii,:)  = 2*tmp_area'/(n-1);
end
```
We will also calculate the specific yield to set it as the aquifer porosity.
Read the parameters.

```
GW_param = readIWFM_Node_Param(fullfile(c2vsim_path,'Simulation','Groundwater','C2VSimFG_Groundwater1974.dat'));
```
The groundwater parameters are defined on the nodes. Therefore, we have to distribute them to the elements. To do so we need to get the node weights
```
GB_bud_info = h5info(fullfile(c2vsim_path, 'Results','C2VSimFG_GW_ZBudget.hdf'));
ElemNodesAreas = h5read(GB_bud_info.Filename,...
    [GB_bud_info.Groups(1).Name GB_bud_info.Name GB_bud_info.Groups(1).Datasets(16).Name])';
```
Distribute the specific yield to elements
```
SY_elem = zeros(size(MSH,1),4);
for ii = 1:size(ND_3310,1)
    [elems, JJ] = find(MSH == ii);
    nd_area = zeros(length(elems),1);
    for j = 1:length(elems)
        nd_area(j,1) = ElemNodesAreas(elems(j),JJ(j));
    end
    nd_area = nd_area./sum(nd_area);
    for j = 1:length(elems)
        SY_elem(elems(j),:) = SY_elem(elems(j),:) + GW_param.PN(ii,:)*nd_area(j);
    end
end
```
Convert the velocity from `acft/month` to `m/day`
```
start_date = datetime(1973,10,1);
tm = start_date + calmonths(0:503)';
ndays = eomday(year(tm), month(tm));

for ii = 1:4
    VX_lay{ii,1} = (((1233.48 * VelOut.VX(:,:,ii))./face_area(:,ii))'./ndays)'./SY_elem(:,ii);
    VY_lay{ii,1} = (((1233.48 * VelOut.VY(:,:,ii))./face_area(:,ii))'./ndays)'./SY_elem(:,ii);
    VZ_lay{ii,1} = (((1233.48 * VelOut.VZ(:,:,ii))./el_area)'./ndays)'./SY_elem(:,ii);
end
```
Calculate a steady state velocity of the last decade
```
VX_SS = zeros(size(VelOut.VX,1), size(VelOut.VX,3));
VY_SS = zeros(size(VelOut.VX,1), size(VelOut.VX,3)); 
VZ_SS = zeros(size(VelOut.VX,1), size(VelOut.VX,3)); 
for ii = 1:4
    VX_SS(:,ii) = mean(VX_lay{ii,1}(:,385:504),2);
    VY_SS(:,ii) = mean(VY_lay{ii,1}(:,385:504),2);
    VZ_SS(:,ii) = mean(VZ_lay{ii,1}(:,385:504),2);
end
```
Format and write velocity to input files
```
VXYZ = [reshape(VX_SS, size(VX_SS,1)*size(VX_SS,2),1)...
        reshape(VY_SS, size(VY_SS,1)*size(VY_SS,2),1)...
        reshape(VZ_SS, size(VZ_SS,1)*size(VZ_SS,2),1)
        ];

mult = 0.000001;
fid = fopen(fullfile(input_files_path,'c2vsim_VelELEM_SS_000.ich'),'w');
fprintf(fid,'%.5f %.5f %.5f\n', [VXYZ/mult]');
fclose(fid);
```
