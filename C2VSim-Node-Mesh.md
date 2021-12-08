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
This is going to be a long process!! :weary:
### Prerequisite steps
Let's first do some preprocessing steps
```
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
Calculate the nodes area of influence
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
2. __Vertical flows__ This is the water that is exchanged between the layers
3. __Deep percolation__ This is the water that is infiltrated in the water table. It can be used to derive the vertical velocity for the top layer.

All the data can be retrieved from the groundwater budget file.
In the previous step we already read the info for the budget file 
(See [here](http://subsurface.gr/reading-iwfm-c2vsim-output-files/) more info on how to read the hdf5 files)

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
Vertical flows are already calculated per node. The deep percolation however is calculated per element. The following distributes the deep percolation to nodes.
```
DP_flow_nodes = zeros(size(ND_3310,1), size(DP_flows,2));
for ii = 1:size(DP_flows,2)
    tmp = reshape(ElemNodesAreas_wgh.*DP_flows(:,ii), size(MSH,1)*size(MSH,2), 1);
    tmp(id_zero,:)=[];
    DP_flow_nodes(:,ii) = full(sparse(id_lin,ones(length(id_lin),1), tmp));
end
```
Next we will put the deep percolation and vertical flow in one variable. We will also convert them from `cuft/month` to `m/day`.  We will also divide them with the `Sy` and reverse the signs as the positive deep percolation and vertical flows point downward
```
VertFlowsFinal{1,1} =  -((((ft2m^3)*DP_flow_nodes)./area_node)'./ndays)'./GW_param.PN(:,1);
for ii = 2:4
    VertFlowsFinal{ii,1} =  -((((ft2m^3)*VertFlows{ii-1,1})./area_node)'./ndays)'./GW_param.PN(:,ii);
end
```
So far we have assigned the vertical component of velocity to the mesh nodes. Next we will interpolate the face velocities to the horizontal components of node velocities.

Read the faces. In the `faces` variable each face consists of the two element ids that share that face.
```
faces = h5read(GB_bud_info.Filename,...
    [GB_bud_info.Groups(1).Name GB_bud_info.Name GB_bud_info.Groups(1).Datasets(18).Name])';
```

Read the face velocities for each layer
```
clear FaceFlows
for ii = 1:4
    FaceFlows{ii,1} = h5read(GB_bud_info.Filename,...
    [GB_bud_info.Groups(1+ii).Name GB_bud_info.Name GB_bud_info.Groups(1+ii).Datasets(9).Name]);
end
```
The next task is to identify which faces each element consists of and the direction of flow for each face. 
This is a lengthy code which can be found in this [gist](https://gist.github.com/giorgk/65316efa9d6b520658f13268c87ad17b)

The result of the above gist is the variable `MSH_faces` which contains the face ids that compose each element. If the id is negative then the flow direction is toward the element.

Next we have to identify the face centers and the direction of the faces. This is another involved loop which can be found [here](https://gist.github.com/giorgk/ca8609773e4651bc96d557bcede27e26)

The `face_CC_NRM` variable contains the coordinates of the faces centers and the normals.

Next calculate the face areas
```
face_areas = zeros(size(face_nodes,1),4);
for ii = 1:size(face_nodes,1)
    dst = pdist(ND_3310(face_nodes(ii,:),:));
    xx = [0 dst dst 0];
    for jj = 1:4
        dst_nda = Lay(face_nodes(ii,1),jj) - Lay(face_nodes(ii,1),jj+1);
        dst_ndb = Lay(face_nodes(ii,2),jj) - Lay(face_nodes(ii,2),jj+1);
        yy = [0 0 dst_nda dst_ndb];
        face_areas(ii,jj) = polyarea(xx,yy);
    end
end
```
Convert the face flows from `cuft/month` to `m/day`
```
for ii = 1:length(FaceFlows)
    FaceFlows_m_days{ii,1} = ((((ft2m^3)*FaceFlows{ii,1})./face_areas(:,ii))'./ndays)';
end
```
Calculate the horizontal velocity components
```
for ii = 1:length(FaceFlows_m_days)
    VX_face{ii,1} = FaceFlows_m_days{ii,1}.*face_CC_NRM(:,3);
    VY_face{ii,1} = FaceFlows_m_days{ii,1}.*face_CC_NRM(:,4);
end
```
### Compute a Steady State velocity field
* Horizontal Velocity
```
VX_face_av = zeros(size(VX_face{1,1},1),length(VX_face));
VY_face_av = zeros(size(VX_face{1,1},1),length(VX_face));
for ii = 1:length(VX_face)
    VX_face_av(:,ii) = mean(VX_face{ii,1}(:,385:504),2);
    VY_face_av(:,ii) = mean(VY_face{ii,1}(:,385:504),2);
end
```
* Vertical Velocity
```
VZ_node_av = zeros(size(ND,1),length(VertFlowsFinal));
for ii = 1:length(VertFlowsFinal)
    VZ_node_av(:,ii) = mean(VertFlowsFinal{ii,1}(:,385:504),2);
end
```
For the horizontal velocities we have to interpolate them to the element nodes
Once they are assigned to nodes we can divide with the `Sy`
```
VX_node_av = zeros(size(ND,1), size(VX_face_av,2));
VY_node_av = zeros(size(ND,1), size(VY_face_av,2));
for ii = 1:size(VX_face_av,2)
    F = scatteredInterpolant(face_CC_NRM(:,1),face_CC_NRM(:,2), VX_face_av(:,ii),'linear','nearest');
    VX_node_av(:,ii) = F(ND_3310(:,1), ND_3310(:,2))./GW_param.PN(:,ii);
    F = scatteredInterpolant(face_CC_NRM(:,1),face_CC_NRM(:,2), VY_face_av(:,ii),'linear','nearest');
    VY_node_av(:,ii) = F(ND_3310(:,1), ND_3310(:,2))./GW_param.PN(:,ii);
end
```
Almost there but not quite there yet.

For the first and last layer of nodes use the first and last horizontal velocity

For the remaining layers use the average. This also assigns 0 vertical velocity to the last layer of nodes
```
VX_nodeFinal = zeros(size(ND_3310,1), size(Lay,2));
VY_nodeFinal = zeros(size(ND_3310,1), size(Lay,2));
VZ_nodeFinal = zeros(size(ND_3310,1), size(Lay,2));
VX_nodeFinal(:,1) = VX_node_av(:,1);
VY_nodeFinal(:,1) = VY_node_av(:,1);
VZ_nodeFinal(:,1) = VZ_node_av(:,1);
for ii = 2:size(Lay,2)-1
    VX_nodeFinal(:,ii) = (VX_node_av(:,ii-1) + VX_node_av(:,ii))/2;
    VY_nodeFinal(:,ii) = (VY_node_av(:,ii-1) + VY_node_av(:,ii))/2;
    VZ_nodeFinal(:,ii) = VZ_node_av(:,ii);
end
VX_nodeFinal(:,5) = VX_node_av(:,4);
VY_nodeFinal(:,5) = VY_node_av(:,4);
```
Reshape the velocity data and write them to files
```
VXYZ = [reshape(VX_nodeFinal, size(VX_nodeFinal,1)*size(VX_nodeFinal,2),1)...
    reshape(VY_nodeFinal, size(VY_nodeFinal,1)*size(VY_nodeFinal,2),1)...
    reshape(VZ_nodeFinal, size(VZ_nodeFinal,1)*size(VZ_nodeFinal,2),1)
    ];
mult = 0.000001;
fid = fopen(fullfile(input_files_path,'c2vsim_VelNODE_SS_000.ich'),'w');
fprintf(fid,'%.5f %.5f %.5f\n', [VXYZ/mult]');
fclose(fid);
```


