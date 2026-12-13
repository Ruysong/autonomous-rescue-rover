# Mission AI and sensing policy

## Local inference assets

The Windows launcher uses YOLO Pose for person observations and Qwen3-VL-2B-Instruct through llama.cpp for mission decisions. Keep the two GGUF files, YOLO weights and llama.cpp runtime under the same asset directory.

```text
models/
  yolo26n-pose.pt
  Qwen3VL-2B-Instruct-Q4_K_M.gguf
  mmproj-Qwen3VL-2B-Instruct-Q8_0.gguf
runtime/llama/
  llama-server.exe
  <runtime DLLs from the same Windows release>
```

[YOLO Pose weights](https://docs.ultralytics.com/tasks/pose) · [Qwen model and projector files](https://huggingface.co/Qwen/Qwen3-VL-2B-Instruct-GGUF/tree/main) · [llama.cpp releases](https://github.com/ggml-org/llama.cpp/releases)

Set `ROVER_AI_ASSETS` or pass `-AIAssets` to the [launcher check](FINAL_DEMO.md#set-up-the-live-demonstration). The Python entry point also accepts `--ai-endpoint` for a local server exposing the model alias `local-qwen3-vl-2b` and structured output.

## Select a goal

The planner supplies reachable frontier candidates with IDs, coordinates and travel costs. Qwen receives these candidates together with recent person observations and mission history as structured metadata. It returns a proposed goal ID and reason. The laptop checks that the stored location still corresponds to a reachable frontier before sending the resulting path.

YOLO Pose estimates human keypoints. ByteTrack associates detections across frames, and the alert logic confirms a track before reporting it. The reported image side is relative to the camera view. A person alert stores the rover pose at the observation time. Track IDs are session-local, and an occluded person can receive a new ID. Posture is a candidate label derived from the visible keypoints.

[Goal selection](../laptop/mission/ai_selector.py) · [Track alerts](../laptop/mission/person_alert.py) · [Candidate generation](../laptop/navigation/planner.py)

## Change sensing mode

| Input | Runtime response |
| --- | --- |
| Fresh frames with sustained low light and fresh LiDAR | Hold during review. An approved, current Qwen reply allows speed-capped LiDAR-only exploration. |
| Lighting restores and detection is fresh | Return to vision search and person reporting. |
| Camera stream goes stale or stops | Pause while waiting for fresh vision. Persistent loss latches a hold for operator review. |
| Person track persists in the approach zone | Lower the commanded speed cap or hold motion according to the visual protection policy. |

The Pi enforces local motion limits during each mode. [Sensing policy](../laptop/mission/sensor_policy.py) · [Visual protection](../laptop/mission/visual_guard.py) · [Recorded camera-cover results](field-tests/2026-11-27/135144/)
