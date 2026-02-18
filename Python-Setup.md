# ⌨️ Python Environment Setup
For this setup, I'll mostly use `pip` with virtual environment to manage all the modules. Note that `conda` is also a valid alternative for installing them, but the instructions for `conda` will not be provided in here.

* Install python virtual environment
```
sudo apt-get install python3.12-venv
```
* Create a virtual environment anywhere. Personally I put it at home directory
```
python3 -m venv .wrf
```
* Activate the environment. If you're working on a server that is made specifically for running WRF, I recommend putting this line into `~/.bashrc` file as well
```
source ~/.wrf/bin/activate
```
* Install `netCDF4` module
```
pip install netCDF4
```
* For `wrf-python`, we have to manually install it from repository, so we can start from navigating to a temporary directory to install. Personally I use `/tmp`
```
cd /tmp
```
* Then, we can clone the repository of `wrf-python`
```
git clone https://github.com/NCAR/wrf-python.git
cd wrf-python
```
* Then you can easily use `pip` to install it
```
pip install .
```
* Done! Other module dependencies should already be covered within these two modules
