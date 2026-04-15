## Possible Optimizations

While experimenting with the frontend, I've noticed a number of areas where possible optimizations could be made:

1. The backend could serve the frontend information about which Zarr store to open up for imagery, analysis grids, and forecast grids.  This would bypass the need to open up the zarr store and compress the data into the ProtocolBuffer and then send it, which then the frontend has to process the payload that was delivered.  Wouldn't have to worry about the streaming of data anymore.

2. When multiple layers are combined (for example, MESOANALYSIS_GRID MLCAPE and 0-6 km SHEAR wind vectors), the frontend sends a request to the backend for data for each data Product.  So, there's a series of calls to each analysis time for the MLCAPE data, a reception of that data by the frontend, and then a series of calls to each analysis time for the 0-6 km shear u and v, and a reception of that data by the frontend.  Perhaps if there are multiple products being requested, we can merge their requests by SOURCE_ID and make one request for all of the data variables we need.  A similar sort of thing might be useful even if we make the frontend handle the Zarr loading rather than the backend.

3. The delivery of point data from the backend is often very redundant.  For each frame, often the same data is requested multiple times.  Maybe I can make the frontend smarter and reuse the cache to bypass asking the backend for data too many times.  This would be especially useful with the lightning data points, which become quite large.  We want to reduce the amount of time it takes to load in the data as much as we can.  

4. We need to be smarter about memory usage by thinking about the precision by which data is stored.  I'm getting warnings from Google Chrome about high memory usage.  For example, I'm looking at some raster data and it's being stored as Float16 (ex: MRMS Base ReflectivityQC is about 49.5 MB per frame).  Because it's radar data (and the same will be true for satellite data), we should consider storing the data as Int16 instead.  All the extra precision isn't really being used (expect for RotationTracks).  In that case, we can multiply it into an int and then in the colorbar provide a multiplier in the title (e.g.: x 10^-2 s-1).

## Modifications to the App Structure

1. Time matching is currently being done by the frontend, while we could do this with the backend.  I'm not sure how well it's working right now - it might be a centered time matching.  This would allow me to test the logic a little faster.

2. Right now the console logging is really busy, especially when looping is occurring.  Might want to investigate how to change logging levels and only output certain messages.  We should put color tags back into the console so I can more quickly scan for certain messages.

3. Extend the state dictionary to hold some key values, such as number of frames in loop, auto-update status, etc.  This way that when we have the auto-update, we have a consistent number of frames in the active loop.

4. Include a title for the loop on the bottom of the map.  Stack the title, each listing the product/datasource/times.  

5. Point data in the backend right now doesn't have a column that indicates the site name.  This would be useful for the bin windowing of the data points.  I'm seeing flickering in the loops of the METAR data at each site, so I think the binning logic might have a bug in it.

6. The active sources list is a little too generic (SATELLITE/gridded_imagery/ GOES-East CONUS - C08 or MODEL_ENS/gridded_forecast/HREF Ensemble).  In the case of the HREF Ensemble, we have no knowledge of what products we'll be loading.

7. The timeline on the Data Source Manager should be showing the default time window for that source.  It's not doing that right now.

8. Update the default zoom on the US when the map loads.

## Possible features

1. Include a product description to be shown on the dataSelector.  Could also include information about the colors used, what type of contours, a sample station diagram, a sample colorbar, the color outline for a watch/warning, etc.  This way the user has an idea of what kind of colors each product creates and if there are any clashing colors.

## Testing

1. Need to test how well the watchdog on the API works at sending the app information about new datasets.  We need to develop logic that will take this, download the data, and append it to the loop, meanwhile dropping old loop frames.

2. How does the server-side and client-side cache work?  How can I improve the app by using these more intelligently?

3. How does the layering work?  I'm seeing instances in which layers (e.g., point data or contours) are being put beneath fill or raster layers.  This needs to be fixed so layer types have a priority or Z-level.



