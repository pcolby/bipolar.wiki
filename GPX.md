### Extensions
This section documents known GPX extensions, which Bipolar may or may not use at some point to include additional information not specifically covered by the base GPX data format.

Extension|What's Covered|Who uses it?|Bipolar Status|Examples
---------|--------------|------------|--------------|--------
[Cluetrust GPX Extension]|Heart rate, cadence, temperature, distance, sensor, run summary, lap |[Strava]|Will implement|
[Garmin Acceleration Extension v1]|Horizontal, vertical and depth acceleration |???|Will implement horizontal acceleration.|
[Garmin GPX Extension v3]|Proximity, temperature, depth, display mode, address information|???|Will implement a subset|
[Garmin TrackPoint Extension v1]|Temperature, depth, heartrate, cadence |[Strava]|Will implement|
[Strava] General GPX Extension|Cadence, distance, heartrate, power|[Strava]|Will implement if it doesn't break the GPX schema|

[Cluetrust GPX Extension]: http://www.cluetrust.com/Schemas/gpxdata10.xsd "ClueTrust GPX Extension"
[Garmin Acceleration Extension v1]: http://www8.garmin.com/xmlschemas/AccelerationExtensionv1.xsd "Garmin Acceleration Extension v1"
[Garmin GPX Extension v3]: http://www8.garmin.com/xmlschemas/GpxExtensionsv3.xsd "Garmin GPX Extension v3"
[Garmin TrackPoint Extension v1]: http://www8.garmin.com/xmlschemas/TrackPointExtensionv1.xsd "Garmin TrackPoint Extension v1"
[Strava]: http://strava.github.io/api/v3/uploads/ "Strava Uploads V3 API"
