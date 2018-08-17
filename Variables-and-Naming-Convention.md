# File Naming Convention
Each file downloaded has a common file naming convention for convenience. 
### Deterministic Products
For deterministic products the naming convention is PRODUCT_YYYYMMDDHH.nc (i.e. RDPS_2017100200.nc) or there may be a product modifier, for example CaPA data has course and fine resolution products (CaPA_coarse_2017100218.nc) but the naming convention is really the same. 
### Ensemble Products
The naming convention for ensemble products is the same except all ensembles are in independent files. The convention is PRODUCT_YYYYMMDDHH_EEE.nc (i.e. CaLDAS_2017100200_002.nc) where the 002 indicates that it is the second ensemble member. The ensemble number 000 is a special member in that it is the reference ensemble member. In CaSPAr if you request and ensemble product you will receive all members of the ensemble rather than just being able to request single members. (__If you really think about it why would you want an ensemble if you didn't want all of the members?__)

# Product Variable Data
## General Information

### Time Step Availability
Each CaSPAr data product can have several variables associated with it. Each of these variables are used in the ECCC modelling process and are sometimes only available during specific forecast horizons. Most variables are available at all forecast horizons. Some variables are used to initialize the forecast and are only available at the very first time step, usually T=0. In other cases a variable may only be available at specific forecast horizons such as every 4 or every 6 hours. 

A netCDF file will have data stored in a (lat,lon,time) array where time is the forecast horizon. Unfortunately the axis variables in the netCDF file must have consistent dimensions. If a variable is requested that is not available at all horizons a missing value will automatically be inserted. The details are somewhat irrelevant for our purposes here, but the netCDF API efficiently replaces and compresses the missing values so the difference in file size is negligible. 