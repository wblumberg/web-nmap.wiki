Welcome to the web-nmap wiki!

Frontend Tasklist:

- [x] Fix ECMWF-HR plotting examples.  The width of the grid is compressing the whole 0.25 degree grid between the International Date Line and the Prime Meridian, and is putting it all in the Southern Hemisphere.
- [ ] Restructure the LayerManager UI to include a product picker per source and better navigation of the data. (Hold off on this until sufficient testing has been done, it will remove extra clicking work when testing).
- [ ] Enable plotting of markers for things like lightning strikes, storm reports, etc.
- [x] Offer the ability to color the markers and text based upon thresholds (colormaps for number-based value).  This may be an APGL pull request.
- [x] Figure out how to plot geometric data within the APGL framework (watch boxes, warning boxes, track lines, etc.)
- [ ] Start making frames instantly available to view even though data is still coming in.

Backend Tasklist:
- [ ] Serve some surface meteorology data, with the ability to do binning/windowing of the dataset.
- [ ] Set up the serving of MRMS data to do testing with it.
- [ ] Set up API metrics to monitor how long it takes to make API requests from the frontend - this way we can keep track of where we need to optimize our data.
- [ ] Set up a specialized protocol for fast serving gridded (MRMS grids, mesoanalysis, forecast), point (ship, aircraft, ASOS), contour (500-mb 540 dam height from members), and geometric data sources (watch boxes, warnings, MDs, aircraft tracks).  Currently the API is slow to load in a large dataset using JSONResponses.