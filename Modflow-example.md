# Hypothetical Modflow example
The hypothetical example is described in great detail in the [paper]()

## Domain
### Outline
The domain in this example is a rectangular box with dimensions 12 x 6 km.
<img src="img/ModflowDomain.png" alt="Hypothetical Modflow domain" width="400"/>
```
domain_poly = [0 0;12000 0;12000 6000; 0 6000];
fid = fopen('mp_test_outline.ich', 'w');
fprintf(fid, '%d %d\n', [size(domain_poly,1) 1]);
fprintf(fid, '%.1f %.1f\n', domain_poly');
fclose(fid);
```
### Top
The top varies linearly from 6 m at `x = 0` to 10 m at `x = 12 km`. To define the top we will use the [MESH2D](https://github.com/giorgk/ichnos/wiki/File-formats#top-and-bottom) option where we set the elevation at the mesh nodes and provide information on the mesh connectivity. Here we will use a mesh with 1 element. We will offset the nodes by 1 m to avoid situations where an interpolated point lies on the edge but due to numerical imprecision is found outside.
```
a = (10-6)/12000; % slope
b = 6; % intercept
ftop = @(x) a.*x+b;
d = [-1 -1;12001 -1;12001 6001; -1 6001];
fid = fopen('mp_test_top.ich', 'w');
fprintf(fid, 'MESH2D\n');
fprintf(fid, '%d %d %.2f\n', [4 1 12000]);
fprintf(fid, '%.1f %.1f %.7f\n', [d ftop(d(:,1))]');
fprintf(fid, '%d %d %d %d\n', [1 2 3 4]);
fclose(fid);
```
### Bottom elevation
The bottom elevation is constant therefore we can simply pass the numeric value instead of a file
```
BottomFile = -300
```
## Velocity field
In this example we will use the `FACE` interpolation option of Ichnos which requires to define a 2D mesh.

### Mesh2D development
In real application the mesh maybe provided as shapefile as in [CVHM2](https://github.com/giorgk/ichnos/wiki/CVHM2-element-single-proc) application. Here because the mesh is very simple we will create it via code.</br>
The mesh requires three files: i) [node file](https://github.com/giorgk/ichnos/wiki/File-formats#node-file), ii) [mesh file](https://github.com/giorgk/ichnos/wiki/File-formats#mesh-file) and iii) [elevation file](https://github.com/giorgk/ichnos/wiki/File-formats#elevation-file). 
#### Node file

```
[NDX, NDY] = meshgrid(0:100:12000,0:100:6000);
NDY = flipud(NDY);
[IX, IY] = meshgrid(1:121,1:61);
linind = sub2ind(size(IX),IY,IX);
idx = reshape(linind,121*61,1);
ND = [NDX(idx) NDY(idx)];
```

Print the file

```
fid = fopen('mp_test_Node.ich','w');
fprintf(fid,'%.2f %.2f\n', ND');
fclose(fid);
```
#### Mesh file

```
msh = nan(7200,4);
cnt = 1;
for ii = 1:size(linind,1)-1
    for jj = 1:size(linind,2)-1
        msh(cnt,:) = [linind(ii,jj) linind(ii+1,jj) linind(ii+1,jj+1) linind(ii,jj+1)];
        cnt = cnt + 1;
    end
end
```
Print the mesh file. Note that the mesh file expects the indices to start at 1 not 0. The fifth column is the processor id. The mesh indices must be in counter clockwise order. The above loop the elements are prepared so that they are all counter clockwise.

```
fid = fopen('mp_test_Mesh.ich','w');
fprintf(fid,'%d %d %d %d %d\n', [msh zeros(size(msh,1),1)]');
fclose(fid);
```
<img src="img/HypotheticalModflowMesh.png" alt="Hypothetical Modflow Mesh" width="500"/>

#### Elevation file
Assign elevation to the nodes
```
top_elev = ftop(ND(:,1));
bot_elev = -300*ones(size(ND,1),1);
Elev = nan(size(ND,1), 21);
t = linspace(0,1,21);
for ii = 1:length(t)
    Elev(:,ii) = top_elev.*(1-t(ii)) + bot_elev.*t(ii);
end
```
Print the elevation file
```
fid = fopen(fullfile(input_dir,'mp_test_Elev.ich'),'w');
fprintf(fid,['%.2f' repmat(' %.2f',1,size(Elev,2) - 1) '\n'], Elev');
fclose(fid);
```

### Velocity

The Modflow simulation generated a cell by cell file which contains the flow information that we will use it to derive the groundwater velocity. The *.cbc file can be downloaded from [this link](https://raw.githubusercontent.com/wiki/giorgk/ichnos/Mwrkspc/mp_test02/mp_test02.cbc). To read it within matlab we use the [readCVHMcbc.m](https://gist.github.com/giorgk/4e847248948b82687d280aba05288080) which is provided as gist.

To read the cell by cell file
```
cbc = readCVHMcbc('mp_test02.cbc');
```
The output of this file at the time of writing is the following. Despite the warning the script has read correctly the flow information
```
Reading CONSTANT HEAD for Period 1
Reading FLOW RIGHT FACE for Period 1
Reading FLOW FRONT FACE for Period 1
Reading FLOW LOWER FACE for Period 1
Reading WELLS for Period 1
Warning: ITYPE == 5 and NVAL > 1 not implemented yet 
> In readCVHMcbc (line 43) 
Reading RECHARGE for Period 1
Reading  for Period 
```

According to Modflow Flow definition :
- *FLOW RIGHT FACE*: flow between the cells [J, I, K] and [J+1, I, K]
- *FLOW FRONT FACE*: flow between the cells [J, I, K] and [J, I+1, K]
- *FLOW LOWER FACE*: flow between the cells [J, I, K] and [J, I, K+1]

To assign the horizontal face velocities we will use the following guide

<img src="img/ModflowFaceExplanation.png" alt="Export Menu" width="400"/>
The CONSTANT HEAD flow contains the flow from the left and right boundary conditions, the FLOW FACES the flow between the cells and the top and bottom are all zero flow.



Then we can import the data in Matlab as a table and calculate the height e.g. Dz of the cells
```
CBC = readtable(fullfile('path','to',"FlowData.csv"));

CBC.Height = zeros(size(CBC,1),1);
for ii = 1:60
    for jj = 1:120
        id = find(CBC.Row == ii & CBC.Column == jj);
        zz = CBC.Z(id);
        z = (zz(1:19) + zz(2:20))/2;
        z = [(zz(1) - z(1)) + zz(1); z];
        z = [z;zz(end) - (z(end) - zz(end))];
        H = diff(z);
        CBC.Height(id) = abs(H);
    end
end
```
Modflow Flow definition :
- *FLOW RIGHT FACE*: flow between the cells [J, I, K] and [J+1, I, K]
- *FLOW FRONT FACE*: flow between the cells [J, I, K] and [J, I+1, K]
- *FLOW LOWER FACE*: flow between the cells [J, I, K] and [J, I, K+1]


There are several options to process and prepare the Modflow field for Ichnos. In the following we will consider the following options:
- Assign a velocity at the center of each cell and interpolate it as 
    - CLOUD
    - CLOUD with graph
    - MESH2D with Element interpolation
- Assign velocities at the cell faces and use MESH2D with Face interpolation

## CLOUD
Based on the Modflow definition for the output budgets the `x, y, z` components of the groundwater velocity are 
- vx = FLOW RIGHT FACE / Dy*Dz
- vy = - FLOW FRONT FACE / Dx*Dz
- vz = - FLOW LOWER FACE / Dx*Dy

```
vx = CBC.Flow_Right_Face_P1_S1./(100.*CBC.Height);
vy = -CBC.Flow_Front_Face_P1_S1./(100.*CBC.Height);
vz = -CBC.Flow_Lower_Face_P1_S1./(100*100);
```
For the CLOUD type we need to calculate the element diameter which is constant in this example  and the anisotropy ratio
```
DIAM = sqrt(100^2+100^2)*ones(size(CBC,1),1);
RATIO = DIAM./CBC.Height;
```
Print the velocity into a file
```
mult = 100000;
fid = fopen(fullfile(input_dir, 'mp_test_CLOUD_0000.vel'),'w');
fprintf(fid, '%.2f %.2f %.2f %d %.2f %.2f %.4f %.4f %.4f\n', ...
    [CBC.X CBC.Y CBC.Z zeros(size(CBC,1),1) DIAM RATIO [vx vy vz].*mult]');
fid = fclose(fid);
```

## CLOUD with GRAPH
The graph file prints the connectivity between the elements. We will assume that each element is connected to all neighbors. For a non boundary cell the number of neighbors is 26. The following loop identifies the neighbor ids for each cell
```
Elid = nan(size(CBC,1),26);
cnt = 1;
for kdx = off
    lay = CBC.Layer + kdx;
    for idx = off
        row = CBC.Row  + idx;
        for jdx = off
            if kdx == 0 && idx == 0 && jdx == 0
                continue
            end
            col = CBC.Column + jdx;
            id = find(lay >= 1 & lay <= 20 & row >= 1 & row <= 60 & col >=1 & col <=120);
            [Lia, Locb] = ismember([lay(id) row(id) col(id)], [CBC.Layer CBC.Row CBC.Column], 'rows'); 
            Elid(id,cnt) = Locb;
            cnt = cnt + 1;
        end
    end
end
```
In this example each cell contains only one velocity and the velocity ids coincide with the cell ids
```
fid = fopen(fullfile(input_dir, 'mp_test_CLOUD_0000.grph'),'w');
for ii = 1:size(Elid,1)
    idx = find(~isnan(Elid(ii,:)));
    fprintf(fid, '%.2f %.2f %.2f %d %d', [CBC.X(ii) CBC.Y(ii) CBC.Z(ii) length(idx) 1]);
    fprintf(fid, ' %d', [Elid(ii,idx)-1]);
    fprintf(fid, ' %d\n', ii-1);
end
fclose(fid);
```
## MESH2D with Element Interpolation
### Node file
Create the nodes of the mesh
```
[NDX, NDY] = meshgrid(0:100:12000,0:100:6000);
NDY = flipud(NDY);
[IX, IY] = meshgrid(1:121,1:61);
linind = sub2ind(size(IX),IY,IX);
idx = reshape(linind,121*61,1);
ND = [NDX(idx) NDY(idx)];
```
Print the node file
```
fid = fopen(fullfile(input_dir,'mp_test_Node.ich'),'w');
fprintf(fid,'%.2f %.2f\n', ND');
fclose(fid);
```
### Mesh file
Create the mesh element indices
```
msh = nan(7200,4);
cnt = 1;
for ii = 1:size(linind,1)-1
    for jj = 1:size(linind,2)-1
        msh(cnt,:) = [linind(ii,jj) linind(ii,jj+1) linind(ii+1,jj+1) linind(ii+1,jj)];
        cnt = cnt + 1;
    end
end
```
Print the mesh file. Note that the mesh file expects the indices to start at 1 not 0. The fifth column is the processor id.
```
fid = fopen(fullfile(input_dir,'mp_test_Mesh.ich'),'w');
fprintf(fid,'%d %d %d %d %d\n', [msh zeros(size(msh,1),1)]');
fclose(fid);
```
We can plot the mesh to verify that everything works as expected
```
figure()
clf
hold on
for ii = 1:100
    plot(ND(msh(ii,:),1), ND(msh(ii,:),2),'b')
end
```

### Elevation file
Assign elevation to the nodes
```
top_elev = ftop(ND(:,1));
bot_elev = -300*ones(size(ND,1),1);
Elev = nan(size(ND,1), 21);
t = linspace(0,1,21);
for ii = 1:length(t)
    Elev(:,ii) = top_elev.*(1-t(ii)) + bot_elev.*t(ii);
end
```
Print the elevation file
```
fid = fopen(fullfile(input_dir,'mp_test_Elev.ich'),'w');
fprintf(fid,['%.2f' repmat(' %.2f',1,size(Elev,2) - 1) '\n'], Elev');
fclose(fid);
```
### Velocity file
The velocity file is the same as in the `CLOUD` type because the mesh elements are numbered in the same order as in the `CBC` table.

## MESH2D with Face Interpolation
The Face interpolation requires all the files that describe the mesh plus the face id file which indicates the flow between the elements.

The code that identifies the face ids and the velocities is quite lengthy and is given in this [modflow example gist](https://gist.github.com/giorgk/b418068488b537f2218ce26db5fcda5e).

The output of the snippet are the variables `faceVel` which contains the node ids of the face and the flows for all 20 layers and `msh_face_ids` which contain the `faceVel` row that corresponds to each element face. The element faces are defined by `msh` variable that was generated previously. It should be noted that the code is valid only for the particular Modflow example with the specific boundary conditions and cannot be used to other Modlfow models.

The `msh_face_ids` contains positive and negative values. Negative index means that the flow direction is toward the element. [see for more detailed explanation](https://github.com/giorgk/ichnos/wiki/File-formats#face-id-file).

Print the face id file
```
fid = fopen(fullfile(input_dir,'mp_test_FaceID.ich'),'w');
fprintf(fid,'%d %d %d %d\n', msh_face_ids');
fclose(fid);
```
Print the velocity file

The face velocities should be printed in the following order:</br>
Face velocities from layer 1 to n followed by the vertical velocities from layers 1 to (n+1)
```
faceVelonly = faceVel(:,3:end);
VDATA = [reshape(faceVelonly,size(faceVelonly,1)*size(faceVelonly,2),1); ...
    reshape(faceVelVert,size(faceVelVert,1)*size(faceVelVert,2),1)];

mult = 100000;
fid = fopen(fullfile(input_dir,'mp_test_VelFACE_0000.ich'),'w');
fprintf(fid,'%.5f\n', VDATA.*mult);
fclose(fid);
```






