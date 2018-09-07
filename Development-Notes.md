## xarray.open_mfdataset vs xarray.open_dataset + xarray.concat

Made a quick test performing a typical calculation on a subset of the data (time and region) contained in different netCDF files. 

- method_1 uses xarray.open_mfdataset to open the netCDF files 
- method_2 uses xarray.open_dataset and then xarray.concat to concatenate the data. 

I compared both methods in term of speed and memory usage using [memory_profiler](https://pypi.org/project/memory_profiler/). The results suggest no speed gain using method_2 instead of method_1. The memory usage of method_2 is also more important, proportionnaly to the part of the data in the netCDF file but not used in the computation (e.g. using just a relatively small subregion).

