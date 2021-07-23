### install ROS1_bridge
Follow this [Link](https://industrial-training-master.readthedocs.io/en/melodic/_source/session7/ROS1-ROS2-bridge.html).
***
### At the moment ROS bridge works only for C++
***
### Run the Bridge
In the first terminal:
```
ros2 run ros1_bridge dynamic_bridge
```
To bridge all topics:
```
ros2 run ros1_bridge dynamic_bridge --idge-all-topics
```
***
### Run ROS1 nodes
In the 2nd terminal:
```
rosrun rospy_tutorials talker
```
***
### Run ROS2 nodes
In the 3rd terminal:
```
ros2 run demo_nodes_cpp listener
```