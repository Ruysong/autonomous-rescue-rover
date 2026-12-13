# Review, replay or run RoverAid

The [field evidence index](field-tests/) opens the edited film, source clips, maps and event timelines in GitHub. Use offline replay to rebuild a map from recorded scans. Live operation uses the Windows launcher and the field rover.

## Rebuild a field map without the rover

Use a source-only checkout to skip the large video downloads.

```powershell
# Windows PowerShell
$env:GIT_LFS_SKIP_SMUDGE = '1'
git clone https://github.com/Ruysong/autonomous-rescue-rover.git
Remove-Item Env:GIT_LFS_SKIP_SMUDGE
Set-Location autonomous-rescue-rover
```

```bash
# Linux or macOS
GIT_LFS_SKIP_SMUDGE=1 git clone https://github.com/Ruysong/autonomous-rescue-rover.git
cd autonomous-rescue-rover
```

From the repository root, run these commands with the Python 3.11 interpreter in a replay environment. The example uses the [camera-cover replay excerpt](field-tests/2026-11-27/replays/) and rebuilds the occupancy grid from the recorded odometry and LiDAR scans.

```bash
python -m pip install "numpy>=1.24,<3" "opencv-python-headless>=4.8,<5" "Pillow>=10"
python -c "import gzip, shutil; from pathlib import Path; out = Path('logs'); out.mkdir(exist_ok=True); shutil.copyfileobj(gzip.open('docs/field-tests/2026-11-27/replays/classroom-lidar-blackout.jsonl.gz', 'rb'), (out / 'camera-cover.jsonl').open('wb'))"
python -m laptop.navigation.run_explore --replay logs/camera-cover.jsonl --no-view --no-match
```

Open `logs/camera-cover_replay_odom.png`. The companion `.npz` file contains the numeric grid. Drop `--no-match` to replay with scan matching and generate `camera-cover_replay_match.png`. Scan matching takes longer and uses the same recorded input. Compare the two replays with the [saved field map](field-tests/2026-11-27/135144/map.png). Replay uses recorded scans and poses and runs without a network connection to the rover or any model weights.

## Build the Raspberry Pi controller

On Linux or the Pi, install CMake, a C++17 compiler and nlohmann/json. The example uses Debian-family package names.

```bash
sudo apt install cmake g++ nlohmann-json3-dev
cmake -S robot -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel 2
ctest --test-dir build --output-on-failure
```

Build the laptop and Pi from the same repository revision so both sides support the same protocol and protection extension. The field rover uses the [Pico 2 USB connection](HARDWARE_INTERFACE.md). [Automated tests](../tests/)

## Set up the live demonstration

Use Windows PowerShell, Python 3.11 and the standard OpenCV build with window support. Create a separate environment for live display if you used the headless OpenCV package for replay. Point `-AIAssets` to the path described in [Mission AI](MISSION_AI.md#local-inference-assets).

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r laptop/requirements.txt
$assets = 'C:\path\to\roveraid-assets'
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\start_final_demo.ps1 -Check -AIAssets $assets
```

The check validates the Python imports and model files without connecting to the Pi. Use the same script for the next two modes.

| Mode | How to launch |
| --- | --- |
| Laptop rehearsal | Add `-LaptopOnly -PersonSource <video-file>` in place of `-Check`. The console can process a recording without sending motion requests. |
| Live on the field rover | Add `-Live -Rover rover@<host> -RemoteDir <pi-checkout>` in place of `-Check`. Use a configured SSH key and a Pi checkout with `build/rover_controller`. |
| Optional executable | Run [build_final_demo.ps1](../scripts/build_final_demo.ps1) and launch `RoverAid Demo.exe` from the checkout with the same flags. |

In live mode, the launcher uses the preinstalled camera service on the field Pi. Pass `-PersonSource <mjpeg-url>` to use an existing reachable stream. The integrated program displays the [operator console](../laptop/navigation/dashboard.py) and publishes visualization topics to [Foxglove](foxglove/).

## Operate the rover

Use the RoverAid console for control. Connect an XInput gamepad for manual driving.

| Action | Input |
| --- | --- |
| Select manual mode | **Manual** or **M**. Hold **LB** and use the left stick. Release **LB** to stop manual drive. |
| Start or pause autonomous search | **Start auto** starts a search. **Pause** cancels the active path. **Space** toggles between the two. |
| Latch an emergency stop | **E-STOP**, **E**, or gamepad **Back**. Check the local status before selecting a mode again. |
| Exit | **Q**. |

The console shows the candidate selected by Qwen, a short reason, the current sensor mode and any person alert. A camera-cover trial should show `CHECK_LIGHTING → AI_REVIEW → LIDAR_ONLY`. Recovered frames and fresh detection results restore `VISION_SEARCH`. See [the logged transition](field-tests/2026-11-27/135144/).

New event streams, person snapshots and Pi output go to the ignored `logs/` directory. [Manual controls](TELEOP.md) · [Navigation and calibration](AUTONOMY.md)
