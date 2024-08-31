# Simple Example
In this example we will demonstrate how to prepare the input files for the various interpolation options that are currently available.

This example is totally fictional and the velocity data are read from a [file](https://github.com/giorgk/ichnos/blob/master/ichnos_hou/ichnos/test_cloudall_0.dat) that we have prepare and contain some sort of random data based on a simple perlin noise generator. Don't worry if that last part it is not clear. 

# Domain
The domain is a rectanglar with dimensions `300 x 300 x 10 m`. 
## Outline
First we need to define the domain outline in the 2D coordinate space.
```
domain_poly = [0 0;300 0;300 300; 0 300];
```
Print the Ichnos input file
```
fid = fopen('simple_outline.ich', 'w');
fprintf(fid, '%d %d\n', [size(domain_poly,1) 1]);
fprintf(fid, '%.1f %.1f\n', domain_poly');
fclose(fid);
```

## Top and Bottom
For simplisity we will keep the top and bottom elevations constant. Therefore we can define under the Domain section the following options:
```
TopFile = 10
BottomFile = 0
```

# Prepare MESH2D files
For `CLOUD` based interpolation the Following Mesh files are not needed.

The `MESH2D` requires the preparation of 3 files: 
i) [Node file](https://github.com/giorgk/ichnos/wiki/File-formats#node-file), 
ii) [Mesh file](https://github.com/giorgk/ichnos/wiki/File-formats#mesh-file), 
iii) [Elevation file](https://github.com/giorgk/ichnos/wiki/File-formats#elevation-file).

First we are going to define the discretization options or density of mesh points/elements
```
nNodesX = 6;
nNodesY = 5;
nNodesZ = 3;
```

## Node file
```
Nodes
[NDX, NDY] = meshgrid(linspace(0,300,nNodesX),linspace(0,300,nNodesY));
NDY = flipud(NDY);
[IX, IY] = meshgrid(1:nNodesX,1:nNodesY);
linind = sub2ind(size(IX),IY,IX);
idx = reshape(linind,nNodesX*nNodesY,1);
ND = [NDX(idx) NDY(idx)];
```
Print node file
```
fid = fopen('Simple_Node.ich','w');
fprintf(fid,'%.2f %.2f\n', ND');
fclose(fid);
```

## Mesh file
```
msh = nan((nNodesX-1)*(nNodesY-1),4);
cnt = 1;
for ii = 1:size(linind,1)-1
    for jj = 1:size(linind,2)-1
        msh(cnt,:) = [linind(ii,jj) linind(ii+1,jj) linind(ii+1,jj+1) linind(ii,jj+1)];
        cnt = cnt + 1;
    end
end
```
The elements must be oriented in counter clockwise direction. To check this we do the following which should result all zeros
```
for ii = 1:9
    c(ii,1) = ispolycw(ND(msh(ii,:),1), ND(msh(ii,:),2));
end
```
Print the mesh file
```
fid = fopen('Simple_Mesh.ich','w');
fprintf(fid,'%d %d %d %d %d\n', [msh zeros(size(msh,1),1)]');
fclose(fid);
```

Let's visualize the mesh
```
figure()
clf
plot(domain_poly([1:4 1],1), domain_poly([1:4 1],2))
hold on
for ii = 1:size(msh)
    plot(ND(msh(ii,[1:4 1]),1),ND(msh(ii,[1:4 1]),2),'b')
end
plot(ND(:,1), ND(:,2),'.r','MarkerSize',20)
```

<img src="img/SimpleExampleMesh.png" alt="Simple example mesh" width="400"/>

### Elevation file
```
Elev = repmat(linspace(300,0,nNodesZ),size(ND,1),1);
```
Print the file
```
fid = fopen('Simple_Elev.ich','w');
fprintf(fid,['%.2f' repmat(' %.2f',1,size(Elev,2) - 1) '\n'], Elev');
fclose(fid);
```

# Velocity
The velocity is based on a random perlin noise. The velocity data can be read from the file [test_cloudall_0.dat](https://github.com/giorgk/ichnos/blob/master/ichnos_hou/ichnos/test_cloudall_0.dat). In the following we read it as table, rename the columns and transform the coordinates appropriately.
```
v = readtable('G:\UCDAVIS\ichnos\ichnos_hou\ichnos\test_cloudall_0.dat');
v = renamevars(v,["Var1","Var2","Var3","Var4","Var5","Var6","Var7"], ...
                 ["dummy","X","Y","Z", "VX","VY","VZ"]);

v.X = v.X/1.5 + 150;
v.Y = v.Y/1.5 + 150;
v.Z = v.Z + 5;
```
This data will be the base for the velocity data. First we will create an interpolant and then interpolate the data to the cloud points, mesh nodes or mesh elements.
```
Fvel = scatteredInterpolant(v.X,v.Y,v.Z,[v.VX, v.VY, v.VZ],'linear','nearest');
```

## Velocity on Mesh NODES
```
MESH2D_NODE_VEL = [];
for ii = 1:nNodesZ
    MESH2D_NODE_VEL = [MESH2D_NODE_VEL; Fvel(ND(:,1),ND(:,2),Elev(:,ii))];
end
```

## Velocity on Mesh Elements
The velocity on a mesh with element interpolation is defined on the barycnters of the elements.
Therefore first we compute the barycenters of the elements and then we interpolate the velocity on those barycenters using the interpolant that we created previously
```
bcXYZ = [];
for ii = 1:(nNodesZ-1)
    for j = 1:size(msh,1)
        bcXYZ = [bcXYZ;mean([repmat(ND(msh(j,:),1),2,1) repmat(ND(msh(j,:),2),2,1) [Elev(msh(j,:),ii);Elev(msh(j,:),ii+1)]])];
    end
end
MESH2D_ELEM_VEL = Fvel(bcXYZ(:,1), bcXYZ(:,2), bcXYZ(:,3));
```
Print the mesh element velocity
```
fid = fopen('Simple_MESH2D_ELEM_Vel.ich','w');
fprintf(fid,'%.7e %.7e %.7e\n', MESH2D_ELEM_VEL');
fclose(fid);
```
## Velocity on mesh Faces
The velocity on mesh faces is the most complex case and we present a separate [Simple Face Example](https://github.com/giorgk/ichnos/wiki/Simple-Face-Example).

## Velocity on Cloud
For the velocity using cloud we do not need any mesh. We simply provide the coordinates of the velocity points along with the velocity values. However because Ichnos uses adaptive and anisotropic IDW interpolation for each point we need to define two additional parameters: i) The diameter and ii) the ratio. The diameter is related horizontal extent of the influence of each point, which depends on the mesh density and can be approximated by the maximum diagonal of the elements if the velocity is the result of a finite element/difference numerical simulation. The ratio is related to the influence of each point in the vertical direction and shoulf be equal to the diameter over the largest height of the element. In this simple example where the elements have identical dimensions the diameter and ration can be approximated as follows:
```
diagXY = sqrt((300/(nNodesX-1))^2 + (300/(nNodesY-1))^2);
diagXYZ = sqrt(diagXY^2 + (10/(nNodesZ-1))^2);
ratio = diagXYZ/(10/(nNodesZ-1));
```
Prepare the velocity data on a Cloud. THe format of the file is explained [here](https://github.com/giorgk/ichnos/wiki/File-formats#cloud)
```
Simple_CLOUD_VEL = [];
for ii = 1:nNodesZ
    Simple_CLOUD_VEL = [Simple_CLOUD_VEL; ...
        ND(:,1), ND(:,2), Elev(:,ii) zeros(size(ND,1),1) diagXYZ*ones(size(ND,1),1) ...
        ratio*ones(size(ND,1),1) Fvel(ND(:,1),ND(:,2),Elev(:,ii))];
end
```
Print the file
```
fid = fopen('Simple_CLOUD_Vel.ich','w');
fprintf(fid,'%.2f %.2f %.2f %d %.2f %.2f %.7e %.7e %.7e\n', Simple_CLOUD_VEL');
fclose(fid);
```

# Configuration files

=== "C"

    code here

=== "C++"

    more code


