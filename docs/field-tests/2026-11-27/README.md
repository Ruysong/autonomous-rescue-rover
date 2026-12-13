# November 27 session archive

Session IDs are logger start times in Korea Standard Time (UTC+9). The [field results index](../) maps the recorded runs to the final film. The manual grass-slope sequence is documented by its [source footage](../source-footage/01-grass-slope/).

| File | How to read it |
| --- | --- |
| [Session inventory](sessions.csv) | One row per full logger session. Counts include recorded setup and subsequent attempts around the film. |
| [Recording manifest](recording-matches.csv) | Film chapter, session, original screen-recording time and matching video hash. |
| `events.jsonl.gz` | Compressed raw JSON records. Each line holds one timestamped event or message. |
| `events.csv` | A short classroom event timeline using elapsed seconds from autonomous arming. |
| `map.png` / `map.npz` | Viewed occupancy grid and its numeric data. The saved map can include scans recorded after the filmed interval. |
| `pi-console.zip` | Pi-side console and SSH diagnostics. An empty channel produced no captured text. |
| [File checksums](checksums.csv) | Hashes for the published files and for decompressed content where provided. |

[Elevator lobby](125706/) · [Glass walkway](131523/) · [Normal L-course](133158/) · [Camera-cover L-course](135144/) · [Compact classroom replays](replays/)
