# gazebo_world_layout
This repo specifically provides a layout design for students to download and create an equivalent Gazebo world. 
Additionally, there are instructions regarding the creation of the robot with desired dimensions as well.

![Gazebo World Layout](custom_gazebo_world_layout.png)

markdown
Purpose

This document specifies the Gazebo world geometry, clearances, and differential-drive robot dimensions for a standalone workshop exercise. Students construct/use the world, model the robot, teleoperate it, create a GMapping map, save the map, localize with AMCL, and navigate with move_base. This assignment is independent of the DNA Robotics website or online Linux laboratory.
[!NOTE]
Separate floor-plan image: The dimensioned floor-plan image is supplied as a separate PNG and SVG file. It is intentionally not embedded in this document; this file contains the written construction specification and clearance calculations.

1. World Coordinate System and Boundary


Item	Specification
Construction boundary
	20.00 m × 20.00 m
World extents
	x = −10.00 to +10.00 m; y = −10.00 to +10.00 m
Coordinate origin
	Centre of the floor at (0, 0); +X to the right; +Y upward in the plan view
Floor
	20.00 × 20.00 × 0.10 m; top surface at z = 0
Perimeter walls
	0.20 m thick × 1.00 m high; inner faces at x/y = ±9.80 m
Internal partitions
	0.18 m thick × 1.00 m high
Wall construction
	Static collision and visual box geometry; floor contact plane at z = 0
Robot start / sample goal
	Start (−8.00, −8.00), yaw 0 rad; sample goal (+8.00, +8.00), subject to map/planner reachability

1. World Coordinate System and BoundaryExport to Sheets

1.1 Perimeter Wall Entity Locations


Wall	Centre (x, y, z) m	Size (X × Y × Z) m
South
	(0.00, −9.90, 0.50)	20.00 × 0.20 × 1.00
North
	(0.00, +9.90, 0.50)	20.00 × 0.20 × 1.00
West
	(−9.90, 0.00, 0.50)	0.20 × 20.00 × 1.00
East
	(+9.90, 0.00, 0.50)	0.20 × 20.00 × 1.00

1.1 Perimeter Wall Entity LocationsExport to Sheets

2. Internal Partitions and Clearances to Perimeter Walls

Clearance is measured edge-to-edge from the nearest edge/end of each partition to the inner face of the nearest external wall. The perimeter-wall thickness is excluded from the open clearance. Coordinates and dimensions are the values used by the supplied SDF world.

ID	Gazebo Entity	Centre (x, y, z) m	Size (X × Y × Z) m	Nearest Wall	Clearance
P1
	partition_A_south	(−3.00, −5.50, 0.50)	0.18 × 5.00 × 1.00	South	1.80 m
P2
	partition_A_north	(−3.00, +3.25, 0.50)	0.18 × 9.50 × 1.00	North	1.80 m
P3
	partition_B_west	(−0.15, +3.00, 0.50)	5.50 × 0.18 × 1.00	North	6.71 m
P4
	partition_B_east	(+6.05, +3.00, 0.50)	3.90 × 0.18 × 1.00	East	1.80 m
P5
	partition_C_west	(−8.00, −4.20, 0.50)	2.00 × 0.18 × 1.00	West	0.80 m
P6
	partition_C_east	(−4.30, −4.20, 0.50)	2.60 × 0.18 × 1.00	West	4.20 m
P7
	partition_D_left	(−7.00, +4.80, 0.50)	0.18 × 4.40 × 1.00	West	2.71 m

2. Internal Partitions and Clearances to Perimeter WallsExport to Sheets
Additional P7 clearance: The north tip of P7 is 2.80 m from the inner face of the north perimeter wall. P7’s minimum perimeter clearance is therefore 2.71 m, measured from its west side.

3. Clear Openings Between Internal Walls


Opening	Location / Measurement	Clear Width
P1–P2
	Vertical opening; y = −3.00 m to −1.50 m	1.50 m
P3–P4
	Horizontal opening; x = +2.60 m to +4.10 m	1.50 m
P5–P6
	Horizontal opening; x = −7.00 m to −5.60 m	1.40 m

3. Clear Openings Between Internal WallsExport to Sheets
• P2–P3 and P1–P6 are joined partition intersections, not openings.
• The narrowest internal-wall-to-perimeter passage is P5 to the west perimeter wall: 0.80 m.
• The closest separate fixed-obstacle pair is box B3 to barrel C2: approximately 0.859 m surface-to-surface diagonal separation. The P7–B1 free gap is 1.15 m.

4. Robot Geometry and Passage Verification

The robot is a two-wheel differential-drive platform with a passive caster at the rear and a 2-D LiDAR mounted above the chassis. The dimensions below are taken from dna_bot.urdf.xacro.

Component	Dimension / Specification
Main chassis
	0.36 m length × 0.30 m width × 0.10 m height
Drive wheels
	Radius 0.05 m; diameter 0.10 m; width 0.03 m
Wheel separation
	0.34 m centre-to-centre
Overall physical width
	0.34 m wheel-centre separation + 0.03 m wheel width = 0.37 m
Overall physical plan envelope
	0.36 m length × 0.37 m width
Rear caster
	Radius 0.035 m; diameter 0.07 m; caster remains inside the chassis length envelope
LiDAR housing
	Diameter 0.09 m × height 0.035 m
LiDAR scan
	360°; 720 samples; 0.12–8.0 m range; 10 Hz

4. Robot Geometry and Passage VerificationExport to Sheets

5. Static Obstacles


Rectangular Blocks


ID	Gazebo Entity	Centre (x, y, z) m	Size (X × Y × Z) m
B1
	obstacle_block_01	(-7.00, +1.10, 0.325)	1.00 × 0.70 × 0.65
B2
	obstacle_block_02	(-5.50, -7.00, 0.325)	1.10 × 0.80 × 0.65
B3
	obstacle_block_03	(+0.20, -6.20, 0.325)	1.40 × 0.80 × 0.65
B4
	obstacle_block_04	(+6.50, -6.00, 0.325)	1.00 × 1.00 × 0.65
B5
	obstacle_block_05	(+6.70, +6.50, 0.325)	1.20 × 0.80 × 0.65
B6
	obstacle_block_06	(+0.80, +6.70, 0.325)	0.90 × 1.20 × 0.65

Rectangular BlocksExport to Sheets

Cylindrical Barrels


ID	Gazebo Entity	Centre (x, y, z) m	Cylinder Dimensions
C1
	barrel_01	(-8.00, -1.50, 0.40)	Ø 0.70 m × H 0.80 m
C2
	barrel_02	(-1.00, -7.70, 0.40)	Ø 0.70 m × H 0.80 m
C3
	barrel_03	(+7.80, +0.50, 0.40)	Ø 0.70 m × H 0.80 m
C4
	barrel_04	(+4.80, +7.80, 0.40)	Ø 0.70 m × H 0.80 m

Cylindrical BarrelsExport to Sheets

6. Workshop Implementation Scope

• Build/inspect the world and robot using SDF, URDF, and Xacro; validate visual, collision, and inertial properties.
• Spawn the differential-drive robot in Gazebo and teleoperate it using /cmd_vel.
• Verify /scan, /odom, /joint_states, and the TF chain: map → odom → base_footprint → base_link → laser_link.
• Use GMapping to create a 2-D occupancy-grid map while manually exploring the environment; save it using map_saver.
• Load the saved map, localize using AMCL, and navigate to at least three goals using move_base and DWA.
• Inspect costmaps, inflation, obstacle avoidance, and recovery behavior; document navigation success and any limitations.

After deploying the robot in the Gazebo world along with LiDAR, use the following packages for SLAM mapping and navigation:
In the command-line, enter following one after another

```bash
cd ~/catkin_ws/src
git clone https://github.com/NirajKumarRanjan/ddwmr_SLAM_NAV
```




