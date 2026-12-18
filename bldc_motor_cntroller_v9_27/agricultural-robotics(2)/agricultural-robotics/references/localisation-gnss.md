# GNSS, heading and state estimation

## Fix types

- **RTK fixed:** about 1 to 2 cm horizontal in good conditions. Needed for row-accurate work.
- **RTK float:** decimetre level and can wander by more than that. Decide the behaviour explicitly: slow, hold, or stop.
- **DGPS / single:** metres. Fine for coarse navigation, useless for rows.
- Receiver-reported accuracy is a floor, not a measurement. Verify against a surveyed mark or a second RTK receiver.
- Log fix type, satellite count, correction age and baseline length with every run. Without them a bad pass cannot be diagnosed.

## Heading

- Magnetometers are unreliable on steel chassis with motors. Do not use them as the primary heading.
- **Dual-antenna GNSS** gives heading at standstill. Heading error is roughly position error divided by baseline: 1 cm over 0.5 m is about 1 degree. A longer baseline helps, so mount antennas as far apart as the chassis allows.
- u-blox ZED-F9P dual-antenna heading uses two receivers in moving-baseline mode (one as moving base, one as rover, RTCM between them). Check the exact configuration in the u-blox documentation for your firmware version.
- **Single antenna:** heading comes from motion only. It is invalid at standstill and unreliable below roughly 0.3 to 0.5 m/s. Fuse a gyro and hold heading while stopped.

## Antenna offset and tilt

- The antenna is not at `base_link`. Apply the lever arm in the robot frame and rotate it by roll and pitch.
- Error on a slope is about antenna height times tan(slope). 1.5 m at 10 degrees is 0.26 m. For row work on slopes, this is larger than the accuracy you paid for.

## Fusion layout

- Two-filter pattern (REP-105): a continuous `odom` filter (wheel odometry + IMU, no GNSS jumps) and a `map` filter that adds GNSS. `robot_localization` with `navsat_transform_node` implements this widely. Check its maintenance status for your ROS distribution, and consider alternatives (the user's stack may already have one).
- **Wheel odometry on soil lies.** Slip depends on moisture, slope and load. Fuse wheel velocity with inflated covariance, never wheel-derived position. Compare gyro yaw rate with wheel-derived yaw rate to detect slip.
- Reject GNSS outliers with a Mahalanobis gate. Do not accept the first fix after an outage without a plausibility check.
- Do not feed the same information twice (for example GNSS velocity and differentiated GNSS position).

## Frames and datum

- Pick one local origin per field and store it with the mission. Do not recompute it per boot.
- Use a local ENU or UTM frame. Watch UTM zone boundaries on large or border fields.
- Convert once, at the edge. Keep lat/lon out of the planner.

## Timing

- GNSS data arrives tens to hundreds of milliseconds late. At 1.5 m/s, 100 ms is 15 cm. Timestamp at the source (PPS or receiver time) and let the filter handle delay.
- Check clock sync between computers (chrony or PTP) when more than one is involved.

## Corrections

- NTRIP needs mobile data. Plan for dead spots: a local base with radio or LoRa is more reliable than a network caster in poor coverage.
- Accuracy degrades with baseline length (order of 1 mm per km) and correction age. Alarm on age.

## Canopy, tree lines and buildings

- Multipath and satellite loss are normal here. Expect float or loss of fix.
- Short gaps: dead reckoning with IMU and wheels. Longer gaps: switch to row-relative control from LiDAR or camera, and stop if neither is confident.
- Never let the robot continue at full speed on a stale pose. Pose age is a safety input.
