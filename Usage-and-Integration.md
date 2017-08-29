## Bringup arm, visualize with RViz

`cd ~/phantomx_pincher_arm`

`source devel/setup.bash`

`roslaunch phantomx_pincher_arm_bringup arm.launch`

`rosrun rviz rviz`

## Bringup arm with MoveIt!

`cd ~/phantomx_pincher_arm`

`source devel/setup.bash`

`roslaunch phantomx_pincher_arm_bringup moveit.launch`

## Integration with other robots

The URDF for the Pincher MK3 arm can be included with other robots. Inclusion example:

	
	
	<xacro:include filename="$(find phantomx_pincher_arm_description)/urdf/phantomx_pincher_arm.xacro" />
	<phantomx_pincher_arm parent="base_link" color="Red" gripper_color="Red">
	    <origin xyz="0.0 0.0 0.0"/>
	</phantomx_pincher_arm>