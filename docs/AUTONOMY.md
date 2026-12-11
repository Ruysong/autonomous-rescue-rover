# Autonomous navigation

1. The Pi sends each RPLIDAR C1 scan and its odometry pose. Wheel odometry integrates the mean distance of the two encoded middle wheels, using BNO055 yaw when available and wheel differences otherwise.
2. The laptop aligns the scan to a 5 cm occupancy grid. The planner inflates occupied cells and uses Dijkstra to find reachable boundaries between free and unknown space.
3. The selector chooses a frontier ID. The laptop sends map-frame waypoints and the map-from-odometry correction.
4. The Pi runs Pure Pursuit from the corrected pose. It checks LiDAR clearance and scan freshness before passing motion through the command gate. The Pico handles wheel duty and steering.

| Component | Source |
| --- | --- |
| Grid and scan matching | [slam.py](../laptop/navigation/slam.py) |
| Frontier candidates and paths | [planner.py](../laptop/navigation/planner.py) and [explorer.py](../laptop/navigation/explorer.py) |
| Wheel odometry and path following | [Odometry.cpp](../robot/src/navigation/Odometry.cpp) and [PathFollower.cpp](../robot/src/navigation/PathFollower.cpp) |
| Dimensions, sensor offsets, and clearances | [rover.json](../robot/config/rover.json) |

## Coordinates and calibration

The rover frame has its origin at the middle axle, with x forward, y left, and positive yaw counterclockwise. The Pi starts an odometry frame at startup. The laptop estimates the transform from that frame into its map as scans arrive.

The reference configuration starts with 875 encoder counts per metre. Calculate the actual scale by counting ticks over a measured straight path, then check both count signs. Check LiDAR orientation with a fixed target in front of the chassis and IMU yaw with a measured turn. The paths and person alerts in the field archive use the available onboard pose estimate.

## Field limits

The scan plane sits about 73 cm above the floor. Obstacles below that height can escape a scan. The grid planner evaluates clear passages cell by cell, so the follower can still encounter a blocked turn at a doorway. The scan-matching runtime has no loop closure for accumulated drift on long circuits. The [field evidence](field-tests/) includes examples and recorded stops.

[Run or replay the demonstration](FINAL_DEMO.md) · [Mission selection and camera policy](MISSION_AI.md)
