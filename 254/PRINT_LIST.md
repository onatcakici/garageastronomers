# Print list

130 printed parts. Every one fits a 256 mm bed.

The STL files are in millimeters. Tube parts sit in the tube's own frame with the optical axis upright, and mount parts sit where they go on the mount. Turn each part in your slicer so its largest flat face is on the bed.

These files have not been test printed yet. Print one part of each kind before you print a full set, and report fit problems as an issue.

## Settings

* Tube rings, fork arms, feet and dust cap: ASA
* Camera carriage: PETG or ASA without carbon fill, so its spring finger can flex
* Everything else: PETG CF
* Fork arms and altitude hubs: 6 walls, 30% gyroid infill
* Heat set inserts go in the lower nodes, the camera ring and the camera sleeve

## Mirror box

Folder: stl/optics_module

* Tube ring quadrants, 8: optics_tube_rear_ring_q_1 to 4 and optics_tube_front_ring_q_1 to 4. ASA, 240 mm tall, printed upright
* Stringers, 8: stringer_rear_1 to 4 and stringer_front_1 to 4. Bolt along each seam. The bore takes the 8 mm carbon rod
* Band segments, 8: rear_band_s_1 to 4 and joint_band_rear_s_1 to 4
* Coupler segments, 4: tube_coupler_s_1 to 4. They join the two rings
* Rear cap quadrants, 4: rear_cap_q_1 to 4
* Trunnion blocks, 2: trunnion_block_right and trunnion_block_left
* Cable clips, 2: cable_clip_tube_1 and 2. They snap over the cable on the left side of the mirror box

## Mirror cell

Folder: stl/mirror_cell

* Cell brackets, 3: cell_bracket_1 to 3. They bolt to the tube wall and carry the collimation screws
* Whiffle triangles, 3: whiffle_triangle_1 to 3. A cork pad goes on each of the nine support points
* Mirror clips, 3: mirror_clip_1 to 3. Each one grips the edge of the steel plate with an M3 screw and holds the mirror when the tube points down
* Collimation knobs, 3: collimation_knob_1 to 3. Glue one onto each collimation screw

## Truss and camera ring

Folder: stl/truss_and_camera_ring

* Rod end balls, 12: rod_end_ball_1a to 6b. Glue one onto each end of the six carbon rods
* Lower nodes, 3: truss_node_lower_1 to 3. Two M4 bolts hold each one to the mirror box
* Lower caps, 3: truss_cap_lower_1 to 3
* Camera ring, 9: camera_ring_lower_1 to 3 and camera_ring_upper_1 to 6. Two layers with the seams staggered, screwed together with M4 screws
* Upper caps, 3: truss_cap_upper_1 to 3
* Truss knobs, 6: truss_knob_lower_1 to 3 and truss_knob_upper_1 to 3. Each knob clamps one cap over two balls. Undo the six knobs and the truss comes apart
* Camera sleeve, 1: camera_sleeve. The four spider vanes screw to its bosses
* Camera carriage, 1: camera_carriage. It holds the camera and slides in the sleeve
* Focus motor cap, 1: focus_motor_cap
* Cable clips, 3: cable_clip_rod_1 to 3. They snap onto truss rod 4
* Dust cap quadrants, 4: dust_cap_q_1 to 4. ASA. They cover the mirror box when the truss is off

## Altitude hubs

Folder: stl/altitude_hubs

* altitude_hub_right and altitude_hub_left. 250 mm across, printed flat, 6 walls

## Fork

Folder: stl/fork

* Fork arm halves, 4: fork_arm_right_lower, fork_arm_right_upper, fork_arm_left_lower and fork_arm_left_upper. ASA, 6 walls, 30% gyroid
* Fork floor halves, 2: fork_floor_left and fork_floor_right
* Arm gussets, 4: arm_gusset_1 to 4
* Arm joint tabs, 4: arm_joint_tab_right_front, right_back, left_front and left_back
* Covers, 3: motor_cover, cable_cover_left and cable_cover_right
* Floor cable channel, 1: floor_cable_channel. It carries the camera cable to the pivot
* drive_bulkhead, turntable_spacer and hollow_pivot_post. The post has a slot so the camera cable drops in from the side

## Base

Folder: stl/base

* Azimuth ring segments, 6: azimuth_ring_segment_1 to 6
* Feet, 3: foot_base, foot_base_1 and foot_base_2. ASA

## Azimuth drive

Folder: stl/azimuth_drive

* Motor standoffs, 4: motor_standoff_1 to 4
