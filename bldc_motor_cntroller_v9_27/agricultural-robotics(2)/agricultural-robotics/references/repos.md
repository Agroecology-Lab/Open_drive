# Open-source repos

Checked on 17 October 2026: the repo exists under this name (`git ls-remote`). **Not checked:** maintenance, licence, ROS 2 or distribution support, quality. Verify those before recommending one for real use.

## Coverage, guidance, navigation
- `Fields2Cover/Fields2Cover`: coverage path planning for fields (swaths, headlands, turns).
- `Fields2Cover/fields2cover_ros`: ROS wrapper for Fields2Cover.
- `open-navigation/opennav_coverage`: coverage task server for Nav2.
- `ros-navigation/navigation2`: Nav2.
- `LCAS/topological_navigation`: graph-based navigation for row layouts.
- `AgOpenGPS-Official/AgOpenGPS`: DIY precision guidance and auto-steer for tractors.
- `AtsushiSakai/PythonRobotics`: readable reference implementations (pure pursuit, Stanley, MPC, A*).
- `ArduPilot/ardupilot`, `PX4/PX4-Autopilot`, `mavlink/mavros`: autopilots and the MAVLink bridge to ROS.

## GNSS, localisation, SLAM
- `cra-ros-pkg/robot_localization`: EKF/UKF and `navsat_transform_node`.
- `rtklibexplorer/RTKLIB`: the demo5 fork, tuned for low-cost u-blox receivers.
- `aussierobots/ublox_dgnss`: ROS 2 u-blox driver. `KumarRobotics/ublox`: older u-blox driver.
- `ros-drivers/nmea_navsat_driver`: NMEA to `NavSatFix`.
- `LORD-MicroStrain/ntrip_client`: NTRIP client for ROS. `ros-agriculture/ntrip_ros`: another NTRIP client.
- `LORD-MicroStrain/microstrain_inertial`: driver for MicroStrain GNSS/INS units.
- `sparkfun/SparkFun_u-blox_GNSS_Arduino_Library`: configure u-blox boards from a microcontroller.
- `hku-mars/FAST_LIO`, `hku-mars/FAST-LIVO2`, `TixiaoShan/LIO-SAM`, `HKUST-Aerial-Robotics/VINS-Fusion`, `koide3/hdl_graph_slam`, `cartographer-project/cartographer_ros`, `borglab/gtsam`: LiDAR, visual-inertial and factor-graph estimation.
- `Slamtec/rplidar_ros`, `ouster-lidar/ouster-ros`, `Livox-SDK/livox_ros_driver2`: sensor drivers.

## Terrain
- `ANYbotics/grid_map` (formerly `ethz-asl/grid_map`): multi-layer 2.5D maps.
- `leggedrobotics/elevation_mapping_cupy`: GPU elevation mapping.
- `leggedrobotics/wild_visual_navigation`: learned traversability from vision.
- `naturerobots/mesh_navigation`, `naturerobots/move_base_flex`: planning on 3D meshes, and the flexible navigation framework.
- `mapillary/OpenSfM`: photogrammetry.

## Perception
- `ultralytics/ultralytics`: YOLO training and inference.
- `geezacoleman/OpenWeedLocator`: green-on-brown weed detection on a Raspberry Pi class device.
- `danforthcenter/plantcv`: plant image analysis.
- `roboflow/supervision`: detection and tracking utilities.
- `facebookresearch/segment-anything`: foundation segmentation model.
- `weed-AI/weed-AI`: weed dataset tooling.
- `petern3/crop_row_detection`, `EarlJr53/row-crop-detection`: small row-detection projects. Treat as examples, not libraries.

## Hardware, firmware, actuation
- `zauberzeug/lizard`: microcontroller firmware with a scripting layer for motors and safety logic.
- `zauberzeug/rosys`, `zauberzeug/nicegui`: Python robot framework and web UI.
- `ros-controls/ros2_control`: hardware abstraction and controllers.
- `micro-ROS/micro_ros_setup`: micro-ROS on microcontrollers.
- `autowarefoundation/ros2_socketcan`: SocketCAN bridge for ROS 2.
- `vedderb/bldc`: VESC motor controller firmware. `simplefoc/Arduino-FOC`: field-oriented control.
- `ExpressLRS/ExpressLRS`: long-range radio link, useful for manual override.
- `agopengps-official/boards`: AgOpenGPS board files.

## Open agricultural platforms
- `Twisted-Fields/acorn-precision-farming-rover`: open-source rover (hardware and software).
- `earthrover/OpenER`: open ROS robot with mechanical design.
- `farm-ng/amiga-ros-bridge`: ROS bridge for the Amiga platform.
- `FarmBot/farmbot_os`, `PetriJF/FarmBot_ROS2`: gantry FarmBot and a ROS 2 port.
- `Agroecology-Lab/Sowbot`, `Agroecology-Lab/feldfreund_devkit_ros`.

## Names corrected or dropped from the source lists

Wrong owner or name, with the working one:
- `TUM-vision/LIO-SAM` is `TixiaoShan/LIO-SAM`.
- `stevens-arpg/vins-fusion` is `HKUST-Aerial-Robotics/VINS-Fusion`.
- `RethinkRobotics/imu_tools` is `CCNYRoboticsLab/imu_tools`.
- `VESC-Project/bldc` is `vedderb/bldc`.
- `can-ros2/ros2_socketcan` is `autowarefoundation/ros2_socketcan`.
- `PlantCV/plantcv` is `danforthcenter/plantcv`.
- `microstrain/microstrain_inertial` is `LORD-MicroStrain/microstrain_inertial`.

Not found under the given name, so left out: `agrob/agrob_pp`, `SAGA-Project/SAGA`, `Open-Source-Agriculture/Acorn`, `SRBC/srbc_ros2`, `Plant-Vision/AgriVision`, `PhenoBench/phenobench`, `openagri/openagri`, `zauberzeug/field_friend`.

Roughly 25 more entries in the source list point to Google search URLs rather than GitHub, and were not checked or included.
