### Initial Configuration
```
source /opt/ros/foxy/setup.bash
```
```
source ~/ros2_ws/install/setup.bash
```
***
### Make a Project
For python based projects:
```
ros2 pkg create --build-type ament_python my_package --dependencies rclpy
```
For C++ based projects:
```
ros2 pkg create --build-type ament_cmake my_package --dependencies rclcpp
```
***
### List all packages
```
ros2 pkg list
```
***
### Compile the workspace
Compile the whole workspace (you should be at the root of workspace):
```
colcon build
```
or Compile a specific package:
```
colcon build --select-packages <package name>
```
