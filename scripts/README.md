# Launch and diagnostics

| Task | Entry point |
| --- | --- |
| Start the field application or rehearse from a video | [start_final_demo.ps1](start_final_demo.ps1). See [setup and launch modes](../docs/FINAL_DEMO.md#set-up-the-live-demonstration). |
| Build the optional Windows launcher | [build_final_demo.ps1](build_final_demo.ps1) compiles [RoverAidDemo.cs](RoverAidDemo.cs). |
| Inspect the local model workflow | [check_mission_ai.py](check_mission_ai.py) and [check_explorer_ai.py](check_explorer_ai.py) exercise AI decision paths with the configured model assets. |

For offline map replay, run the [Python entry point](../laptop/navigation/run_explore.py) using the [recorded-session procedure](../docs/FINAL_DEMO.md#rebuild-a-field-map-without-the-rover).
