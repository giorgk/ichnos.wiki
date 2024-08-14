# CVHM2
## Model description
The [Central Valley Hydrologic Model 2 (CVHM2)](https://www.sciencebase.gov/catalog/item/65bd367fd34e18c6baf32758) is an update to CVHM which is a modflow based integrated surface - groundwater model that simulates groundwater flow, conjuctive uses etc.

Here we use the flow output information to built a particle tracking simulation using Ichnos.

## Domain outline
For the domain outline we read the discretization shapefile (CVHM2_DIS.shp) which can be downloaded from the [CVHM2 repository](https://www.sciencebase.gov/catalog/item/61fc8531d34e622189cc07f0). In a GIS software we convert the projection system to EPSG:3310, keep only the active cells and join them to form an outline which we can read it as follows:
```
cvhm_outline = shaperead('path/to/cvhm_outline_3310.shp');
```
We split the shapefile into polygons and print them to a file
```
[Xs, Ys] = polysplit(cvhm_outline.X, cvhm_outline.Y);
fid = fopen('cvhm2_domain.ich','w');
for ii = 1:length(Xs)
    fprintf(fid, '%d %d\n',[length(Xs{ii,1}) ispolycw(Xs{ii,1},Ys{ii,1})]);
    fprintf(fid, '%.3f %.3f\n', [Xs{ii,1};Ys{ii,1}]'); 
end
fclose(fid);
```
## Convert Grid to Mesh
The CVHM2 is defined on a grid that is rotated about 30 degrees. Therefore we have to convert the grid into a mesh equivalent. The DIS modflow file does not containt projection system so we downloaded the [DIS shapefile](https://www.sciencebase.gov/catalog/item/61fc8531d34e622189cc07f0) which we converted into the EPSG:3310. The following code reads the converted shapefile and keeps only the active cells
```
dis_shp = shaperead('D:/BoxFolder/Box/CVHMII/gis_data/CVHM2_DIS_3310.shp');
idx = find([dis_shp.active]' == 1);
dis_shp_act = dis_shp(idx,:);
```
To convert the grid into a mesh we need to identify the unique locations of the nodes of the grid assign ids and use those ids to form the elements. 
The following lengthy snippet does that and creates 2 variables the mesh nodes `msh_nd` and mesh elements `msh_el`
```
msh_nd = [];
msh_el = [];
for ii = 1:length(dis_shp_act)
    % Here we know that the elements are all quadrilateral so we will loop
    % from 1 to 4
    el = []; % This will hold the element ids if the ii element
    for j = 1:4
        nd = [dis_shp_act(ii,1).X(j) dis_shp_act(ii,1).Y(j)];
        if isempty(msh_nd)
            msh_nd = [msh_nd;nd];
            el = [el 1];
        else
            % calculate the distance with the nodes already in the list
            dst = sqrt(sum((nd - msh_nd).^2, 2));
            idx = find(dst < 1);
            if isempty(idx)
                % This is a new node and we append it in the list
                msh_nd = [msh_nd;nd];
                el = [el size(msh_nd,1)];
            else
                el = [el idx];
            end
        end
    end
    % last we append the indices of this element
    msh_el = [msh_el;el];
end
```
In Matlab its not easy to plot a quadrilateral mesh but we can plot the nodes only.
```
plot(msh_nd(:,1),msh_nd(:,2),'.')
```
<img src="img/CVHM2_msh_nd.png" alt="Streamlines around well" width="200"/>

## Top and Bottom
The elevation data in CVHM2 are defined in the DIS file. The DIS file does not contain projection information therefore we will use the provided DIS shapefile which also contain the elevation information as well as the top and bottom active layer in each cell. The following snippet extracts cell centroids the elevations and the active layer flag
```
top_lay_act = [dis_shp.up_act]';
bot_lay_act = [dis_shp.low_act]';
Lay_XY = zeros(length(dis_shp),2);
for ii = 1:length(dis_shp)
    Lay_XY(ii,1) = mean(dis_shp(ii).X(1:4));
    Lay_XY(ii,2) = mean(dis_shp(ii).Y(1:4));
end
Lay_elev = zeros(length(dis_shp),14);
for ii = 1:13
    Lay_elev(:,ii) = [dis_shp.(['lay' num2str(ii) 't_m'])]';
end
Lay_elev(:,14) = [dis_shp.lay13b_m]';
```
Next we will gather the top and bottom elevation into a separate matrix from the appropriate layer. The first line identifies the cells that have valid layer information, which are all the active layers, and the next two lines extract the top abd bottom layer values.
```
id_lay = find(top_lay_act ~=0 & bot_lay_act ~= 0);
top_lay_elev = Lay_elev(sub2ind(size(Lay_elev), id_lay, top_lay_act(id_lay)));
bot_lay_elev = Lay_elev(sub2ind(size(Lay_elev), id_lay, bot_lay_act(id_lay)));
```
Then we can create interpolants and interpolate the cell center elevations to the mesh nodes.
```
Ftop = scatteredInterpolant(Lay_XY(id_lay,1),Lay_XY(id_lay,2),top_lay_elev,'linear','nearest');
Fbot = scatteredInterpolant(Lay_XY(id_lay,1),Lay_XY(id_lay,2),bot_lay_elev,'linear','nearest');
msh_top = Ftop(msh_nd(:,1),msh_nd(:,2));
msh_bot = Fbot(msh_nd(:,1),msh_nd(:,2));
```
For the top and bottom elevation we will use the `MESH2D` option. We generated previously the mesh nodes and mesh elements. Here we append the top and bottom elevation and print into one file as the top and bottom are sharing the same nodes.
```
fid = fopen('cvhm2_top_bot.ich','w');
fprintf(fid,'MESH2D\n');
fprintf(fid, '%d %d %.2f\n',[size(msh_nd,1) size(msh_el,1) 2500]);
fprintf(fid, '%.3f %.3f %.3f %.3f\n', [msh_nd msh_top msh_bot]');
fprintf(fid, '%d %d %d %d\n',msh_el');
fclose(fid);
```
The radius parameter was set 2500 because we know that all elements are rectangles with 1 mile side. Therefore within a 2.5km radius from any point within the domain there will always be at least one element within the search distance. 

## Velocity
In this example will use the MESH2D support structure with ELEMENT interpolation. To this end we need to prepare three files that define the mesh.
### Node file
We will use the same mesh as in the top and bottom elevations
```
fid = fopen("cvhm2_nodes.ich",'w');
fprintf(fid, '%.3f %.3f\n', msh_nd');
fclose(fid);
```

### Mesh file
Similarly we already have the mesh data available from previous snippets
```
fid = fopen("cvhm2_elements.ich",'w');
fprintf(fid, '%d %d %d %d 0\n', msh_el');
fclose(fid);
```

### Elevation file
While in modflow files the elevation is defined in the DIS file, the discretization shapefile that we have used previously already contains the layer elevation at the cell centers. In a similar way we can interpolate to the mesh nodes

```
msh_elev = zeros(size(msh_nd,1),14);
for ii = 1:size(Lay_elev,2)
    Felev = scatteredInterpolant(Lay_XY(:,1),Lay_XY(:,2), Lay_elev(:,ii),'linear','nearest');
    msh_elev(:,ii) = Felev(msh_nd(:,1),msh_nd(:,2));
end
```
It's always a good idea to check if there is any layer crossing. This can happend during interpolation when the layers are very thin. A quick way to check for errors is the following
```
any(diff(msh_elev,1,2)>0)
```
This should be all false.

Now we can print the mesh elevation file
```
fid = fopen("cvhm2_elevations.ich",'w');
fprintf(fid, [repmat('%.3f ',1,13) '%.3f\n'], msh_elev');
fclose(fid);
```

### Velocity
Next we will print the velocity. In Modflow the velocity is printed as the volumetric flow that cross the grid cells. However to keep this document short we will convert the volumetric flows to velocity by dividing with the cross area and assign the velocity to the center of the cell grid so that we can use the ELEMENT interpolation.

The Modflow velocity is printed into the binary Cell by Cell output file. For CVHM2 the *.cbc is about 10 GB and can be generated after the model is run or it can be downloaded from the [CVHM repository](https://www.sciencebase.gov/catalog/item/65bd367fd34e18c6baf32758) (**Output.zip**). To bring the cbc data into Matlab we have prepared a script that reads the entire CBC and then we saved each component of the CBC flow into a separate *.mat file so that we can easily bring the data into matlab. </br> The following code reads the entire cbc and saves the FLOW velocity terms (**Note that the first line is going to take a few hours**)
```
CBC = readCVHMcbc('path\to\cbcf.out');
% Save each flow term
for ii = 1:length(CBC)
    FLOWRIGHTFACE{ii,1} = CBC{ii,1}{3,2};
end
save('path\to\FLOWRIGHTFACE.mat','FLOWRIGHTFACE','-v7.3')

for ii = 1:length(CBC)
    FLOWFRONTFACE{ii,1} = CBC{ii,1}{4,2};
end
save('path\to\FLOWFRONTFACE.mat','FLOWFRONTFACE','-v7.3')

for ii = 1:length(CBC)
    FLOWLOWERFACE{ii,1} = CBC{ii,1}{5,2};
end
save('path\to\FLOWLOWERFACE.mat','FLOWLOWERFACE','-v7.3')
```
Once we have those mat files we can retrieve the velocity information very quickly as:
```
load('path\to\FLOWFRONTFACE.mat')
load('path\to\FLOWRIGHTFACE.mat')
load('path\to\FLOWLOWERFACE.mat')
```
First let's reshape the velocity data so that the rows correspond to grid cells and the columns to time steps
```
for j = 1:13
    QX{j,1} = zeros(size(RC_act,1),length(FLOWRIGHTFACE));
    QY{j,1} = zeros(size(RC_act,1),length(FLOWRIGHTFACE));
    QZ{j,1} = zeros(size(RC_act,1),length(FLOWRIGHTFACE));
end

for ii = 1:length(FLOWRIGHTFACE)
    for j = 1:13
        tmpx = FLOWRIGHTFACE{ii,1}(:,:,j);
        QX{j,1}(:,ii) = tmpx(RC_ind);
        tmpy = FLOWFRONTFACE{ii,1}(:,:,j);
        QY{j,1}(:,ii) = tmpy(RC_ind);
        tmpz = FLOWFRONTFACE{ii,1}(:,:,j);
        QZ{j,1}(:,ii) = tmpz(RC_ind);
    end
end
```
For each layer we have to calculate the thickness
```
layThick = zeros(length(RC_ind),13);
for ii = 1:13
    if ii == 13
        layThick(:,ii) = [dis_shp_act.lay13t_m]' - [dis_shp_act.lay13b_m]';
    else
        layThick(:,ii) = [dis_shp_act.(['lay' num2str(ii) 't_m'])]' - [dis_shp_act.(['lay' num2str(ii+1) 't_m'])]';
    end
end
```

Now we can calculate the velocity
```
for ii = 1:13
    VX{ii,1} = QX{ii,1}./(layThick(:,ii)*1609.34);
    VY{ii,1} = QY{ii,1}./(layThick(:,ii)*1609.34);
    VZ{ii,1} = QZ{ii,1}./(1609.34*1609.34);
end

```
Before we print the velocity into a file we have to rotate the horizontal component of velocity





