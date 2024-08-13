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


