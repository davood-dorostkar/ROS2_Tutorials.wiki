### Custom messages and services are only available in CMake projects
```
ros2 pkg create --build-type ament_cmake custom_interfaces
```
Create a directory named msg inside your package. Create a `Age.msg` like:
```
float32 years
float32 months
float32 days
```
***
### Edit `CMakeLists.txt`
```
find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)
find_package(std_msgs REQUIRED)
find_package(rosidl_default_generators REQUIRED)
```
and
```
rosidl_generate_interfaces(${PROJECT_NAME}
  "msg/Age.msg"
)
```
***
### Edit `package.xml`
```
<build_depend>rosidl_default_generators</build_depend>

<exec_depend>rosidl_default_runtime</exec_depend>

<member_of_group>rosidl_interface_packages</member_of_group>
```
***
### In other packages using this custom message
In `package.xml`:
```
<exec_depend>custom_interfaces</exec_depend>
```
Then import like:
```
from custom_interfaces.msg import Age
```
*** 
### Compile and Source
```
colcon build
```
```
source install/setup.py
```