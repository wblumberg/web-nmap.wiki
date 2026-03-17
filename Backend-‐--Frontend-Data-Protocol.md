
**Q: How should we go about sending data efficiently from the backend to the frontend?**

We have three different data types:

1.) Gridded (satellite imagery, radar mosaics, analysis grids, forecast grids)

2.) Point (surface obs, VADs, aircraft reports, ship, lightning)

3.) Geometric (watch/warning boxes, spaghetti contours, cyclone tracks, aircraft tracks)

Can send these as an "application/octet-stream" for the `media_type` in the response.  `content` will be the data/generator.  Can also send `headers` to the frontend to help us understand how to decompress the data.

## General Thoughts on Data Serving

### Ideas for serving gridded data:

- Gridded data would be best saved in ZARR format.  This way we can stream ZARR chunks to the frontend.
- Need to maximize data compression when sending the grid - we can do this by scaling the data and transforming it into an int16 data type.  Let's use a scale factor and offset to do this and send that information along with the ZARR chunks.
- Send the data as a StreamingResponse instead of returning a full chunk of data if we need to.  We should do this if the chunks get large, and we can use a Python generator to send out individual chunks of data to the frontend.
- A recommendation is to serve compressed chunk bytes directory and avoid doing the decompression in Python.
- Can do caching for the chunks?

### Ideas for serving point data:

- Instead of serving the data using JSON, we should do some additional encoding of the data before sending it.  For example: 1) We can send the lat/lon points as unsigned int16 by adding 90 to all latitudes (so the range is now 0 - 180), and adding 180 to all longitudes (so the range is from 0 - 360).  This is much like how the binary data was processed in NMAP2.  We can also multiply each value by a certain number (100 for lat and lon, 10 for other types).  If we can also send unsigned integers, this will also increase compression.  This will help compress the data further, and we can send it by bytes.  A recommendation is:

```python
def encode_points(lat, lon, temp):
    lat_q = np.round((lat + 90) * 100).astype(np.uint16)
    lon_q = np.round((lon + 180) * 100).astype(np.uint16)
    temp_q = np.round((temp - 273.15) * 10).astype(np.int16)

    packed = np.column_stack([lat_q, lon_q, temp_q])
    return packed.astype(np.int16).tobytes()
```

```javascript
API_PATH = "/points" //not including query information
const res = await fetch(API_PATH);
const buffer = await res.arrayBuffer();

// Example of getting the header information.
const scale = res.headers.get("X-scale");
const offset = res.headers.get("X-Offset");

const data = new Int16Array(buffer);

const n = data.length / 3;

for (let i = 0; i < n; i++) {
    const lat = data[i*3 + 0] * 0.01 - 90;
    const lon = data[i*3 + 1] * 0.01 - 180;
    const temp = data[i*3 + 2] * 0.1 + 273.15;
}
```

- Send the data using a StreamingResponse to send individual chunks of the data.  


### Ideas for sending geometric data types:

- Use one binary feature protocol.  Here's a proposed structure:
```
[Header]
[Feature 1]
[Feature 2]
...
[Feature N]
```
In each feature, we have the following structure:

```
uint8 geometry_type (0 = point, 1 = line, 2 = polygon)
uint32 n_vertices
uint16 properties_length_bytes
[int16/int32 arrays for geometry]
[properties blob]
```

- Use Delta Encoded Polygons interleaved to send coordinates (need to verify this is a good technique)?  For example:

```python
lat_q = np.round((lat + 90) * 100).astype(np.int32)
lon_q = np.round((lon + 180) * 100).astype(np.int32)

dlat = np.diff(lat_q, prepend=lat_q[0])
dlon = np.diff(lon_q, prepend=lon_q[0])
```

Interleaving is: ``` [dlat0, dlon0, dlat1, dlon1] ```

Properties can be sent as JSON, and need to be kept small:

```json
{
  "type": "TOR",
  "severity": "PDS",
  "id": "WW0123",
  "issue_time": 1710000000
}
```

For a ensemble spaghetti contours, we can use a structure like this:

When a batch of data is requested (contours for a single time), we can set the header to have metadata:

```
Header:
  contour_value = 5400
  level = 500mb
  time = t
```

Each feature could look like this:

```
uint8 member_id
uint16 n_lines
For each line:
    uint16 n_verticies
    int16 dlat[n]
    int16 dlon[n]
```


