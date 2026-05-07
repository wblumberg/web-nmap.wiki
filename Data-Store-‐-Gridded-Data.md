On the level of the backend (data ingest layer), we need to be processing the data in a way that the API can access exactly what we need as fast as we can.

## How to store Zarr:

Since we are moving from sending grids over ProtocolBuffers to sending Zarr arrays over HTTP (which is faster, because we can take advantage of the compression used to store the data on the disk), we have to have some standard architecture:

1.) Format: Always zarr v2.
2.) Dtype: Use the smallest type that fits.
3.) Compression: Blosc + bitshuffle (different for uint vs. float).
4.) Chunk Shape: Enables a fast path to send raw bytes for each grid (1, nj, ni) or (nj, ni).

## Model Forecast Grids

Would like to process the following model data sources (at a minimum):

| Model     | Cycle Times        | Members | Application         | Range   | ∆x       |
|-----------|--------------------|---------|---------------------|---------|----------|
| ECMWF IFS | 00z, 06z, 12z, 18z | 1       | Global/Synoptic     | 15 days | ~ 9 km   |
| ECMWF ENS | 00z, 06z, 12z, 18z | 50      | Global/Synoptic     | 15 days | ~ 9 km   |
| GFS       | 00z, 06z, 12z, 18z | 1       | Global/Synoptic     | 16 days | 0.25 deg |
| GEFS      | 00z, 06z, 12z, 18z | 21      | Global/Synoptic     | 16 days | 0.25 deg |
| HREF      | 00z, 12z           | 10      | Convection Allowing | 48 hrs  | 3 km     |
| RRFS      | Hourly             | 1       | Convection Allowing | 84 hrs  | 3 km     |
| REFS      | 00z, 06z, 12z, 18z | 5       | Convection Allowing | 60 hrs  | 3 km     |

### HREF

Currently have a data processing pipeline running on MRI.  Below is the flowchart diagram for this pipeline:

```mermaid
flowchart LR

    A[Start: Define MODEL list] --> B{More MODELs?}

    B -->|Yes| C[Set MODEL]
    C --> D[Run download_hrefnssl_models.py]
    D --> E[Download member from NSSL THREDDS]

    E --> F[Run convert_hrefm2gem.sh]
    F --> G[Add member to Zarr store]

    G --> B

    B -->|No| H[All members available in<br/>data/zarr/DATETIME.href_members]

    H --> I[Run build_href.py]
    I --> J[Generate postprocessed HREF grids]

    J --> K[Output:<br/>DATETIME.href_ensemble.zarr]

    style A fill:#ADD8E6
    style K fill:#ADD8E6
```

_Scripts activated by CRON_:

`~/download_nomads_models.sh` -> `/home/gblumberg/download_hrefnssl_models.py` -> `/home/gblumberg/convert_hrefm2gem.sh`

`~/download_nssl_models.sh` -> `/home/gblumberg/Code/models4gempak/get_nssl_model.py` -> `/home/gblumberg/convert_hrefm2gem.sh`

`~/postprocess_href.sh` -> `~/Code/ModelDataStore/build_href.py` 



### GEFS 

This data pipeline has been prototyped (no contours are being created).

```mermaid
flowchart LR

    A[Query NSSL THREDDS via OpenDAP] --> B[Load Member Data]

    B --> C[Compute ensemble mean]
    B --> D[Compute spread]
    B --> E[Compute probabilities]
    B --> F[Generate contours]

    C --> L[Assemble outputs]
    D --> L
    E --> L
    F --> L

    L --> M[Write dataset<br/>YYYYMMDDCC.gefs_ensemble.zarr/]

    M --> N[grids.zarr]
    M --> O[contours.geojson or<br/> contours.pbf]
    style A fill:#ADD8E6
    style N fill:#ADD8E6
    style O fill:#ADD8E6
```

The flow chart has not been updated yet.

Currently stored on Meso under `~/scratch/nssl_gefs/process_gefs.py`.  Contours are not being created - only the zarr store.


### ECMWF Ensemble

This data pipeline has been prototyped (no contours are being created).

```mermaid
flowchart LR

    A[Query dynamical.org Zarr] --> B[Load Member Data]

    B --> C[Compute ensemble mean]
    B --> D[Compute spread]
    B --> E[Compute probabilities]
    B --> P[Cyclone tracks]
    B --> F[Generate contours]

    C --> L[Assemble outputs]
    D --> L
    E --> L
    F --> L
    P --> L

    L --> M[Write dataset<br/>YYYYMMDDCC_fhr.ecmwf_ensemble/]

    M --> N[grids.zarr]
    M --> O[contours.geojson or<br/> contours.pbf]
    M --> R[tracks.geojson]

    style A fill:#ADD8E6
    style N fill:#ADD8E6
    style O fill:#ADD8E6
    style R fill:#ADD8E6
```

The flow chart has not been updated yet.

Currently stored on Meso under `~/scratch/dynamical_ecens/process_ecens.py`.  Contours are not being created - only the zarr store.  This uses the zarr store (only 00 UTC) hosted by dynamical.org.


## Observed Grids

### MRMS

I have written a script to store MRMS GRIB2 data from the LDM.  The GRIB2 data gets piped to the script from the LDM and is saved as a Zarr store.  The directory structure of these stores are:

```
/data/
└── /store/
    └── /grid/
        └── /mrms/
            ├── /MergedBaseReflectivityQC/
            │   └── data_YYYYMMDD.HHMMSS.zarr
            ├── /RotationTrack60min/
            │   └── data_YYYYMMDD.HHMMSS.zarr
            ├── /PrecipFlag/
            │   └── data_YYYYMMDD.HHMMSS.zarr
            └── ...
```
        
The script to develop this Zarr store from GRIB2 is at `meso:/home/gblumberg/ingest/mrms/mrms_grb2zarr.py`. It requires the `mrms_catalog.csv` to interpret the GRIB2 parameter numbers.

### GOES Imagery

A complicating factor of the GOES Imagery being hosted via API to the WebNMAP frontend is that the GOES imagery has a deeper structure than other data sources:

```
├── GOES-E/
│   ├── FullDisk
│   ├── CONUS/
│   │   ├── Channel1
│   │   ├── Channel2
│   │   ├── ...
│   │   ├── Channel15
│   │   ├── Product1
│   │   ├── Product2
│   │   ├── ...
│   │   └── ProductN
│   ├── Meso1
│   └── Meso2
└── GOES-W/
    ├── FullDisk
    ├── CONUS
    ├── Meso1
    └── Meso2
```

However, while doing this I realized that GOES-E and GOES-W can be individual data sources.  The FullDisk, CONUS, Meso1, Meso2 could fall under product groups, while the individual dataProducts scripts could link to the different channels or products we want to plot.  We would just need to pass the product group to the API to retrieve the data.  This might get a little messy though.

### Hourly Mesoanalysis

```mermaid
flowchart LR
    %% Column headers as bold text
    subgraph Inputs["**Raw Inputs**"]
        style Inputs fill:#cce5ff,stroke:#333,stroke-width:1px
        RAPNative["RAP Native Grids"]
        RAPPressure["RAP Pressure Grids"]
        RAPSurface["RAP Surface Fields"]
        SurfaceObs["Current Surface Observations"]
    end

    subgraph Derived["**Derived / Processing**"]
        style Derived fill:#d4edda,stroke:#333,stroke-width:1px
        SHARPLib["SHARPLib<br>Convection Indices, CAPE, CIN"]
        OZO["OZO<br>QG Diagnostics"]
        TwoDVAR["2D-VAR Analysis"]
    end

    subgraph Output["**Final Storage**"]
        style Output fill:#ffe5b4,stroke:#333,stroke-width:1px
        Zarr["Combined Zarr Store<br>(SHARPLIB, OZO, PRES, SFC, SFCOA)"]
    end

    %% Connections from Inputs to Derived
    RAPNative --> SHARPLib
    RAPPressure --> OZO
    RAPSurface --> TwoDVAR
    SurfaceObs --> TwoDVAR

    %% Connections from Derived to Output
    SHARPLib --> Zarr
    OZO --> Zarr
    RAPPressure --> Zarr
    TwoDVAR --> Zarr
```

## Big Picture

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

Created a module to support these calculations by using Dask/Xarray: `backend/processing/ens_postprocessing.py`

Recommend contourpy for fast contouring to get spaghetti:  https://github.com/contourpy/contourpy