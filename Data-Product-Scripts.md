## An NMAP2 Restore-file type Framework

This program is inspired by the NMAP2 framework, and we're needing to incorporate a method to generate maps similar to NMAP's Restore script framework.  I never really liked the name restore file - it doesn't communicate exactly what we're looking at.  Regardless, I have an idea for how to handle this.

We'll use the APGL framework to do all the plotting of data and stay away from the maplibre-gl instance in the program.  This way we can keep things encapsulated.

**NOTE: Perhaps we can construct the RawScalarField, RawVectorField, etc. when that data gets received by the frontend and use APGL's computation operands to implement a scale factor and offset that is delivered by the backend with each grid.  Would simplify the data product scripts.**

## New Framework - Product Library Scripts

An analog to the restore scripts will be product library scripts.  These scripts hold a dictionary that contains all of the products you can create (usually sorted by the product type in each script).

Product library scripts will be kept in the domain/dataProducts directory.  *.js files are kept in this directory - productIndex.js will import all of the product library scripts and must be modified if we add a new fire containing a new set of products to be displayed (e.g., fire.js).

```
frontend/
├── src
│   ├── domain
│   │   ├── dataProducts
│   │   │   ├── basic.js
│   │   │   ├── composite.js
│   │   │   ├── fire.js
│   │   │   ├── instability.js
│   │   │   ├── lift.js
│   │   │   ├── misc.js
│   │   │   ├── moisture.js
│   │   │   ├── overlays.js
│   │   │   ├── point.js
│   │   │   ├── precipitation.js
│   │   │   ├── productIndex.js
│   │   │   ├── raster.js
│   │   │   ├── README.md
│   │   │   ├── shear.js
│   │   │   └── winter.js
│   │   ├── gridFactory.js

```

## Developing a Product Library Script

A product library script contains a dictionary that is exported by default.  This dictionary contains entries following this structure:

```javascript
'product_key_name': {
   label: 'Example Product Name',
   group: 'group_name',
   available_for: ['API_SOURCE_ID_1', 'API_SOURCE_ID_2', ... 'API_SOURCE_ID_N'],
   data_keys: ['variable_name1', 'variable_name2', 'variable_name3'],
   make_layers(data, grid) {
       ... APGL code to generate plot layers, colorbars, contour labels, data sampler ...

       return layers, colorbars, sampler
   }
```

The required entries are a `label` for the product, a `group` the product will fall under, the source_ids the product is `available for`, the `variable names` we need from the API to make the product, and a `make_layers()` function that makes all map layers using APGL for that product.

## Example Product Library Entry

```javascript

import COLORMAPS from '../../config/colormaps.js';

export default {

    'sfc_temp_fill': {
        label: '2m Temperature (Filled)',
        group: 'basic',
        available_for: ['GFS', 'NAM', 'HRRR', 'RAP', 'ECMWF_HR'],
        data_keys: ['temperature_2m'],
        make_layers(data, grid) {
            const tempF = data.temperature_2m.map(v => (v - 273.15) * 9/5 + 32);
            const field = new apgl.RawScalarField(grid, tempF);
            const fill  = new apgl.ContourFill(field, { cmap: COLORMAPS['pw_t2m'] }); 
            const cntr  = new apgl.Contour(field, { levels: [32], line_width: 3, color: '#ffffff' }); 
            const svg   = apgl.makeColorBar(COLORMAPS['pw_t2m'], {
                label: '2m Temperature (°F)',
                orientation: 'horizontal', tick_direction: 'bottom',
                fontface: 'Trebuchet MS',
                ticks: [-40, -20, 0, 20, 40, 60, 80, 100, 120],
            }); 
            return {
                layers: [
                    new apgl.PlotLayer('t2m_fill', fill),
                    new apgl.PlotLayer('t2m_32f',  cntr),
                ],  
                colorbar: [svg],
                sampler: (lon, lat) => ({ temperature_2m: field.sampleField(lon, lat) }), 
            };  
        },  
    },  

```