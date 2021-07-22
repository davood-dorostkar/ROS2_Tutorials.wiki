### Make a launch file
put your launch file inside `src/pkg/launch/`. Name it like `launchFile.launch.py`
***
### Structure
```
from launch import LaunchDescription
from launch_ros.actions import Node


def generate_launch_description():
    return LaunchDescription([
        Node(
            package='my_package',
            executable='simple',
            output='screen'),
    ])
```
***
### Project Configuration
Add your executable file name (which is defined in the launch file) to `setup.py`:
```
    entry_points={
        'console_scripts': [
            'simple = my_package.simple:main'
        ],
```
Here we have: <exe name> = <package name>.<exe file>:<function to be run> <br>
Also define your launch files by adding this: 
```
(os.path.join('share', package_name), glob('launch/*.launch.py'))
```
to `data files` inside `setup.py`. <br>
You also need to import these in the `setup.py`:
```
import os
from glob import glob
```
***
### Use launch files
```
ros2 launch <package name> <launch file>
```
