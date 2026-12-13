# Foxglove visualization

RoverAid publishes live display topics through a Foxglove WebSocket at `ws://127.0.0.1:8765` when the integrated launcher runs. Open [Foxglove Desktop](https://foxglove.dev/download), connect to that address, and import [roveraid_layout.json](roveraid_layout.json).

| View | What it shows |
| --- | --- |
| Camera | Annotated frames, tracked people and the visual approach zone |
| Map | Occupancy grid, LiDAR returns, rover pose and goal or path markers |
| Status | Control mode, sensor mode, follower state and output limits |

Use the RoverAid console for commands. The [field recording index](../field-tests/source-footage/) links operator-screen captures for review without a live connection. [Publisher source](../../laptop/navigation/foxglove_view.py)
