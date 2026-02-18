# ☁️ Running WPS and WRF
## Running WPS
* Navigate to WPS directory
```
cd ~/wps
```
* Make sure you have set `geog_data_path` in `namelist.wps`, then run
```
./geogrid.exe
```
* At this point you'll have `geo_em.d0*.nc`. Link the data files
```
./link_grib.csh ~/Build_WRF/DATA/
```
* Link to the correct Vtable
```
ln -sf ungrib/Variable_Tables/Vtable.GFS Vtable
```
* Run ungrib exe (You should now have files with the prefix "FILE")
```
./ungrib.exe
```
* Run metgrid (You should now have files with the prefix `met_em*` after the command)
```
./metgrid.exe
```

## Running WRF
* In order to make the WRF simulations more organized you can create a new directory called `runs`
```
cd ~
mkdir runs
```
* Create a template for each run to make things easier later on. You can take the template from WRF itself
```
cp -r ~/models/real/run ~/runs/run-template
```
* Symbolic links should then be created for necessary binary files. This example is when you want to use a `real` model. For other models, you'll need to change the source of your symbolic links
```
cd ~/runs/run-template
ln -sf $HOME/models/real/main/wrf.exe wrf.exe
ln -sf $HOME/models/real/main/real.exe real.exe
ln -sf $HOME/models/real/main/tc.exe tc.exe
ln -sf $HOME/models/real/phys/noahmp/parameters/MPTABLE.TBL MPTABLE.TBL
```
* To create a simulation run, copy `run-template` and add it to `runs` directory, e.g.
```
cp -r ~/runs/run-template ~/runs/001-test-run
cd ~/001-test-run
```
* Generate necessary things from WPS (`geo_em` and `met_em` files)
* In that directory, make a symbolic link with the generated file from WPS
```
ln -sf ~/wps/met_em* .
```
* Configure `namelist.input` to the correct start/end date and time just like `namelist.wps`, then run the "real" program (according to them). In ideal case, you omit mpirun and only call `./ideal.exe`, or use only `-np 1` in the parameter. (Somehow, at least 2D idealized case can only use 1 processing core)
```
mpirun -np 1 ./real.exe
```
* (Optional) Check if it is running correctly by looking at the tail of `rsl` files. It should show something along the line of `SUCCESS`, and there should be files named `wrfbdy_d01` and `wrfinput_d0*` in the directory
```
tail rsl.error.0000
```
* To run WRF, type something similar to (Again, in ideal case, no need to use `mpirun`)
```
mpirun -np 8 ./wrf.exe
```
* (Optional) Similarly, you can check the results of it
```
tail rsl.error.0000
```
