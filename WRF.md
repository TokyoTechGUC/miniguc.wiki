# ⚙️ Setting Up WRF
Everything will be followed from https://www2.mmm.ucar.edu/wrf/OnLineTutorial/compilation_tutorial.php
## System Environment Tests
* Install `gfortran` and `csh` package (also `gcc`, `cpp`, and `perl` if you don't have one, check by using command `which <package name>`)
```
sudo apt-get install gfortran csh
```
* Make sure the version of `gcc` is more than 9.0 (likely yes for Ubuntu 24.04)
```
gcc --version
```
* At the home directory (`~/`), create a directory with name `tests`. This will be used for testing our dependencies
```
mkdir tests
```
* Go into `TESTS` directory, get the test .tar file and extract it
```
cd ~/tests
wget https://www2.mmm.ucar.edu/wrf/OnLineTutorial/compile_tutorial/tar_files/Fortran_C_tests.tar
tar -xf *.tar && rm *.tar
```
* **Test 1**: Fixed format fortran test
```
gfortran TEST_1_fortran_only_fixed.f && ./a.out
```
Should show `SUCCESS test 1 fortran only fixed format`

* **Test 2**: Fixed format fortran test
```
gfortran TEST_2_fortran_only_free.f90 && ./a.out
```
Should show `SUCCESS test 2 fortran only free format`

* **Test 3**: C
```
gcc TEST_3_c_only.c && ./a.out
```
Should show `SUCCESS test 3 c only`

* **Test 4**: Fortran Calling a C Function
```
gcc -c -m64 TEST_4_fortran+c_c.c
gfortran -c -m64 TEST_4_fortran+c_f.f90
gfortran -m64 TEST_4_fortran+c_f.o TEST_4_fortran+c_c.o
./a.out
```
Should show `SUCCESS test 4 fortran calling c`

* **Test 5-7**: csh, perl, sh
```
./TEST_csh.csh
./TEST_perl.pl
./TEST_sh.sh
```
Should show `SUCCESS csh test`, `SUCCESS perl test`, and `SUCCESS sh test`

## Building Libraries
This one I'll be installing it using GNU/gcc (A mix of https://gist.github.com/bennyistanto/fb5dcfb1f9d9b3b8745e199523368a62 and https://forum.mmm.ucar.edu/threads/full-wrf-and-wps-installation-example-gnu.12385/)
* Install dependencies
```
sudo apt-get install make g++ m4 libtool-bin
```
* Make a directory to store all the libraries needed for WRF and WPS
```
mkdir libraries
```
* Set up environment, paste this thing into `~/.bashrc` after everything else in that file (**important**: you probably don't want to reinstall every library like me)
```
# WRF Configuration Setting
# Compilers
export CC=/usr/bin/gcc
export CXX=/usr/bin/g++
export FC=/usr/bin/gfortran
export FCFLAGS="-m64"
export F77=/usr/bin/gfortran
export FFLAGS="-m64"
# Directory
export DIR=$HOME/libraries
export WRF_DIR=$HOME/models/real
export MPICH=$DIR/mpich
export NETCDF=$DIR/netcdf
export JASPERLIB=$DIR/grib2/lib
export JASPERINC=$DIR/grib2/include
export PATH=$DIR/grib2/bin:$MPICH/bin:$NETCDF/bin:$PATH
# Libraries
export LD_LIBRARY_PATH=$DIR/grib2/lib:$LD_LIBRARY_PATH
export LDFLAGS="-L$DIR/grib2/lib"
export CPPFLAGS="-I$DIR/grib2/include"
```
* Exit the editor and run this command to apply the new changes
```
source ~/.bashrc
```
* Next, go into `libraries` directory and get the installation files
```
cd ~/libraries
wget https://github.com/pmodels/mpich/releases/download/v3.4.3/mpich-3.4.3.tar.gz
wget https://www2.mmm.ucar.edu/wrf/OnLineTutorial/compile_tutorial/tar_files/zlib-1.2.11.tar.gz
wget https://www2.mmm.ucar.edu/wrf/OnLineTutorial/compile_tutorial/tar_files/libpng-1.2.50.tar.gz
wget https://www2.mmm.ucar.edu/wrf/OnLineTutorial/compile_tutorial/tar_files/jasper-1.900.1.tar.gz
wget https://docs.hdfgroup.org/archive/support/ftp/HDF5/releases/hdf5-1.12/hdf5-1.12.0/src/hdf5-1.12.0.tar.gz
wget https://github.com/Unidata/netcdf-c/archive/refs/tags/v4.8.1.tar.gz -O netcdf-c-4.8.1.tar.gz
wget https://github.com/Unidata/netcdf-fortran/archive/refs/tags/v4.5.4.tar.gz -O netcdf-fortran-4.5.4.tar.gz
```

* Next, it is recommended to install these libraries with these following order below. Some of them are dependent on each other
* Note that `make -j 4`, you can change the number `4` to any number of cpu cores you want to use (recommended to be as many as possible). To check the number of cores, you can run
```
grep 'cpu cores' /proc/cpuinfo | uniq
```

### mpich
#### Command
```
tar xzvf mpich-3.4.3.tar.gz
cd mpich-3.4.3
export FFLAGS=-fallow-argument-mismatch
./configure --prefix=$DIR/mpich --with-device=ch3:nemesis --enable-fast=all,O3 --disable-float --enable-threads=multiple
make -j 4 2>&1
make install
export PATH=$DIR/mpich/bin:$PATH
cd ..
```
* Recommend to put this thing in your `~/.bashrc` too
```
export PATH=$DIR/mpich/bin:$PATH
```

### zlib
#### Command
```
tar xzvf zlib-1.2.11.tar.gz
cd zlib-1.2.11
./configure --prefix=$DIR/grib2
make -j 4 
make install
cd ..
```

### libpng
#### Command
```
tar xzvf libpng-1.2.50.tar.gz
cd libpng-1.2.50
./configure --prefix=$DIR/grib2
make -j 4 
make install
cd ..
```
#### Remarks
* Build this after `zlib`

### jasper
#### Command
```
tar xzvf jasper-1.900.1.tar.gz
cd jasper-1.900.1
./configure --prefix=$DIR/grib2
make -j 4
make install
cd ..
```

### hdf5
#### Command
```
tar xzvf hdf5-1.12.0.tar.gz
cd hdf5-1.12.0
./configure --prefix=$DIR/grib2 --with-zlib=$DIR/grib2 --enable-hl --enable-fortran
make -j 4 
make install
cd ..
```
#### Remarks
* DO NOT EXPORT ANY ENV VARIABLE CALLED `LIBS` (it's going to prevent c compiler from working)

### netcdf-c
#### Command
```
tar xzvf netcdf-c-4.8.1.tar.gz
cd netcdf-c-4.8.1
CPPFLAGS=-I$DIR/grib2/include LDFLAGS=-L$DIR/grib2/lib ./configure \
--prefix=$DIR/netcdf --with-hdf5=$DIR/grib2 --disable-dap \
--enable-netcdf-4 --enable-netcdf4 --enable-shared --enable-static \
--enable-large-file-tests  --enable-hdf5 --enable-nczarr
make -j 4
make install
libtool --finish $DIR/netcdf/lib
cd ..
```
#### Remarks
* If you want to run `make check` command, make sure to install `unzip` package (`sudo apt-get install unzip`)
* DO NOT EXPORT ANY ENV VARIABLE CALLED `LIBS` (it's going to prevent c compiler from working)

### netcdf-fortran
#### Prerequisites
* Go to `.bashrc`, change this
```
export CPPFLAGS="-I$DIR/grib2/include"
export LDFLAGS="-L$DIR/grib2/lib"
export LD_LIBRARY_PATH=$DIR/grib2/lib:$LD_LIBRARY_PATH
```
to this (yes, now you are allowed to change it)
```
export CPPFLAGS="-I$DIR/netcdf/include -I$DIR/grib2/include"
export LDFLAGS="-L$DIR/netcdf/lib -L$DIR/grib2/lib"
export LD_LIBRARY_PATH=$DIR/netcdf/lib:$DIR/grib2/lib:$LD_LIBRARY_PATH
export LIBS="-lnetcdf -lz -lhdf5_hl -lhdf5 -lm"
```
* Don't forget to update the config
```
source ~/.bashrc
```

#### Command
```
tar xzvf netcdf-fortran-4.5.4.tar.gz
cd netcdf-fortran-4.5.4
CPPFLAGS="-I$DIR/netcdf/include -I$DIR/grib2/include" \
LDFLAGS="-L$DIR/netcdf/lib -L$DIR/grib2/lib" \
./configure --prefix=$DIR/netcdf --enable-shared --enable-static \
--enable-large-file-tests --disable-fortran-type-check
make -j 4
make install
cd ..
```

### Cleanup
* Remove all packages
```
sudo apt-get purge libtool-bin
rm *.tar.gz
```

## Library Compatibility Tests
* Go to `tests` directory
```
cd ~/tests
```
* Get the test files + setup
```
wget https://www2.mmm.ucar.edu/wrf/OnLineTutorial/compile_tutorial/tar_files/Fortran_C_NETCDF_MPI_tests.tar
tar -xf Fortran_C_NETCDF_MPI_tests.tar && rm *.tar
cp ${NETCDF}/include/netcdf.inc .
```
* **Test 1** Fortran + C + NetCDF
```
gfortran -c 01_fortran+c+netcdf_f.f
gcc -c 01_fortran+c+netcdf_c.c
gfortran 01_fortran+c+netcdf_f.o 01_fortran+c+netcdf_c.o \
     -L${NETCDF}/lib -lnetcdff -lnetcdf
./a.out
```
should show `SUCCESS test 1 fortran + c + netcdf`

* **Test 2** Fortran + C + NetCDF + MPI
```
mpif90 -c 02_fortran+c+netcdf+mpi_f.f
mpicc -c 02_fortran+c+netcdf+mpi_c.c
mpif90 02_fortran+c+netcdf+mpi_f.o \
02_fortran+c+netcdf+mpi_c.o \
     -L${NETCDF}/lib -lnetcdff -lnetcdf
mpirun ./a.out
```
should show `SUCCESS test 1 fortran + c + netcdf + mpi`

## Building WRF
* Move to home (`~`) directory
```
cd ~
```
* Clone into the WRF v4.6 repository, by this wiki naming convention, we want to clone it as a lowercase `wrf` name too.
```
git clone https://github.com/wrf-model/WRF wrf
cd wrf
git switch release-v4.6.0
```
* In order to make a clean structure of how we manage the model, let's keep this WRF as a source (pre-compiled) version, and make another place to put a different models there. This first one we'll try compiling will be called a `real` model
```
cd ~
mkdir models
cp -r ~/wrf ~/models/real
```
* Go into `real` WRF directory and create a configuration file by running the command `./configure`
```
cd ~/models/real
./configure
```
* My assumption is we want to use Distributed-memory Parallelism for GNU (ref: https://gist.github.com/bennyistanto/fb5dcfb1f9d9b3b8745e199523368a62#5-building-wrf), **So, pick option 34, then select nesting options as 1**
* Note that for 2D case, we cannot use parallel, so pick option 33 (smpar) with the nesting option as 0
* Then, there are these possible options to compile
```
 em_real (3d real case)
 em_quarter_ss (3d ideal case)
 em_b_wave (3d ideal case)
 em_les (3d ideal case)
 em_heldsuarez (3d ideal case)
 em_tropical_cyclone (3d ideal case)
 em_hill2d_x (2d ideal case)
 em_squall2d_x (2d ideal case)
 em_squall2d_y (2d ideal case)
 em_grav2d_x (2d ideal case)
 em_seabreeze2d_x (2d ideal case)
 em_scm_xy (1d ideal case)
```
* run the `./compile` command with one of the options. In this case I'll be using `em_real`. Before running, feel free to check the section about using `tmux` below

**Note**: `-j <cores>` is to specify how many cpu cores do we want to use. To check the number of cores, use `nproc` command
(It says that the compilation will take about 20-30 minutes. Let's see how fast it's going to be with 10 cores 😈) --> took like 5-10 minutes, I think
```
./compile -j 4 em_real
```

**Note 2**: If you want to compile a different option, make sure to run the `./clean` command first


### (Optional) Using tmux
If you want to run the compilation in the background and do something else, consider using `tmux`. It allows you to actually keep the process running even after you disconnected from ssh
* First, create a session
```
tmux
```
* Run any command you want within the session (compilation, etc)
* Then, to minimize (detach the session), press `Ctrl+B`, then type
```
:detach
```
or, `Ctrl+B` then `D`
* To re-attach the session, type in the command line
```
tmux attach
```
* To kill the session, attach the session, press `Ctrl+B`, then type
```
:kill-session
```
* Check if the compilation is completed by looking for the .exe files
```
ls -ls ~/models/real/*.exe
```
You should find `wrf.exe`, `real.exe`, `ndown.exe`, and `tc.exe` (`wrf.exe` and `idea.exe` for idealized case)

## Building WPS
* Clone the WPS with the name `wps`. Version 4.6 will be used.
```
cd ~
git clone https://github.com/wrf-model/WPS.git wps
git switch release-v4.6.0
```
* Make sure the directory is clean by running
```
cd wps
./clean
```
* Run configure
```
./configure
```
* Select option 3, then run compile
```
./compile
```
* Make sure you have `geogrid.exe`, `ungrib.exe`, and `metgrid.exe` in the directory

## Static Geography Data
* Navigate back to home (`~`) and download the file (it's pretty big so be careful)
```
cd ~
wget https://www2.mmm.ucar.edu/wrf/src/wps_files/geog_high_res_mandatory.tar.gz
```
* Unzip the file (Again, it's large so be careful). Again, rename the file to follow naming convention.
```
gunzip *.tar.gz
tar -xf *.tar
mv WPS_GEOG wps-geog
```
* Then, change the config in `WPS/namelist.wps` (Personally I use `vim`, but you can use `nano` or your text editor of choice)
```
vim ~/wps/namelist.wps
```
Change the `geog_data_path` to this, make sure to change `<username>` to your mini PC username
```
geog_data_path = ´/home/<username>/wps-geog´
```
* Feel free to remove the .tar file after this
```
cd ~
rm *.tar
```

## Obtaining Real-Time Data
* Check out this website https://ftp.ncep.noaa.gov/data/nccf/com/gfs/prod/
* Navigate to `gfs.2XXXXXXX` of your preferred date
* Select `00` then `atmos`
* Find file with format `gfs.t00z.pgrb2.0p25.fXXX`, that's the one used in the example (probably)
* Right-click then copy link of that file
* Go back to home (`~`) directory, make a directory call `data`
```
mkdir data
cd data
```
* Use `wget` command to get the file. Note that it's super slow (maybe bad network from that side, which is understandable)
* Take a look at `download-data.sh` in the `scripts` directory, it is a good automation to bulk download many files at once (will add into this tutorial later)
```
wget <copied link>
```
* Done! Don't forget to change the config `namelist.wps` in `wps` (`start_date` and `end_date`)

## Running WPS and WRF
### Running WPS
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

### Running WRF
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
ln -sf wrf.exe $HOME/models/real/main/wrf.exe
ln -sf real.exe $HOME/models/real/main/real.exe
ln -sf tc.exe $HOME/models/real/main/tc.exe
```
* In the same directory, make a symbolic link with the generated file from WPS
```
ln -sf ~/wps/met_em* .
```
* Configure `namelist.input` to the correct start/end date and time just like `namelist.wps`, then run the "real" program (according to them). In ideal case, you omit mpirun and only call `./ideal.exe`, or use only `-np 1` in the parameter. (Somehow, at least 2D idealized case can only use 1 processing core)
```
mpirun -np 1 ./real.exe
```
* Check if it is running correctly by looking at the tail of `rsl` files. It should show something along the line of `SUCCESS`, and there should be files named `wrfbdy_d01` and `wrfinput_d0*` in the directory
```
tail rsl.error.0000
```
* To run WRF, type something similar to (Again, in ideal case, no need to use `mpirun`)
```
mpirun -np 8 ./wrf.exe
```
* Similarly, you can check the results of it
```
tail rsl.error.0000
```

### Building Other Utilities
* Build miniconda3, refers to https://docs.anaconda.com/miniconda/install/#quick-command-line-install for installation
* Install x11 in ubuntu
```
sudo apt install x11-apps
```
* Install `ncview` for quick inspection
```
conda install -c conda-forge ncview
```

## Common Bugs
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

