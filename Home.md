Welcome to the web-nmap wiki!

Frontend Tasklist:

- [x] Fix ECMWF-HR plotting examples.  The width of the grid is compressing the whole 0.25 degree grid between the International Date Line and the Prime Meridian, and is putting it all in the Southern Hemisphere.
- [x] Restructure the LayerManager UI to include a product picker per source and better navigation of the data. (Hold off on this until sufficient testing has been done, it will remove extra clicking work when testing).
- [x] Enable plotting of markers for things like lightning strikes, storm reports, etc.
- [x] Offer the ability to color the markers and text based upon thresholds (colormaps for number-based value).  This may be an APGL pull request.
- [x] Figure out how to plot geometric data within the APGL framework (watch boxes, warning boxes, track lines, etc.)
- [x] Start making frames instantly available to view even though data is still coming in.
- [x] Got the Geostationary Satellite data plotting via the develop branch of AutumnPlot-GL.
- [x] Get the logic for the auto-update capabilities working (e.g., auto-update the satellite loop or observed data).
- [x] The develop branch of AutumnPlot-GL breaks the contour plotting and labeling in the app.  I don't know why.  Need to resolve this.
- [x] Experiment with the time-matching.  I think this would be best if I had the contouring working - could do a contour analysis and satellite plot.
- [ ] Enable the ability to label frames as "bad" so the looper skips them.
- [x] Create a slider in the GUI to alter the loop speeds.
- [ ] Fix times in title so they are unique to each dataset (for example, mesoanalysis should only be hourly, while satellite is 5 min).
- [ ] Design a basemap editor so the user can configure the underlying basemap (e.g., mercator/globe, add highways, locations, change county outlines, etc.)
- [ ] Update active sources list to be more informative about the data products being plotted.
- [x] Revise the way that forecast grids get sent/received.  Right now we're still using the ProtocolBuffer, which is slow.  We could be doing this much faster by sending the compressed Zarr chunks over HTTP.
- [x] Fix bug where the frames get out of order (increasing time ordinal gets broken) when auto-updating occurs and we are looping.
- [x] Fix title source tag to be more human readable (instead of ECMWF_ENS, put ECMWF Ensemble).

Backend Tasklist:
- [x] Serve some surface meteorology data, with the ability to do binning/windowing of the dataset.
- [x] Set up the serving of MRMS data to do testing with it. (see meso:/home/gblumberg/ingest/mrms/mrms_grb2zarr.py)
- [x] Set up API metrics to monitor how long it takes to make API requests from the frontend - this way we can keep track of where we need to optimize our data.
- [x] Set up API to serve GOES CONUS data (currently only serving Channel 2, 9, and 13; VIS, UPPER WV, IR).
- [x] Determine a specialized protocol for fast serving datasets.
- [x] Test serving gridded data via ProtocolBuffer - tested this using model forecasts (e.g., HREF, ECMWF-HR) and analysis grids (e.g., GOES-E CONUS, Hourly Mesoanalysis).
- [x] Test serving point data via ProtocolBuffer - need to test this using lightning data points, METAR/SynopticAPI observations, air quality observations, etc.
- [x] Test serving geometric data via ProtocolBuffer - watch and warning boxes for an initial test.
- [x] Experiment with Parquet for serving point data.
- [x] Find out how to store GOES data in one Zarr data and serve channels and products from it (e.g., Ch2, Ch8, Ch13, CAPE, etc. at a single time stamp).  
- [x] Figure out how to store MRMS data in one Zarr data per time and serve products from it as individual grids (e.g., RALA, MESH, POSH, RotTrack).
- [ ] Set up backend to serve metadata about each data source to the frontend. For example, a description of the data source, the default number of data frames to show when you load it into the timeline (2 days?) and how many data frames are automatically selected for the loop (10 frames or all?).  Also time matching rules?
- [ ] Figure out how to serve VAD profiles to the frontend.  How should I store these profiles?  Parquet?  How should I interpolate them?
- [ ] Find out how to serve a contour for spaghetti plots.
- [ ] Add in SynopticAPI data source.
- [ ] Add in VAD data source.
- [ ] Add in aircraft recon data source.
- [x] Be able to serve more than one type of warning or watch per request.  This will help us compress product scripts.

Data Store Tasklist:
- [x] Set up HREF processing scripts on MRI (as of 4/1/2026 href members are being stored, but href_ensemble isn't being created).
- [x] Ingest netCDF satellite imagery from LDM.
- [x] Regular conversion of satellite netCDF to zarr store.
- [x] Ingest MRMS GRIB2 datasets from LDM.  MRMS datasets have various frequencies: 1-min, 2-min, 5-min, 10-min, 15-min, 30-min, 60-min.
- [x] Regular conversion of MRMS GRIB2 datasets to Zarr store (connect to LDM).
- [x] Conversion of mesoanalysis grids and storage in Zarr store.
    - [x] SHARPlib processing
    - [x] OZO processing
    - [x] PRES processing
    - [x] SFCOA processing
    - [x] SFC processing
- [x] Ingest METAR data from LDM and convert to temporary format for serving via API.
- [x] Ingest AIRQ data and convert to temporary format for serving via API.
- [x] Ingest LTNG data and convert to format for serving in API.
- [ ] Set up ECMWF Hires to Zarr processing scripts and forward to meso.
- [x] Set up ECMWF Ensemble to Zarr processing scripts and forward to meso.
- [x] Set up GEFS Ensemble to Zarr processing scripts and forward to meso.
- [x] Set up ingest of watch/warning and storage for serving via API.
- [x] Set up clean up and deletion of old data.
- [x] Set up forwarding of HREF members to meso.
- [ ] Simplify the ECMWF and GEFS ensemble domain so we can serve spaghetti contours without needing to download the whole dataset.
- [ ] Set up more diagnostics for the mesoanalysis (e.g., frontogenesis, Theta, Theta-E)
- [ ] Figure out kerchunk and icechunk to create Zarr stores of ECMWF members so I'm not dependent upon Dynamical.org.
- [ ] Ingest SynopticAPI observations into TimescaleDB along with others.

Data sources not implemented:
- VAD winds, aircraft recon, ACARS, FAA ASDI, MPING, scatterometer data, SynopticAPI, RAOB, GOES-W, NCEP RRFS, NCEP GFS, REFS, Hourly HRRR, ECMWF IFS