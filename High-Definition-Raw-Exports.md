The high definition raw exports contain only `telemetry` records. These records are exported `BEFORE` they are processed by the Key Telematics platform, and therefore do not contain supplementary information like `geocoding`, `road speed`, `asset state` or `zone information`. 

The format is the same as the `v1` telemetry record, but does not contain the following fields:

- assetId, assetName and assetTag
- active -- while this flag may be present, it will likely always be false and cannot be used to determine if the ignition is on
- location.gc, location.address & spd -- raw records are not reverse geocoded
- zones, zonesInRange and routes -- no GIS lookups are performed on the raw data
- state -- no asset state calculations are done on raw data
