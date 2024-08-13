# CVHM2
## Model description
The [Central Valley Hydrologic Model 2 (CVHM2)](https://www.sciencebase.gov/catalog/item/62bf279cd34e82c548ced8d7) is an update to CVHM which is a modflow based integrated surface - groundwater model that simulates groundwater flow, conjuctive uses etc.

Here we use the flow output information to built a particle tracking simulation using Ichnos.

## Domain outline
For the domain outline we read the discretization shapefile which can be downloaded from the [CVHM2 repository](https://www.sciencebase.gov/catalog/item/62bf279cd34e82c548ced8d7). In a GIS software we keep only the active cells and join them to form an outline which un matlab we can read it as follows:
```
cvhm_outline = shaperead('path/to/cvhm_outline.shp');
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
## Top and Bottom
The top and bottom elevation of CVHM2 is defined into two raster files. These two files can be read as matrices in matlab
```
top_elev = readmatrix('path/to/model_arrays/lay1t_m.txt');
bot_elev = readmatrix('path/to/model_arrays/lay13b_m.txt');
```
For the top and bottom elevation we will use the `GRID` option. Since we are using the EPSG:3310 as our coordinate system for all the spatial data we have to enable a pre-transformation under the [gridInterp](https://github.com/giorgk/gridInterp) framework that Ichnos is using for gridded interpolations.

In the next lines we read the discretization shapefile and identify the left lower grid cell which is the one with row = 441 and column = 1.
From this element we identify the left lower corner by ploting the ids of the nodes. We see that the 2nd node of the cell is the left lower poitn of the grid
```
dis_shp = shaperead('G:/Box/CVHMII/gis_data/CVHM2_DIS_3310.shp');
id = find([dis_shp.ROW]' == 441 & [dis_shp.COLUMN_]' == 1);

plot(dis_shp(id,1).X,dis_shp(id,1).Y,'.-')
hold on
for ii = 1:4
    text(dis_shp(id,1).X(ii),dis_shp(id,1).Y(ii),num2str(ii),'FontSize',14)
end
axis equal
```
<img src="img/LeftLowerCell.png" alt="Streamlines around well" width="300"/>

Therefore the translation coordinates are
```
DX = -dis_shp(id,1).X(2);
DY = -dis_shp(id,1).Y(2);
```
For the rotation we will calculate the angle between the 2-1 segment and the x axis
```
v1 = [dis_shp(id,1).X(1) - dis_shp(id,1).X(2) dis_shp(id,1).Y(1) - dis_shp(id,1).Y(2)];
v2 = [1000 0];
rot = acosd(sum(v1.*v2)/(sqrt(sum(v1.^2))*sqrt(sum(v2.^2))));
```
Let's test the transformation before write it to a file
```
id = find([dis_shp.ROW]' == 440 & [dis_shp.COLUMN_]' == 2);
```


