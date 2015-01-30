![Salinity plot using original ice model nc output drawn by opengrads ](https://drive.google.com/open?id=0B8LGYOgB1mgFQWJRcWVKS0pzY0kyTGY3T0U2dHpmY3oxMElz&authuser=0)

[original ice model nc output drawn by opengrads](https://drive.google.com/open?id=0B8LGYOgB1mgFQWJRcWVKS0pzY0kyTGY3T0U2dHpmY3oxMElz&authuser=0)

![originan](https://drive.google.com/open?id=0B8LGYOgB1mgFQWJRcWVKS0pzY0kyTGY3T0U2dHpmY3oxMElz&authuser=0)


Q:

Enclosed is the model output from ice model. It can be seen that parts of Korean and Taiwan are in ocean grids.
Do you know why. I try several output routines from amip_ice and slab_ocean. The results are the same. Do you have any idea to solve it?

A:


The grid unmatched problem for ice model output can be solved by fregrid using the command as 

gaea7:/<5>c192_dpc_sit_m2_5d5d5d_v0.50_test/history/19800104 > fregrid --input_mosaic ../../work/INPUT/ocean_mosaic.nc --nlon 720 --nlat 360 --input_file 19800104.ice_daily.nc --output_file 19800104.ice_daily.ll.nc --scalar_field wt,ws

which regrid data to regular lat and lon 

