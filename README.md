ROS2 TURTLE PROJECT

A fun project to allow me to practise fundamental ROS2 concepts. Part of Edouard Renard's ROS2 Udemy course.

LAUNCH INSTRUCTIONS

1. Download the complete codebase as a .zip package

2. Extract contents

3. In the terminal navigate to the extracted folder location

4. Run `colcon build`

---

ACTIVITY 1 - Control a turtle on the screen using your keyboard's arrow keys

In separate terminal windows execute the following:

`ros2 run turtlesim turtlesim_node` [starts turtlesim]

`ros2 run turtlesim turtle_teleop_key` [starts keys to move the turtle]

NOTE - for the keyboard controls to work the teleop terminal needs to be the 'active' window

![Turtlesim Demo](assets/turtlesim-teleop.gif)

---

ACTIVITY 2 - Watch a turtle chase spawned objects around on the screen

`ros2 launch my_robot_bringup turtlesim_catch_them_all.launch.xml`

![Turtlesim Demo](assets/turtlesim-auto.gif)
