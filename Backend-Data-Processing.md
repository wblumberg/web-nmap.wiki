On the level of the backend (data ingest layer), we need to be processing the data in a way that the API can access exactly what we need as fast as we can.

## Gridded data from different sources

GRIB2/NetCDF -> Zarr conversions for a specific set of GRIB2/NetCDF data.  This will mean that we need to extract the grid information for this data and include it in the Zarr data.  If we are doing ensemble data processing, we may want to do more post processing of the data.  For example:

- mean fields (e.g., mean 500 mb heights)
- spread fields (e.g., std PMSL)
- spaghetti contours (e.g., 70 F isodrosotherm)
- probabilities (e.g., probability of STP>1)
- decile plots (where on the grid 60% of the members displayed at least 0.01" of precip)
- neighborhood probabilities for hourly windows (UH>75 m2/s2 in 1-hr, 4-hr, 24-hr windows)
- max value (e.g., max reflectivity)
- min value (e.g., min UH)
- probability matched mean (PMM)
- localized probability matched mean (LPMM)

We will want to keep our naming conventions consistent so the product scripts don't get all funky with it.  The post processing could be done using the MRI machine.

## Point data from different sources

We need to put the point data in a good format that is easily accessible.  Maybe Parquet?

## Geometry data from different sources

I have no idea how to store this.