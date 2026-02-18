# ✏️ Data Modification
This section is important for people who wants to create a custom scenario for their simulation: e.g. seabreeze

The main tool that will be used for modifications are `python` with mostly the dependencies of `netCDF4` module. **Make sure to [install all the necessary dependencies](https://github.com/TokyoTechGUC/miniguc/wiki/Python-Setup) before working on these scripts**

The modifications will be done in 4 layers: `geo_em`, `met_em`, `wrfinput`, `wrfbdy` which some of them are dependent on another, so each file might only requires a few modifications

*Remark: There are modification scripts provided in this repository, but make sure to create a directory called `modified-files` in the home (`~`) of the mini PC before using it, i.e. `mkdir ~/modified-files`, this is the mistake from my part*

## General Idea
To "make" a valid netcdf file that isn't corrupted after the changes, we consider these three steps
1. Copy file attributes + some modifications
2. Copy variables and dimensions
3. Modify variables

### Structure
We can use python simple file I/O for writing these netcdf files
```py
with Dataset(input_file_name, 'r', format='NETCDF4') as src:
    with Dataset(output_file_name, 'w', format='NETCDF4') as out:
        # Write your modification code here 
```

### Copy File Attributes
The attribute can be simply copied like this
```py
attributes = src.__dict__
out.setncatts(attributes)
```

Note that you can also add extra attributes to label more things to your new file
```py
attributes['TITLE'] += ' (MODIFIED)'
attributes['NOTE'] = 'Idealized Urban-grassland by Mok'
```

### Copy Variables Dimensions
For every variable dimensions in the file, we also need to copy it to the output. The case with unlimited dimensions should also be handled

If you want to change the dimension of any variable in the file, you can also change it here. However, it's not quite common to do that
```py
# Copy dimensions
for name, dimension in src.dimensions.items():
    dimension_size = (
        len(dimension) if not dimension.isunlimited() else None
    ) # The value should be None for unlimited dimension

    # Create the dimension with its size, make sure to modify it
    # if you changed the variable dimension
    out.createDimension(name, dimension_size)
```

### Modify Variables
This is the part where we want to work on the most. This part assigns the variable to the output file. One way to do this is copy everything first, then modify each variable by overwriting the value later 
(*Note: `zlib`, `complevel`, and `shuffle` are for lossless compression. It reduces the storage space to store these files, with a trade-off of longer read/write time*)
```py
# Modify the variable, see function on the cell above
for name, variable in src.variables.items():
    out.createVariable(
        name,
        variable.datatype,
        variable.dimensions,
        zlib = True,            # Lossless compression (optional)
        complevel = 5,          # Lossless compression (optional)
        shuffle = True          # Lossless compression (optional)
    )

    # Set output variable attributes
    out[name].setncatts(src[name].__dict__)
    out[name][:] = src[name][:]
```

For example, we could try to amplify the X-direction wind by 3 times like this:
```py
out['U'][:] = out['U'][:] * 3
```
It's important to add slice operator (`[:]`) after the variable data, since the value will only get overwritten that way

Another way that I do to organize complicated modification logic is to create a separate function to handle them. For example, the function below averages all variables in `var_names` on each z-layer, and is defined like this:
```py
import numpy as np
def modify_convert_uniform(src: Dataset, var_names: list[str]) -> Dataset:
    '''
    Convert all variables in the src file to uniform average
    src         source dataset
    var_names   list of variable names to average
    '''
    for var_name in var_names:
        modified_var = src.variables[var_name][:]
        print(f'Averaging {var_name}...', end='\r')
        for time_idx in range(src.variables[var_name].shape[0]):
            average_value = np.mean(src.variables[var_name][time_idx])
            modified_var[time_idx][:] = average_value
        src.variables[var_name][:] = modified_var

    return src
```

One thing to note about this function is it should return the dataset out, which will be important for the next part. We will call the function to receive the value, in which the old value will be overwritten by it (to put it simply, we treat the process as out-of-place)
```py
var_names = ['U', 'V', 'W']
out = modify_convert_uniform(out, var_names)
```
We can see that this function will make the wind in X, Y, and Z direction uniform on each vertical layer, as denoted by `U`, `V`, and `W` in `var_names`

This is the main idea of how you modify the variables. You can apply these idea to modify any variables available in the input files. The later sections will briefly go through the type of variables that appear in each file to give some intuition of where to modify it

## Geogrid (`geo_em`)
This is the first file you should edit, as it reduce the workload of modifying other geological properties in the other files. The important variables here are
* `LU_INDEX`: Land use index, the main part of idealized condition. This should be modified with
    * `LANDMASK`: Mask for land/water
    * `LANDUSEF`: An array containing fraction of landuse, the value in the array index `i` corresponds to the fraction of land type `i` in that grid
* `HGT_M`: Terrain height
* Urban parameters
    * `MH_URB2D`: Mean building height
    * `ZD_URB2D`: 
    * `Z0_URB2D`: Roughness length
    * `BUILD_AREA_FRACTION`: lambda p
    * `LF_URB2D_S`: lambda f
* `COSALPHA*`, `SINALPHA*`, `E`, `F`: Variables related to Earth rotation

## Metgrid (`met_em`)
This is the file generated using data from `geo_em`. Normally you don't need to modify any particular value here as it is already covered by that. You can make the values all important variables uniform again as sometimes it doesn't get covered by `geo_em` modification

## WRF Input (`wrfinput`)
This file, apart from `geo_em` and `met_em`, covers most atmospheric initial conditions such as temperature (`T`), pressure (`P`). You can check `scripts/edit-data/wrfinput.ju.py` if you want to get a general idea of which variables are modified in this stage of the file. (`list_variables()` and `plot_all_vars()` can help with visualizing the current state if you don't have `ncview`)

## WRF Boundary (`wrfbdy`)
The file works similar to `wrfinput`, but the data is modified on the border of the area instead, so make sure to also modify this file if you want to keep things consistent with the simulation condition (uniform variables, remove variables, etc.). This file is also split up into multiple time interval, e.g. 3 hours interval, so you have to be careful to modify the value for every single interval.
