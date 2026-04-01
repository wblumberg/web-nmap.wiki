Welcome to the web-nmap wiki!

Frontend Tasklist:

- [x] Fix ECMWF-HR plotting examples.  The width of the grid is compressing the whole 0.25 degree grid between the International Date Line and the Prime Meridian, and is putting it all in the Southern Hemisphere.
- [ ] Restructure the LayerManager UI to include a product picker per source and better navigation of the data. (Hold off on this until sufficient testing has been done, it will remove extra clicking work when testing).
- [ ] Enable plotting of markers for things like lightning strikes, storm reports, etc.
- [x] Offer the ability to color the markers and text based upon thresholds (colormaps for number-based value).  This may be an APGL pull request.
- [x] Figure out how to plot geometric data within the APGL framework (watch boxes, warning boxes, track lines, etc.)
- [x] Start making frames instantly available to view even though data is still coming in.
- [x] Got the Geostationary Satellite data plotting via the develop branch of AutumnPlot-GL.
- [x] Get the logic for the auto-update capabilities working (e.g., auto-update the satellite loop or observed data).
- [ ] The develop branch of AutumnPlot-GL breaks the contour plotting in the app.  I don't know why.  Need to resolve this.
- [ ] Experiment with the time-matching to make sure it works.
- [ ] Enable the ability to label frames as "bad" so the looper skips them.
- [ ] Create a slider in the GUI to alter the loop speeds.


Backend Tasklist:
- [x] Serve some surface meteorology data, with the ability to do binning/windowing of the dataset.
- [ ] Set up the serving of MRMS data to do testing with it.
- [x] Set up API metrics to monitor how long it takes to make API requests from the frontend - this way we can keep track of where we need to optimize our data.
- [x] Set up API to serve GOES CONUS data (currently only serving Channel 2, 9, and 13; VIS, UPPER WV, IR).
- [ ] Set up a specialized protocol for fast serving gridded (MRMS grids, mesoanalysis, forecast), point (ship, aircraft, ASOS), contour (500-mb 540 dam height from members), and geometric data sources (watch boxes, warnings, MDs, aircraft tracks).  Currently the API is slow to load in a large dataset using JSONResponses.
- [ ] Experiment with Parquet for serving point data.
- [ ] Find out how to store GOES data in one Zarr data and serve channels and products from it (e.g., Ch2, Ch8, Ch13, CAPE, etc. at a single time stamp).  
- [ ] Figure out how to store MRMS data in one Zarr data per time and serve products from it as individual grids (e.g., RALA, MESH, POSH, RotTrack).