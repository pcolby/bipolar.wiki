_coming soon..._

## Activities
Presumably this is the activity-tracker data (ie from accelerometers).

## Training Sessions
This table is just a summary.  See sub-sections for more detail (where known).

URL|Data|Notes
---|----|-----
`/v2/users/<uid>/training-sessions/create`| Unknown. Probably some basic session properties such as datetime. | Presumably creates a new training session. |
`/v2/users/<uid>/training-sessions/<tid>/exercises/create`| Unknown. | Presumably adds an exercise (such as running, riding or swimming) to this training session. |
`/v2/users/<uid>/training-sessions/<tid>/exercises/<eid>/samples`| Unknown. |
`/v2/users/<uid>/training-sessions/<tid>/exercises/<eid>/statistics`| Unknown. |
`/v2/users/<uid>/training-sessions/<tid>/exercises/<eid>/route`| GPS data? | Presumably GPS waypoints. |
`/v2/users/<uid>/training-sessions/<tid>/exercises/<eid>/zones`| Unknown. | Presumably time spent in user-selected HR zones? |
`/v2/users/<uid>/training-sessions/<tid>/exercises/<eid>/rrsamples`| Unknown. | Presumably heart rate variability (aka "RR variability") data.
`/v2/users/<uid>/training-sessions/<tid>/exercises/<eid>/laps`| Unknown. | Presumably manual lap data.
`/v2/users/<uid>/training-sessions/<tid>/exercises/<eid>/autolaps`| Unknown. | Presumably automatic lap data.

This is all I've seen so far, but I don't have, for example, foot-pod and bike sensors.

### Routes
Tip: `cat training-sessions-route-file | gunzip | protoc --decode_raw`

### RR Samples

_etc._