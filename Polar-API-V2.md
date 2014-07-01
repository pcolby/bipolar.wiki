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
Tip: `cat training-sessions-route-file | gunzip | protoc --decode_raw` (decode binary protobuf message)

Tip: ``echo -e `echo '\200}...\001' | sed -e 's/\\\/\\\0/g'` | hexdump -C`` (convert escaped binary `protoc` strings into raw binary bytes)

It appears that a number of the fields that repeat, are 15-samples per fields, repeated as many times as necessary to make 15 * n = total duration in seconds (the last field may be less than 15 samples).  Hence, they look to be per-second measures (might change if the sample rate is adjusted on the watch itself).

Field Tag|Field Name|Field Type|Example / Notes
---------|----------|----------|---------------
1 | ??? | Embedded protobuf message encoded as a binary string | Both tags and values look to be serialy increasing. Values start around 0, increase by 2000 each time, and end at around the total duration in milliseconds, so probably something specifying the time offsets of the other samples. Not sure what the tags relate to though.
1:71375 | Duration? | Number | Slightly less (2 seconds) than total duration in milliseconds.
1:71625 | Duration? | Number | Total duration in milliseconds.
2 | ??? | Embedded protobuf message encoded as a binary string? | Could be GPS points, altitude, etc?
3 | ??? | Binary string | Could be GPS points, altitude, etc?  Does not appear to be embedded protobuf.
4 | ??? | 15-byte binary string | Typically 80 to 95?  Tends not to jump around much.  Goes up, and down. Might be altitude, or temperature?
5 | ??? | 15-byte binary string | Typically 8 to 9. Possibly the number of satellites contributing to the current GPS fix?
9 | UTC Timestamp | `PbSystemDateTime` | See embedded fields.
9:1 | `date` | `PbDate` | See embedded fields.
9:1:1 | `year` | `uint32` | `2014`
9:1:2 | `month` | `uint32` | `6`
9:1:3 | `day` | `uint32` | `23`
9:2 | `time` | `PbTime` | See embedded fields.
9:2:1 | `hour` | `uint32` | `21`
9:2:2 | `minute` | `uint32` | `6`
9:2:3 | `seconds` | `uint32` | `14`
9:2:4 | `millis` | `uint32` | `0`
9:3 | `trusted` | `bool` | Always `1` for V800?

### RR Samples

Field Tag|Field Name|Field Type|Example / Notes
---------|----------|----------|---------------
1 | ??? | Binary string | Looks like the only protobuf field used for rrsamples.