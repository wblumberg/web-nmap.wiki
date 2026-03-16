Welcome to the web-nmap wiki!

Frontend Tasklist:

- [ ] Fix ECMWF-HR plotting examples.  The width of the grid is compressing the whole 0.25 degree grid between the International Date Line and the Prime Meridian, and is putting it all in the Southern Hemisphere.
- [ ] Restructure the LayerManager UI to include a product picker per source and better navigation of the data.
- [ ] Enable plotting of markers for things like lightning strikes, storm reports, etc.
- [ ] Offer the ability to color the markers and text based upon thresholds (colormaps for number-based value).
- [ ] Figure out how to plot geometric data (watch boxes, warning boxes, track lines, etc.)

Backend Tasklist:
- [ ] Serve some surface meteorology data, with the ability to do binning/windowing of the dataset.
- [ ] Set up the serving of MRMS data to do testing with it.
- [ ] Set up API metrics to monitor how long it takes to make API requests from the frontend - this way we can keep track of where we need to optimize our data.