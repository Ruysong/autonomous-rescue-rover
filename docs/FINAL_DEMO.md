# Run or replay RoverAid

## Review the field trials

Start with the [10-minute film and field index](field-tests/). The two L-course sessions include saved occupancy maps, command and telemetry records, and a short event timeline. The [November 27 software snapshot](https://github.com/Ruysong/autonomous-rescue-rover/tree/field-demo-2026-11-27) pins the field-test reference.

Use a Git LFS pointer-only checkout for source review and replay. Fetch the video paths separately if a local copy of the footage is needed.

### Rebuild a field map without the rover

Install NumPy and OpenCV in a Python 3.11 environment. From the repository root, extract the selected session into the ignored `logs/` directory and replay it.

```bash
python -m pip install "numpy>=1.24,<3" "opencv-python>=4.8,<5"
python -c "import gzip, shutil; from pathlib import Path; Path('logs').mkdir(exist_ok=True); shutil.copyfileobj(gzip.open('docs/field-tests/2026-11-27/133158/events.jsonl.gz', 'rb'), open('logs/normal-course.jsonl', 'wb'))"
python -m laptop.navigation.run_explore --replay logs/normal-course.jsonl --no-view
```

The replay writes `normal-course_replay_match.png` and `normal-course_replay_match.npz` alongside the log. Use session `135144` for the camera-cover trial. Append `--no-match` to compare with odometry-only mapping.

## Set up the live demonstration

Build the controller from the same repository revision on the Pi. The final rig uses the [Pico 2 USB connection](HARDWARE_INTERFACE.md). Install CMake, a C++17 compiler, and `nlohmann-json3-dev` on Linux.

```bash
cmake -S robot -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
ctest --test-dir build --output-on-failure
```

On Windows, install the Python dependencies. Set `ROVER_AI_ASSETS` to the directory described in [Mission AI](MISSION_AI.md). The launcher checks the files before running.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r laptop/requirements.txt
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\build_final_demo.ps1
& '.\RoverAid Demo.exe' -Check
```

Run the launcher from this checkout. For a laptop-only rehearsal, pass `-LaptopOnly -PersonSource <video-file>`. For live operation, supply the Pi SSH target with `-Rover rover@<host>` and the checkout with `-RemoteDir`. Provide an existing MJPEG stream with `-PersonSource`, or use the field rover's preinstalled camera service.

The launcher starts the console, the local AI server and the Foxglove bridge. Connect [Foxglove Desktop](https://foxglove.dev/download) to `ws://127.0.0.1:8765` and import [the RoverAid layout](foxglove/roveraid_layout.json) on first use. The RoverAid console handles commands. Foxglove displays camera, map, LiDAR, and status topics.

## Operating sequence

| Action | Input |
| --- | --- |
| Select manual mode | **Manual** or **M**. Hold **LB** and use the left stick. Releasing **LB** stops manual drive. |
| Start a search | **Start auto** or **Space**. The console displays the selected frontier and model reason. |
| Pause the search | **Pause** cancels the active path. |
| Latch an emergency stop | **E-stop**, **E**, or gamepad **Back**. Review the state before re-arming. |
| Exit | **Q**. |

To review the camera-cover sequence, watch for `CHECK_LIGHTING → AI_REVIEW → LIDAR_ONLY`. Fresh dark frames and fresh scans are required. After light returns and detection recovers, the console returns to `VISION_SEARCH`. A stale video stream takes the pause or hold path. Local motion checks stay active during both sequences.

Event streams, person snapshots, and Pi output go to the ignored `logs/` directory. [Navigation](AUTONOMY.md) and [manual control](TELEOP.md) describe the relevant state and test commands.
