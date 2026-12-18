# Agroecology Lab / Sowbot / Feldfreund stack

Optional context. Read only when the user mentions Sowbot, Feldfreund, the devkit, Lizard or Agroecology Lab. This is a snapshot from October 2026, so check it against the repo before relying on it. Delete this file before sharing the skill outside the team.

## Stack

- ROS 2 Jazzy, `feldfreund_devkit_ros` (`Agroecology-Lab/feldfreund_devkit_ros`), NiceGUI web cockpit.
- Two dual u-blox F9P receivers for RTK and heading.
- FusionCore UKF for localisation.
- Topological navigation (LCAS `aoc_refactor`) with Nav2 and Fields2Cover for swaths.
- Lizard on ESP32 for motor control, driving an ODrive for BLDC commutation. A BTS7960 motor driver module has also been implemented for Lizard.
- Two-computer split over CycloneDDS on a crossover Ethernet link: Limbic (moving to BeagleBone AI-64) and Neo (Avaota A1).
- `sowbot_row_follow`: Triangle Scan Method (TSM) crop-row vision, a row-follow supervisor, and a two-phase action server (visual servo, then Nav2 handover).
- Gazebo Harmonic simulation with `ros_gz_bridge`.

## Terrain and planning work

- `terrain` branch: `dem.py` (RBFInterpolator with k-fold cross-validated smoothing) and `terrain_mask.py`, aimed at contour-aware crop rows rather than simple obstacle masking.
- Fields2Cover cannot produce contour-aware rows natively, so rows are generated separately and chained as waypoints.
- Browser swath planner: `web/index.html` on `caatinga-dev`, Pyodide and shapely running `f2c_planner.py`, deployed on GitHub Pages. Wanted next: DEM upload and swaths joined as one snaking path.

## Decisions already made

- ESP32/Lizard is the current production controller. STM32H7 comes later, and Cerebri (BeagleBone AI-64 R5F, Zephyr) is developed in parallel with no hard cutover.
- Safety target for the e-stop and bumper circuit is PL d (ISO 13849-1). A bystander warning (audible and visual) is a firm requirement.
- Stopping on thermal false positives for livestock is acceptable. Safe default over precision.
- Robotriks RTU v4 (ArduRover-based): keep its ArduRover electronics, add a ROS 2 layer, record sowing positions with Sowbot's own F9P in Sowbot's frame, then replace the RTU electronics with the Sowbot stack. Avoids offsets between two RTK systems.
- LEVIA H7 running ArduPilot over DroneCAN is under evaluation, with a separate safety supervisor board considered. ArduPilot is not part of the formal safety chain.
- UI refactor: hardware-neutral names ("robot brain", not "ESP"). Domain, application and view-model layers behind a `RosGateway`.

## How to use this

- Do not suggest replacing a component the list above has settled. Suggest improvements within it.
- Keep names hardware-neutral in UI and service code.
- Flag anything that would change the PL d assumption.

## Peer projects (from an earlier survey, not rechecked)

- Nature Robots (`naturerobots`): `mesh_navigation` for terrain navigation.
- Burro (`burro-robotics`): a Fields2Cover fork.
- Angsa Robotics (`angsa-robotics`): forks of Nav2, `opennav_coverage`, `robot_localization`, NTRIP and u-blox packages, with patches.
- Earth Rover (`earthrover`): `OpenER`, the closest agricultural peer after Twisted Fields.
- farm-ng (`farm-ng`): ROS bridge for the Amiga.
- JABAS.AI (`jabasai`): topological navigation for crop rows.
- Twisted Fields (`Twisted-Fields`): Acorn, an open-hardware rover with KiCad boards and RP2040 motor controller firmware.

Ownership of some forks was inferred, and commit recency and licences were not checked.
