### Nodes
```
ros2 node list
```
```
ros2 node info <node name>
```
```
ros2 run <package name> <exe name>
```
***
### Topics
```
ros2 topic list
```
```
ros2 topic info <topic name>
```
It shows the message inside topic (And everything about that message) in the terminal:
```
ros2 echo <topic name>
```
Publish data to a topic:
```
ros2 topic pub --numbers <topic> <interface> "data"
```
```
ros2 topic pub --once /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.1, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 1.0}}"
```
***
### Interfaces
Interfaces are message types defined in the ROS ecosystem. <br>
A list of all available ROS interfaces:
```
ros interface list
```
The interfaces are classified in different _interface packages_; To show the list of interfaces in a package:
```
ros2 interface package <package name>
    ex: interface package std_msgs
```
Show type of an interface:
```
ros2 interface show <interface>
    ex: ros2 interface show geometry_msgs/msg/Twist
```
Show an example for an interface data:
```
ros2 interface proto <interface>
    ex: ros2 interface proto geometry_msgs/msg/Twist
```