# Setting up input files for Node based interpolation with Mesh2D structure

The first step is to setup C2VSim to generate the required data. This is described [here](https://github.com/giorgk/ichnos/wiki/C2VSIM-single-processor#setup-c2vsim-simulation)

Let's now set some common paths
```
c2vsim_path = fullfile('path','to','C2VsimV1','c2vsim-working');
input_files_path = fullfile('path','to','input','files');
```

## Mesh data
The preparation of the mesh data is described [here](https://github.com/giorgk/ichnos/wiki/C2VSim-Element-Mesh#mesh-data)

## Domain data
[See here](https://github.com/giorgk/ichnos/wiki/C2VSim-Element-Mesh#domain-data)

## Velocity data
### Prerequisite steps
Let's first do some preprocessing steps
```
c2vsim_path = fullfile('..','C2VsimV1','c2vsim-working');
ft2m = 0.3048; 
start_date = datetime(1973,10,1);
tm = start_date + calmonths(0:503)';
ndays = eomday(year(tm), month(tm));
```
Get node, mesh, stratigraphy data
```
ND = readIWFM_Nodes(fullfile(c2vsim_path,'Preprocessor',"C2VSimFG_Nodes.dat"));
MSH = readIWFM_Elements(fullfile(c2vsim_path,'Preprocessor',"C2VSimFG_Elements.dat"), 32537, 142);
MSH(:,[1 6]) = [];
STRAT = readIWFM_Stratigraphy(fullfile(c2vsim_path,'Preprocessor',"C2VSimFG_Stratigraphy.dat"), size(ND,1), 105);
```
Convert Nodes to 3310
```
[lat,lon] = projinv(projcrs(26910),ND(:,1), ND(:,2));
[ND_3310(:,1), ND_3310(:,2)] = projfwd(projcrs(3310),lat, lon);
```
Calculate Layer elevations
```
Lay(:,1) = STRAT(:,2)*ft2m;
cnt = 3;
for ii = 2:5
    Lay(:,ii) = Lay(:,ii-1) - sum(STRAT(:,cnt:cnt+1),2)*ft2m;
    cnt = cnt+2;
end
```
Calculate element centers and area
```
BC_elem = zeros(size(MSH,1),2);
area_elem = zeros(size(MSH,1),1);
for ii = 1:size(MSH,1)
    n = 4;
    if MSH(ii,4) == 0
        n = 3;
    end
    BC_elem(ii,:) = [mean(ND(MSH(ii,1:n),1)) mean(ND(MSH(ii,1:n),2))];
    area_elem(ii,1) = polyarea(ND_3310(MSH(ii,1:n),1), ND_3310(MSH(ii,1:n),2));
end
```
Read specific yield
```
GW_param = readIWFM_Node_Param(fullfile(c2vsim_path,'Simulation','Groundwater','C2VSimFG_Groundwater1974.dat'));
```
Get the information of the groundwater budget file
```
GB_bud_info = h5info(fullfile(c2vsim_path, 'Results','C2VSimFG_GW_ZBudget.hdf'));
```
Read element Node weights
```
ElemNodesAreas = h5read(GB_bud_info.Filename,...
    [GB_bud_info.Groups(1).Name GB_bud_info.Name GB_bud_info.Groups(1).Datasets(16).Name])';
ElemNodesAreas_wgh = ElemNodesAreas./sum(ElemNodesAreas,2);
```
Calculate the node area of influence
```
id_lin = reshape(MSH, size(MSH,1)*size(MSH,2),1);
ar_lin = reshape(ElemNodesAreas, size(MSH,1)*size(MSH,2),1);
id_zero = find(id_lin == 0);
id_lin(id_zero,:)=[];
ar_lin(id_zero,:)=[];
area_node = full(sparse(id_lin,ones(length(id_lin),1), ar_lin));
```

### Getting to velocity 
C2VSim does not provide the velocity on the nodes.

IWFM provides the following velocity information:

1. __Face flows__ This is the water flow that passes through the element faces. This can be used to obtain horizontal velocity for each layer
2. __Vertical flows__ This is water that is exchanged between the layers
3. __Deep percolation__ This is the water that is infiltrated in the water table. It can be used to derive the vertical velocity for the top layer.

All the data can be retrieved from the groundwater budget file.
First let's read the info of the file. 
(See [here](http://subsurface.gr/reading-iwfm-c2vsim-output-files/) more info on how to read the hdf5 files)
```
GB_bud_info = h5info(fullfile(c2vsim_path, 'Results','C2VSimFG_GW_ZBudget.hdf'));
```

#### Vertical flow data
Read the Deep percolation from the first layer and the vertical flows from layers 2-4
```
DP_flows = h5read(GB_bud_info.Filename,...
    [GB_bud_info.Groups(2).Name GB_bud_info.Name GB_bud_info.Groups(2).Datasets(5).Name]);
for ii = 1:3
    VertFlows{ii,1} = h5read(GB_bud_info.Filename,...
    [GB_bud_info.Groups(1+ii).Name GB_bud_info.Name GB_bud_info.Groups(1+ii).Datasets(29).Name]);
end
```
