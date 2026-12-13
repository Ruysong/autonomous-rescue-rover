# Field results and evidence

The 10:04 film combines five field demonstrations. The links below lead to the clips, the recorded runs, and notes on what to verify in each one.

[Play the final film](https://media.githubusercontent.com/media/Ruysong/autonomous-rescue-rover/main/docs/field-tests/RoverAid_Final_Demo.mp4) · [Original recordings](source-footage/) · [Rebuild a recorded map](../FINAL_DEMO.md#rebuild-a-field-map-without-the-rover)

| Chapter in final film | Trial | Evidence and interpretation |
| --- | --- | --- |
| 00:05 | Grass slope | The operator drives uphill and downhill. [Original clips and photos](source-footage/01-grass-slope/) document manual mobility. |
| 01:01 | Elevator lobby | The console tracks pedestrians and lowers the commanded speed cap for a person in the approach zone. [Matched session and screen recording](2026-11-27/125706/) |
| 02:56 | Glass walkway | LiDAR returns mark the sides of the walkway. The follower stops at the closed door. A separate pause test starts at 04:42. [Matched session and clips](2026-11-27/131523/) |
| 05:12 | Normal L-course | The rover changes direction during autonomous search and reports a person on the right. [Map and timeline](2026-11-27/133158/) |
| 08:13 | Camera-cover L-course | The rover continues LiDAR-only mapping for 70.12 s. A person alert follows 2.58 s after visual search resumes. [Mode changes and map](2026-11-27/135144/) |

The L-course trials show supervised autonomous search in two conditions. The operator ended both with an E-stop. The remaining demonstrations show individual motion and perception capabilities in their recorded settings.

## Read the evidence

- The [session inventory](2026-11-27/sessions.csv) indexes **11** recovered sessions. The [recording manifest](2026-11-27/recording-matches.csv) lists the four video matches and the SHA-256 hashes. The other seven sessions are listed by time.
- Session folders contain the full event stream (`events.jsonl.gz`), Pi console output (`pi-console.zip`), and a saved map when available. Exported event CSVs use short labels such as `person_found`, `sensor_mode`, and `operator_stop`.
- The session inventory counts every event within a logger session, including setup and other attempts. The classroom event timelines cover the filmed autonomous interval. A track ID identifies an observation stream within a session. It can change after an occlusion.
- The [file checksums](2026-11-27/checksums.csv) identify the published files. The [compact classroom replays](2026-11-27/replays/) contain the scan history needed for the replay procedure.

[Session archive and file guide](2026-11-27/) · [System architecture](../architecture/)
