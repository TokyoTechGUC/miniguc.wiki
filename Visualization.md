# 📊 Data Visualization
## Dependencies Installation
* There will be other dependencies when you try to visualize the image. Use the following command to install them
```
conda install -c conda-forge xarray
conda install -c conda-forge matplotlib
conda install -c conda-forge netcdf4 h5netcdf
```
* Also install `wrf-python` (has to be installed manually <- Actually, I think it also exists in certain version of pip)
```
git clone https://github.com/NCAR/wrf-python.git
cd wrf-python
pip install .
```

## Using Remote Jupyter Notebook / Jupyter Lab
* On remote server, run
```
jupyter notebook --no-browser --port
```
* (If you want to run a Jupyter lab, then)
```
jupyter lab --no-browser --port
```
* Then, we do SSH tunneling on our local
```
# On local machine
ssh -fNL 8080:localhost:8080 guc@miniguc1
```
* Then, you should be able to access jupyter notebook from localhost:8080

### (For Neovim Users) Using Jupynium
This is, in my opinion, the easiest way to integrate vim into jupyter notebook on remote host (in contrast to IPythonKernel)

For packer user, you can setup [jupynium.nvim](https://github.com/kiyoon/jupynium.nvim) package like this
```lua
use {
    "kiyoon/jupynium.nvim",
    run = "/home/mok/work/lab/lab/bin/pip install .",
    config = function()
        require("jupynium").setup({ 
            default_notebook_URL = "localhost:8080/nbclassic",
            python_host = "/home/mok/work/lab/lab/bin/python3",
            auto_download_ipynb = true,
            notebook_dir = "localhost:8080/nbclassic/tree/tmp",
        })
    end
}
```

And these are some example keymaps that I use

```lua
vim.keymap.set('n', '<leader>ok', ":JupyniumStartAndAttachToServer<CR>:JupyniumStartSync tmp/workspace.ipynb<CR>")
vim.keymap.set('n', '<leader>co', "o<CR><Esc>i# %%<CR><Esc>")
vim.keymap.set('n', '<leader><space>', ":JupyniumExecuteSelectedCells<CR>")
vim.keymap.set('n', '<leader>cx', ":JupyniumKernelInterrupt<CR>")
```

Then you can start working from any python file with extension `.ju.py`. Make sure that you do a SSH tunneling every time before using this. All codes ran will be on the kernel of remote machine, so you don't have to worry about compatibility issues

## Simple Visualization
### Centralize `wrfout` Data
For convenience when processing files, it is recommended to change `frames_per_outfile` parameter in `namelist.input` of your run folder to a very large number
```
frames_per_outfile = 1000000
```

This will makes the simulation only contains one `wrfout` file that contains result from every time step, which will makes thing simpler when we use `glob()` function. The code in this documentation will be written based on the assumption that one `wrfout` file has multiple timesteps

### Visualization

To quickly visualize a variable in `wrfout` file or any other netCDF type files (`geo_em`, `met_em`, `wrfinput`, `wrfbdy`, etc.), you can take the variable and use matplotlib to visualize it
```py
from netCDF4 import Dataset
import matplotlib.pyplot as plt
from glob import glob

root_dir = "/home/guc/runs/023*" # The directory that contains your result
out_file = glob(f'{root_dir}/wrfout_*')[0] # Take the first result
var_name = 'T2' # Temperature at 2 meters
time_idx = 0 # Take the first time step

print(f'Opening {out_file}')
dataset = Dataset(out_file)
var_data = dataset[var_name][time_idx]

plt.imshow(var_data)
```

## Visualization Using `wrf-python`
`wrf-python` is a module that helps with visualization process, especially for doing vertical cross-section and getting coordinates data.

### The Bare Minimum

* To get a variable from dataset file using `wrf-python`, you can call
```py
var_data = wrf.getvar(dataset, "var_name")[0]
```
For `var_name` you can either check directly from dataset's variable list (`dataset.variables` or `dataset.ncattrs`), or some of them in [this](https://wrf-python.readthedocs.io/en/latest/user_api/generated/wrf.getvar.html) documentation 

* To get latitude, longitude coordinates to label x-ticks and y-ticks of the chart, you can call the function `latlon_coords()` like this
```py
z_data = wrf.getvar(dataset, "z")[0]
lats, lons = wrf.latlon_coords(z_data)
```
Note that `z_data` is the height data of the result file, and can be obtained from `getvar`

* To plot an accurate data relative to earth's surface, we also want to transform the coordinate as follows
```py
cart_proj = wrf.get_cartopy(z_data)
ax = plt.axes(projection=cart_proj)
```

* These are the minimum requirements for plotting the graph. To have a better control over the plot, we use `plt.contourf()` instead of `plt.imshow()` (I believe that the orientation is wrong when I tried to use `imshow` as well). The plot's coordinate also has to be transformed with the help of `cartopy.crs` module
```py
import cartopy.crs as crs
plot_lim = np.linspace(-7, 28, 21) # You can adjust this however you like, np.arange() also works
plt.contour(wrf.to_np(lons), wrf.to_np(lats), wrf.to_np(z_data), colors="black", linewidths=0.5, transform=crs.PlateCarree())
plt.contourf(wrf.to_np(lons), wrf.to_np(lats), wrf.to_np(u_data), plot_lim, cmap="Spectral_r", transform=crs.PlateCarree())
```
`extend="max"` is optional, in case you want to even out the value that went over the upper limit of `plt_lim`. Other options such as `extend="min"` and `extend="both"` are also available

* For good practice, it is also important to label the plot, such as `plt.title`, `plt.xlabel`, `plt.ylabel`, etc. as well

### Additional Useful Features
* **Gridlines**: is important for plotting the grid in the visualization
```py
# gridlines coordinate labels setup
# https://medium.com/the-barometer/plotting-wrf-data-using-python-wrf-python-and-cartopy-edition-b7bf45ff46bb
gridlines = ax.gridlines( # ax from plt.axes()
    crs=crs.PlateCarree(),
    draw_labels=True,
    x_inline=False,
    y_inline=False,
    color="black",
    linestyle="dotted"
)
gridlines.top_labels = None
gridlines.right_labels = None
```
* **Colorbar**: For labelling the value from the contour. Actually, this is also important since this is the only way to label the value on the grid
```py
cbar = plt.colorbar(shrink=.9, ticks=plot_lim[::5], extend="max") # I think you can either use extend here or contourf
cbar.ax.set_ylabel('Variable Name (unit)')
```

* **Datetime**: `wrf-python` has a function that helps you easily get the date time value of the dataset
```py
times = wrf.extract_times(dataset, timeidx=wrf.ALL_TIMES)
```
Then, we can enumerate on this `times` array to keep track of date time and output index at the same time
```py
import numpy as np
for time_idx, datetime in enumerate(times):
    datetime_string = np.datetime_as_string(datetime, unit='m').replace('T', ' ')
    print(f"Saving {datetime_string}...", end='\r')
    # ...Do something else below, maybe use datetime as title label
```

* **Quiver (Wind Direction)**: Matplotlib allows you to plot an arrow, which is really useful for plotting wind vectors

For example, if we want to visualize the wind direction of `U10` and `V10`, then we can do it like this 
```py
# Get wind magnitude on UV-plane
u_data = getvar(dataset, "U10", time_idx)
v_data = getvar(dataset, "V10", time_idx)
var_data = np.sqrt(u_data**2 + v_data**2)

z_data = getvar(dataset, "z", time_idx)[0]
cart_proj = get_cartopy(z_data)
lats, lons = latlon_coords(z_data)

plot_lim = np.linspace(-10, 30, 21)

# Mask for arrow to not be too dense
mask = (slice(None, None, 6), slice(None, None, 6))

plt.figure(figsize=(6, 6))
ax = plt.axes(projection=cart_proj)
plt.contourf(lons, lats, to_np(var_data), plot_lim, cmap="Spectral_r", transform=crs.PlateCarree())
ax.quiver(
    to_np(lons)[mask],
    to_np(lats)[mask],
    to_np(u_data)[mask],
    to_np(v_data)[mask],
    transform=crs.PlateCarree(),
    scale=75,
    width=0.003
)
```
The important parameters to change is `scale` and `width` to make the size of arrow more appropriate for the plot

### Vertical Cross-Section
Another useful function of `wrf-python` is `vertcross()`. Basically, this gets a vertical cross section value from a 3D variable data

One simple example of using this is
```py
START = (30.5, 140) # Y, X
END = (39, 140) # Y, X

start_point = CoordPair(lat = START[0], lon = START[1])
end_point = CoordPair(lat = END[0], lon = END[1])
vert_levels = np.linspace(0, 20000, 200) # Height levels of the cross section, vertcross will interpolate on this

var_data = getvar(dataset, "var_name", timeidx=time_idx) # Make sure that it's 3D
z_data = getvar(dataset, "z", timeidx=time_idx)
var_cross = wrf.vertcross(
    var_data,
    z_data,
    levels=vert_levels,
    wrfin=dataset,
    timeidx=time_idx,
    start_point=start_point,
    end_point=end_point,
    latlon=True,
    meta=True
)
```
The function mainly requires `var_data`: variable data, `z_data`: heights data, `levels`: vertical height gradient for interpolation, `wrfin`: input dataset, `timeidx`: time index of the dataset, `start_point, end_point`: coordinates on the ground to indicate the plane

To plot the value, we can do it in the similar way as normal case, with a little change on the x, y labels. The intuition is we obtain the (latitude, longitude) tuples, `coord_pair_labels` in this case, and use that as x-tick labels. `vert_vals` is then used for y-tick labels (height)
```py
vert_vals = wrf.to_np(var_template.coords["vertical"])
coord_pairs = wrf.to_np(var_template.coords['xy_loc'])
coord_pair_labels = [pair.latlon_str() for pair in to_np(coord_pairs)]
ax.set_xticks(np.arange(coord_pairs.shape[0])[::30])
plt.ylabel('Height (m)')
plt.xlabel('Coordinates')
plt.contourf(coord_pair_labels, vert_levels, var_cross_means / len(times), plot_lim, cmap="Spectral_r")
```

## Make a Visualization Video
For my case, I used `ffmpeg` to create a video from a list of `.png` images saved from python script

* The script I used is as shown below. Make sure to change `SEARCH_STRING` to match your folder structure
```shell
#! /bin/bash
SEARCH_STRING="/home/guc/runs/$1*/results/images/*.png"
ffmpeg -framerate 15 -pattern_type glob -i "$SEARCH_STRING" -y \
       	-c:v libx264 -pix_fmt yuv420p out.mp4
```
