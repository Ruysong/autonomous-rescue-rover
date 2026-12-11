# Field demonstrations

[Play the final film](https://media.githubusercontent.com/media/Ruysong/autonomous-rescue-rover/main/docs/field-tests/RoverAid_Final_Demo.mp4) · [Open the video file](RoverAid_Final_Demo.mp4) · [Original camera and operator-screen recordings](https://github.com/Ruysong/autonomous-rescue-rover/tree/8d2806e032298210c5dfaf1f5e097ab835ffbe60/docs/demo-evidence/final-presentation)

[Classroom rover photograph](rover-in-classroom.jpg)

The chapter times below refer to the 10:04 edited film. Session IDs refer to the logger start in Korea Standard Time (UTC+9). A single logger session can include setup, other attempts, and time after a filmed segment.

| Film chapter | Evidence and interpretation |
| --- | --- |
| 1 · Grass slope, 00:05 | The exterior clips show manual ascent and descent. The material available to the team has no matched sensor log for this sequence. Slope angle and maximum grade were not measured. |
| 2 · Elevator lobby, 01:01 | [12:57:06 session](2026-11-27/125706/). The 12:58:28 console recording overlaps this session. Track labels are local to the tracker. The filmed slowdown, a later link timeout and the operator stop are separate events. |
| 3 · Glass walkway, 02:56 | [13:15:23 session](2026-11-27/131523/), matched to the 13:17:24 screen recording. Side-wall returns during travel, a blocked path at the door and a separate pedestrian pause/resume test (04:42 in the film) answer different questions. |
| 4 · Normal L-course, 05:12 | [Full session](2026-11-27/133158/) · [filmed event timeline](2026-11-27/133158/events.csv). Six accepted goals, an alert on the right and a subsequent operator E-stop. |
| 5 · Camera-cover L-course, 08:13 | [Full session](2026-11-27/135144/) · [filmed event timeline](2026-11-27/135144/events.csv). Five goal selections during 70.12 s of LiDAR-only search. A person alert followed 2.58 s after vision returned. |

## What the archive contains

- [Session inventory](2026-11-27/sessions.csv) lists all 11 recovered November 27 sessions, including setup and restarts. The four matched recordings have [SHA-256 matches against the timestamped console videos](2026-11-27/recording-matches.csv). The seven additional sessions are indexed by time because their film chapters could not be established.
- Each folder contains the full event stream as `events.jsonl.gz` and the four Pi console channels in `pi-console.zip`. Where saved, `map.png` is the viewable occupancy grid and `map.npz` contains numeric map data. An empty console file means the channel wrote no text. Private network addresses and home-directory account names in console text are masked.
- The JSONL contains time-stamped messages, including any recorded scans, telemetry, commands and person alerts. Counts in the inventory cover **whole sessions**. The classroom CSV timelines use the filmed autonomous intervals. A track ID or a count of alerts does not give a unique-person count. Person-alert photographs remain in the team’s local archive. The event streams retain their track IDs, bearings as image-side labels, and model scores.
- [Checksums](2026-11-27/checksums.csv) identify the compressed files, original JSONL contents, maps and CSV exports. The original [classroom evidence branch](https://github.com/Ruysong/autonomous-rescue-rover/tree/c8d9c94320061b41e22f8b214cf96615c2ae64a7/docs/demo-evidence/2026-11-27) also has compact replays of the two filmed intervals.

To read a session, decompress its event file with a gzip-capable tool. For map replay, use the [final software revision](https://github.com/Ruysong/autonomous-rescue-rover/tree/field-demo-2026-11-27) and pass the decompressed file path to `python -m laptop.navigation.run_explore --replay <events.jsonl> --no-view`. Replay uses the recorded data and runs without a rover.
