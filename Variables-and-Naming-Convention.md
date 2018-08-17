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

### Variable Naming Convention
A simple variable naming convention is applied. _PPPP_T_VV_LLLLL_.
_PPPP_- product name (incase you extract it) where the length will be variable and may include underscores.
_T_ - type of product. This will be a _P_ for prediction or forecast and _A_ for analysis.
_VV_ - an internal variable identified used by ECCC that CaSPAr has kept for consistency. In the netCDF file the longname will also be available.
_LLLLL_ - product level indicator. This can actually have several meanings. For atmospheric variables this is the percentage of the atmosphere based on pressure elevation. Divide the number by 100 to get the percentage value. 10000 is the bottom of the atmosphere, 0 is the top of the atmosphere 09950 would be 99.5% etc. For CaSPAr, as the name implies, the focus is surface predictions so we only archive atmospheric variables near the surface. The level 0 can also indicate some surface variables. In CaSPAr this can been conveniently replaced with SFC. Other variables have integer numbers for levels. We again replace this for users convenience. For soil information this is usually _10cm meaning a soil layer of a depth from 0-10cm or Profile which is 0-[2]m or the full depth of the modelled soil profile. _It is important to note that this overlaps with the 10cm data_. In other cases the integers represent other types of land cover. For example, in RDPS 1:Vegetated Land, 2:Glaciers, 3:Open Water. Again the integers are replaced in variable names. 