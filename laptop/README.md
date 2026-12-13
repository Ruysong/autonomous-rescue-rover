# Laptop application

The Python application runs the operator console, camera tracking, occupancy mapping, and mission planning. Run it from the repository root. [Replay and live setup](../docs/FINAL_DEMO.md)

| Area | What to read |
| --- | --- |
| Runtime | [navigation/run_explore.py](navigation/run_explore.py) connects the console, planner, command channels and offline replay. |
| Perception | [perception/person_detector.py](perception/person_detector.py) runs the detector and tracker. [mission/person_alert.py](mission/person_alert.py) confirms reportable tracks. |
| Mapping | [navigation/slam.py](navigation/slam.py) aligns scans to the grid. [navigation/planner.py](navigation/planner.py) finds reachable frontier paths. |
| Mission | [mission/ai_selector.py](mission/ai_selector.py) checks model proposals. [mission/sensor_policy.py](mission/sensor_policy.py) handles lighting changes. |
| Operator interface | [navigation/dashboard.py](navigation/dashboard.py) displays status and controls. [navigation/foxglove_view.py](navigation/foxglove_view.py) publishes visualization topics. |
| Communications | [communication/manager.py](communication/manager.py) manages command and telemetry sockets. |

[System architecture](../docs/architecture/) · [AI assets and policy](../docs/MISSION_AI.md) · [Python dependencies](requirements.txt)
