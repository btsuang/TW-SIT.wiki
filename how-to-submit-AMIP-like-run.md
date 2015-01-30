For running AMIP type runs, you might have to upload GODAS or Isshi data to GAEA, and modify "input.nml-woa" to point to the correct time series OCN profile data.

where input.nml-woa:
   use_woa_timeseries = .false.                                         => .true.
   data_names = "ptemp", "salt"                                         => variable names of potential temperatur and salinity for GODAS or Ishii netcdf files
   data_units = "C", "PSU"                                                 => their respective variable units of potential temperatur and salinity for GODAS or Ishii netcdf files
   filename = "WOA05_pottemp_salt.nc"                          => filename of GODAS or Ishii netcdf files