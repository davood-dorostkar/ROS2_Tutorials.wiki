### Make a launch file
put your launch file inside `src/pkg/launch/`. Name it like `launchFile.launch.py`
***
### Structure
```
from launch import LaunchDescription
from launch_ros.actions import Node
def generate_launch_description():
return LaunchDescription([
launch_ros.actions.Node(
package='turtlebot3_teleop',
executable='teleop_keyboard',
output='screen'),
])
```
***
### Use launch files
```
ros2 launch <package name> <launch file>
```
