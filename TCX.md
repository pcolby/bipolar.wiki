### Extensions
This section documents known TCX extensions, which Bipolar may or may not use at some point to include additional information not specifically covered by the base TCX data format.

Extension|What's Covered|Who uses it?|Bipolar Status|Examples
---------|--------------|------------|--------------|--------
[Garmin Activity Extension v1]|Speed, run cadence, source sensor |???|Not planned|[Forerunner50FirstExample.tcx]
[Garmin Activity Extension v2]|Speed, run cadence, power, cadence sensor |[Strava] \(`runcadence` and `watts` only)|Implemented in 0.4.0|
[Garmin Course Extension v1]|Average power|???|Implemented in 0.4.0|

[Forerunner50FirstExample.tcx]: http://developer.garmin.com/schemas/tcx/v2/samples/device/forerunner/50/Forerunner50FirstExample.tcx
[Garmin Activity Extension v1]: http://www8.garmin.com/xmlschemas/ActivityExtensionv1.xsd "Garmin Activity Extension v2"
[Garmin Activity Extension v2]: http://www8.garmin.com/xmlschemas/ActivityExtensionv2.xsd "Garmin Activity Extension v2"
[Garmin Course Extension v1]: http://www8.garmin.com/xmlschemas/CourseExtensionv1.xsd "Garmin Course Extension v1"
[Strava]: http://strava.github.io/api/v3/uploads/ "Strava Uploads V3 API"