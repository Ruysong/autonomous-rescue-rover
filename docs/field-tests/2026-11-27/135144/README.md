# Camera-cover L-course

**Final film at 08:13.** Covering the live camera simulates a darkened view. The console pauses during review, switches to LiDAR-only mapping after approval, and resumes person reporting when vision returns.

| Event | Elapsed time after arming |
| --- | --- |
| Low-light review requested with a fresh LiDAR scan | 10.81 s |
| LiDAR-only exploration began | 11.53 s |
| Visual search resumed | 81.65 s |
| Person alert, track 1 on the right | 84.23 s |
| Operator E-stop | 114.46 s |

The rover accepted five goals during **70.12 s** in LiDAR-only mode. The person alert followed **2.58 s** after visual search resumed. The recorded cap was **0.10 m/s** during that interval. The command cap and wheel duty are controller values. The [event timeline](events.csv) is the reference for these measurements.

[Operator screen recording](../../source-footage/05-camera-cover-l-course/operator-screen.mp4) · [Saved occupancy map](map.png) · [Full event log](events.jsonl.gz) · [Pi console logs](pi-console.zip)

## Detailed exports

- [Annotated timeline](annotated-timeline.csv) relates video time to event type and the corresponding JSONL line. Offsets are relative to the start of the operator screen recording. Negative offsets are events before recording began.
- [Detection observations](detections.csv) list track IDs, image side, confidence and posture candidates. The `local_photo_basename` column identifies snapshots in the private field archive.
- [Telemetry export](telemetry.csv) includes command caps, wheel duty, encoder counts, odometry and map poses, and follower state. Metres and radians are indicated in the column names.

[Field results](../../) · [Replay the recorded scans](../../../FINAL_DEMO.md#rebuild-a-field-map-without-the-rover)
