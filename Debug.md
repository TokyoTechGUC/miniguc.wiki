# 🐛 Common Bugs
## WRF/WPS Installation / Running Simulation
> error: C compiler cannot create executables

Check your `config.log` file for any error (search for "error" string), then check it with other bugs in this section

> ${NETCDF}/include/netcdf.inc not found

It's likely that your `netcdf-c` or `netcdf-fortran` is not creating the `netcdf` directory. There could be multiple issues
* The compilation failed at some point, likely at `netcdf-c`
* Wrong environment variables setting (mostly path), make sure you set the correct variables in `.bashrc` and source it after changing

> cannot find -lnetcdf: No such file or directory
> cannot find -lhdf5_hl: No such file or directory

You accidentally exported `LIBS` variable before compiling `hdf5` and `netcdf-c`, or try to recompile either one of those and forgot to clear it. Please fix it by running
```
export LIBS=""
```

> Cannot find mpif90 when compiling WPS

Make sure that you have exported this thing. Note that if you export it in the terminal, the variable will got cleared after you logged out. Putting this thing in the `.bashrc` file is probably the best option
```
export PATH=$DIR/mpich/bin:$PATH
```

> Cannot find -lpng / -ljasper / etc.

What I did is recompile the libpng and jasper, and it's back to working again.

> There is no `wrfbdy_d01` file after running `real.exe`
 
Make sure that you got at least two data at different times to for WRF to run correctly (not just at one point of time)

> /usr/bin/ld: Syntax Error

```
sudo apt-get autoremove binutils
sudo apt-get install binutils gfortran
```

> Cannot find find <module name> during compilation

Make sure that you are compiling **only one model** in one repository (it cannot handle multiple models, just clone a new one)

> ideal: error opening wrfinput for writing

In ideal case, `mpirun` cannot be used (as it is not running in parallel)

## Urban Parameter Installation
> Optional fields not processed by geogrid.

This happened to me with urban parameters. Check your syntax on `geog_data_res` that you didn't typed `+` as '_'
