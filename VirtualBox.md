# VirtualBox for Small-Scale WRF Model
## What is this?
As an addition to my independent research project, I created a virtualbox of my mini PC to put it in this SSD so that people can use it to run on any operating system.

* username: `****`
* password: `****`

## How to use it?
* Install Oracle VirtualBox (https://www.oracle.com/virtualization/technologies/vm/downloads/virtualbox-downloads.html).
* Download the virtual machine files from here http://131.112.80.204/opendap/public/vm/contents.html
* In the program, click "Open" and select `miniguc/miniguc.vbox` from this SSD.
* Configure the amount of RAM and CPU cores you want to use.
* The model is ready!

## System environments
* Ubuntu 24.04LTS
* 900 GB of storage

## Things that are included
* A pre-compiled WRF (`em_real`) and WPS version 4.6.0 with all the dependencies
* Urban parameters add-on for WRF (`wps-geog/slucm`)
* Climate data on February 6, 2026 on a 3-hour interval up until 90 hours of prediction (`data` directory)
* Virtual environment `.wrf` with `wrf-python`, `netCDF4`, and other necessary modules for working with WRF files
* Automation, file modification, and visualization scripts (`scripts` directory)
* Jupyter notebook with `nbclassic` add-on
* Template for simulation, including settings for `namelist.wps` in WPS and `namelist.input` in WRF. Check `runs/run-template` for more details
* A sample simulation with results (`runs/001-test-run`)
* And many more!

## Things you should know
* Results from visualization script are provided either in `runs/{run_id}/results/` directory for run-specific results, or `~/results/` directory if it contains results from multiple runs.

Check out `TokyoTechGUC/miniguc` repository on GitHub to see more details about this project. Also, thank you Alvin-sensei for the SSD!
