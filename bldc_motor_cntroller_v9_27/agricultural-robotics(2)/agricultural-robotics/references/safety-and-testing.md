# Safety and field testing

## Safety chain

- The stop path must work with the computer off or crashed. Build it in hardware or dedicated safety firmware, independent of ROS and Linux.
- Minimum for a driverless machine:
  - Hardware e-stop that removes motor power (contactor or safe torque off), on the machine and on a remote.
  - Bumper or contact sensing with a defined stop response.
  - Firmware watchdog: stop if no valid command arrives within a set time.
  - Comms-loss behaviour defined and tested.
  - Tilt cut-out and geofence enforced outside the planner.
  - Implement shut-off (spray, PTO, blade, hoe) tied to the same stop, and a defined state for it on power loss.
  - Audible and visual warning before and during motion so bystanders can get clear.
- ArduPilot, PX4 or ROS nodes are not automatically part of the safety chain. If you claim they are, you have to justify that. "Safer is better" is not a safety case.

## Standards (check current editions)

- ISO 12100: risk assessment for machinery.
- ISO 13849-1: safety-related control parts, performance levels (PL). Reaching a PL needs architecture category, diagnostic coverage and component reliability, not just a good intention.
- ISO 18497: safety of highly automated agricultural machines.
- ISO 25119: safety-related parts of control systems on agricultural and forestry machinery.
- ISO 11783 (ISOBUS): communication with tractor implements.
- UK and EU machinery regulations apply when you place a machine on the market. Compliance is judged by someone competent, not asserted in a README.

Never state that a robot "meets" a standard or a PL on the basis of a design discussion. Say what the design aims at, what evidence would be needed, and who has to assess it.

## Operations and law

- Check local rules for autonomous machines, rights of way and public access, working near roads, and pesticide application. They vary by country and change.
- Keep a person within reach of the e-stop for early autonomous runs. Control who is in the field.

## Test progression

1. Simulation (logic, frames, mission flow). Do not trust it for traction or perception.
2. Bench, wheels off the ground: stop paths, watchdog, comms loss.
3. Hard standing: speed, turning, stopping distance.
4. Empty field: GNSS, localisation, path tracking, geofence.
5. Crop rows with a supervisor and the e-stop in hand.
6. Unattended runs inside a geofence, with logging and remote stop.

Move up only after the lower step is repeatable.

## Logging

- Record `rosbag2` (MCAP works well) with GNSS fix type, correction age, odometry, IMU, commands, battery, motor currents and fault states.
- Log every stop with its cause.
- Without logs, a field failure is a story. With logs it is a bug.

## Metrics

- Cross-track error (RMS and maximum) per pass, against ground truth (surveyed marks or a second RTK).
- Percentage of time in RTK fixed.
- Row-end handover success rate.
- Interventions per hour or per kilometre.
- Coverage overlap and skipped area.
- Crop damage rate, where a tool touches the ground.

Do not quote centimetre accuracy without ground truth and the conditions it was measured in.

## Field practice

- Base station: use a known point or a long survey-in. Re-check after moving it.
- Connectivity: plan for dead spots with a local radio link.
- Water, dust, mud and cold: IP ratings, connector strain relief, cold-weather battery capacity.
- Carry spares for the parts that fail: connectors, fuses, a spare GNSS antenna cable, wheel hardware.
