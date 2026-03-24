To update the data transfer protocol, we need to do two things:

1.) Update the routers in backend/api/routers/ for FastAPI to use the new protocol (these will update the responses).

2.) Update frontend/src/services/api/dataClient.js in the frontend to decode the data types from the API responses.

dataClient.js has the following functions currently implemented:

```javascript
export async function fetchAnalysisFields(sourceId, variables, key, opts = {});
export async function fetchForecastFields(sourceId, variables, cycle, fhr, opts = {});
export async function fetchSurfaceObs(key, opts = {});
export async function fetchLightning(key, opts = {});
export async function fetchGeometries(sourceId, key);
export async function fetchLSRs(key, opts = {});
```

We need to generalize these to include geometries, images, and points.  By decoding the headers from each of these responses, we will know what to do with the data.  The directory services/decoders and services/api will be useful here.

Suggestions: Use Google's ProtocolBuffer to transmit the data we want to send.  Seems pretty straightforward to implement.