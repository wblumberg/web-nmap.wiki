Tests show that the TimescaleDB is a really efficient method of storing and retrieving point data.  The retrieval and storage is fast.  Currently, I am trying to set up an ingest to insert multiple point data types into the system.

Main idea of this endpoint is to access point data and serve it to the frontend.  Some primary capabilities this endpoint should have:

1. Binning observations by a window (+/- 1 hour from observation time.)
2. Using only the latest observation for a single site.
3. Using only the observation for a single site that has the most data.
4. The ability to compute the age of an observation (e.g., lightning strike age) relative to a given timestamp.

## Air Now Stations

Ingest the AirNow data into my SQL Database.

Use the command: `python -m backend.api.ingest.airnow_ingest --hours 3 --verbose`

## Local Storm Reports

Ingest the Local Storm Reports into my SQL Database.

Use the command: `python -m backend.api.ingest.lsr_ingest`

## Synoptic API Observations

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


