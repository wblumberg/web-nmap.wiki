# Data Storage - TimescaleDB

Tests show that the TimescaleDB is a really efficient method of storing and retrieving point data.  The retrieval and storage is fast.  Currently, I am trying to set up an ingest to insert multiple point data types into the system.

Main idea of this endpoint is to access point data and serve it to the frontend.  Some primary capabilities this endpoint should have:

1. Binning observations by a window (+/- 1 hour from observation time.)
2. Using only the latest observation for a single site.
3. Using only the observation for a single site that has the most data.
4. The ability to compute the age of an observation (e.g., lightning strike age) relative to a given timestamp.

```mermaid
flowchart LR
    subgraph Data Sources
        AirNow["AirNow API"]
        LSRs["Local Storm Reports (LSRs)"]
        SynopticAPI["Synoptic API"]
        ShipObs["Ship Obs."]
        METARs["METARs"]
        NEXRADVAD["NEXRAD VAD Winds"]
        Lightning["LDM Lightning Strikes"]
        Recon["Recon. Observations"]
        Scatt["KNMI Scatterometer Data"]
    end

    subgraph Database["Centralized TimescaleDB"]
        SurfaceObs["MESONET"]
        StormReports["LSR"]
        ShipData["SHIP"]
        METARTable["METAR"]
        RadarVAD["VADWINDS"]
        LightningTable["LIGHTNING"]
        ReconTable["RECON"]
        AirNowTable["AIRNOW"]
        ScatTable["SCAT"]
    end 

    %% Connect data sources to tables
    AirNow --> AirNowTable
    LSRs --> StormReports
    SynopticAPI --> SurfaceObs
    ShipObs --> ShipData
    METARs --> METARTable
    NEXRADVAD --> RadarVAD
    Lightning --> LightningTable
    Recon --> ReconTable
    Scatt --> ScatTable

    %% All tables are inside one database
    Database --> SurfaceObs
    Database --> StormReports
    Database --> ShipData
    Database --> METARTable
    Database --> RadarVAD
    Database --> LightningTable
    Database --> ReconTable
    Database --> AirNowTable
    Database --> ScatTable
```

## Air Now Stations

Ingest the AirNow data into my SQL Database.

Use the command: `python -m backend.api.ingest.airnow_ingest --hours 3 --verbose`

## Local Storm Reports

Ingest the Local Storm Reports into my SQL Database.

Use the command: `python -m backend.api.ingest.lsr_ingest`

## Mesonet Observations

Ingest the Synoptic API observations into the SQL Database.

Use the command: `python -m backend.api.synoptic_ingest` (not tested extensively yet).

## Aircraft Recon Observations

Not yet implemented, but should do this over the summer once tropical stuff starts showing up.

## NEXRAD VAD Winds

Not yet implemented.

## Aircraft Observations

(from GEMPAK acf)  Not yet implemented.

## Ship Observations

Not yet implemented.

## SAO Observations

Not yet implemented.

# How data is sent:

Data is sent using a customized ProtocolBuffer format.  
