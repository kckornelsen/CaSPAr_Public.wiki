# File Naming Convention
Each file downloaded has a common file naming convention for convenience. 
### Deterministic Products
For deterministic products the naming convention is PRODUCT_YYYYMMDDHH.nc (i.e. RDPS_2017100200.nc) or there may be a product modifier, for example CaPA data has course and fine resolution products (CaPA_coarse_2017100218.nc) but the naming convention is really the same. 
### Ensemble Products
The naming convention for ensemble products is the same except all ensembles are in independent files. The convention is PRODUCT_YYYYMMDDHH_EEE.nc (i.e. CaLDAS_2017100200_002.nc) where the 002 indicates that it is the second ensemble member. The ensemble number 000 is a special member in that it is the reference ensemble member. In CaSPAr if you request and ensemble product you will receive all members of the ensemble rather than just being able to request single members. (__If you really think about it why would you want an ensemble if you didn't want all of the members?__)

# Variable Names
# COMING SOON