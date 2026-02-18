# 🏬 Urban Parameters Installation
This tutorial is a simplified version of [this document](https://urbanclimate.tse.ens.titech.ac.jp/database/slucm_distributed_drags_manual.pdf) provided by Satoru and Prof. Alvin.

The data we'll be using is also from the same place

* First, navigate to `~/wps-geog` (or any `WPS_GEOG` directory that you set), and create a new directory called `slucm`
```
cd ~/wps-geog
mkdir slucm
```
* Get all the data from `https://urbanclimate.tse.ens.titech.ac.jp/database/slucm_distributed_drags_static_data/` (need to confirm the command)
```
wget -rnp https://urbanclimate.tse.ens.titech.ac.jp/database/slucm_distributed_drags_static_data/
```
* Move all the files to `slucm` and remove the "artifact"
```
mv ~/wps-geog/urbanclimate.tse.ens.titech.ac.jp/*.tar.gz ~/wps-geog/slucm/
rm -r urbanclimate.tse.ens.titech.ac.jp
```
* Untar every file in there
```
tar -xzvf AHE_2010s.tar.gz
tar -xzvf AHE_2050s.tar.gz
tar -xzvf greenfrac_fcover_cgls.tar.gz
tar -xzvf lai_cgls.tar.gz
tar -xzvf modis_landuse_20class_15s_2010s.tar.gz
tar -xzvf modis_landuse_20class_15s_2050s.tar.gz
tar -xzvf urban_params.tar.gz
```
* Be careful about these two in particular, the directory structure is not the same as the others, so you have to manually make a directory for it.
```
mkdir modis_landuse_20class_15s_2010s_with_lakes
mv modis_landuse_20class_15s_2010s_with_lakes.tar.gz modis_landuse_20class_15s_2010s_with_lakes
cd modis_landuse_20class_15s_2010s_with_lakes
tar -xzvf modis_landuse_20class_15s_2010s_with_lakes.tar.gz
rm *.tar.gz
cd ..
```
```
mkdir modis_landuse_20class_15s_2050s_with_lakes
mv modis_landuse_20class_15s_2050s_with_lakes.tar.gz modis_landuse_20class_15s_2010s_with_lakes
cd modis_landuse_20class_15s_2050s_with_lakes
tar -xzvf modis_landuse_20class_15s_2050s_with_lakes.tar.gz
rm *.tar.gz
cd ..
```
* Clean up all the tar files
```
rm *.tar.gz
```
* Set `geog_data_res` field of `~/wps/namelist.wps` to include these parameters. This example is for one domain
```
&geogrid
geog_data_res = '30s+modis_2010+y2010_urb+cgls_veg+y2010_ahe'
```

### Common Bugs
> Optional fields not processed by geogrid.

This happened to me with urban parameters. Check your syntax on `geog_data_res` that you didn't typed `+` as '_'

