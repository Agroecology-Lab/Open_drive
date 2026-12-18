# Navigation, coverage and terrain

## Swaths and headlands

- **Fields2Cover** covers field decomposition, headland generation, swath generation and turn paths (Dubins, Reeds-Shepp). It plans straight-line swaths on a 2D field. It does not natively produce contour-following rows.
- For contour or keyline rows, build row polylines from DEM contours yourself and pass them to the route stage as waypoints. Check implement width against local curvature.
- **opennav_coverage** wraps coverage planning as a Nav2 server. Nav2 itself is a point-to-point navigator and does not plan coverage.
- Headland turns: account for implement length (trailed or rear-mounted), minimum turning radius and headland width. Where the headland is narrow, plan K-turns or skip-row turns instead of U-turns.

## Row following

Use two phases:

1. **Approach** the row end using GNSS waypoints (Nav2 or equivalent).
2. **Follow** with a row-relative controller driven by lateral offset and heading error from LiDAR or camera, blended with a GNSS AB line where fix is fixed.
3. **Hand back** at the headland on detected row end, with a debounce. Row-end detection is the most common failure: gaps, missing plants and weeds all look like row end.

Rules: give the follower a confidence value and stop or slow when it drops. Never let it steer on a single frame.

## Controllers

- **Pure pursuit** with lookahead that grows with speed is the usual start. Too short oscillates, too long cuts corners.
- **Stanley** works well for straight tracking at low speed.
- Nav2 options: Regulated Pure Pursuit, MPPI, DWB. For straight rows, tune for cross-track error, not obstacle avoidance.
- **Skid-steer and tracked:** the effective track width is larger than the geometric one and changes with soil. Calibrate it from a spin test, and expect yaw to lag commands.
- Rate-limit steering and speed. Soil does not forgive jerks.

## Slopes and stability

- Static tip-over angle across a slope is about atan((track / 2) / CG height). A 0.8 m track with the CG at 0.5 m gives about 39 degrees. Dynamic loads, turning and uneven ground cut this sharply, so apply a large margin.
- On wet soil, sliding usually happens before tipping. Friction coefficient bounds the slope you can hold across.
- Use an IMU tilt cut-out in firmware as well as slope limits in planning.

## Terrain data

- Sources: RTK survey, drone photogrammetry, national LiDAR DEMs. Resolution matters: a 1 m DEM can support contour rows, a 30 m global DEM cannot.
- Use 2.5D grid maps (for example `grid_map`) and derive slope and roughness layers for traversability. `elevation_mapping_cupy` builds elevation maps online. `mesh_navigation` plans on 3D meshes instead of 2D grids.
- Smoothing a DEM for contours: choose the method and the cross-validated smoothing parameter deliberately. Over-smoothing hides ridges and swales that matter for water flow.

## Topological navigation

For orchards, polytunnels and fixed row layouts, a graph of row nodes with actions on edges is more robust than free-space planning. `LCAS/topological_navigation` is the common ROS option. Version and branch compatibility with your ROS distribution needs checking.

## Costmaps at field scale

- Use rolling-window local costmaps. Keep the global map small or use a bounding polygon plus keep-out zones.
- Tall crop can look like an obstacle to LiDAR. Classify crop versus obstacle, or restrict the costmap to height bands that matter.
- Add keep-out zones for ditches, tracks and field edges. A map without them is a map the robot will drive off.
