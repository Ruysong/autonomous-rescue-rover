# Mission AI and sensing policy

## Local inference assets

The Windows launcher uses YOLO Pose for person observations and Qwen3-VL-2B-Instruct via llama.cpp for mission decisions. Set `ROVER_AI_ASSETS` to a directory with this layout.

```text
models/
  yolo26n-pose.pt
  Qwen3VL-2B-Instruct-Q4_K_M.gguf
  mmproj-Qwen3VL-2B-Instruct-Q8_0.gguf
runtime/llama/
  llama-server.exe
```

[Ultralytics Pose weights](https://docs.ultralytics.com/tasks/pose/) · [Qwen GGUF assets](https://huggingface.co/Qwen/Qwen3-VL-2B-Instruct-GGUF) · [llama.cpp releases](https://github.com/ggml-org/llama.cpp/releases)

The runtime can also use a compatible local endpoint supplied with `--ai-endpoint`. It expects the model alias `local-qwen3-vl-2b` and structured output support. Run the [integrated demo check](FINAL_DEMO.md#set-up-the-live-demonstration) to validate the launcher environment.

## Select a goal

The planner proposes reachable frontiers with IDs, coordinates, travel costs, and coverage estimates. It adds recent person observations, such as track ID, confidence and image side, along with mission context. The model returns a proposed goal ID and a short reason. The laptop checks the reply against the active mission and confirms the stored location still corresponds to a reachable frontier. The resulting path is sent to the Pi.

A camera observation describes a view from the rover at the recorded pose. Track labels persist across adjacent detections, and a new label may follow occlusion. The console reports posture candidates when keypoints support them.

[Goal selection](../laptop/mission/ai_selector.py) · [Track alerts](../laptop/mission/person_alert.py) · [Candidate generation](../laptop/navigation/planner.py)

## Change sensing mode

Fresh frames below the lighting threshold trigger a short hold. If darkness persists and LiDAR remains fresh, the policy asks Qwen whether to continue mapping. An approved, current reply enables capped LiDAR-only exploration. Recovered lighting and fresh detection results restore visual search.

When camera frames arrive late or stop, the system waits for fresh vision. A persistent loss latches a hold for operator review. While vision is usable, the camera policy can also lower the speed cap or hold motion when a track persistently occupies the approach zone. The Pi enforces its local limits independently of the model response.

[Sensing policy](../laptop/mission/sensor_policy.py) · [Visual protection](../laptop/mission/visual_guard.py) · [Recorded mode changes](field-tests/2026-11-27/135144/events.csv)
