### Make a node
Put your executables inside `pkg/pkg` folder.
***
### Structure
```
import rclpy
from rclpy.node import Node

def main(args=None):
    # initialize the ROS communication
    rclpy.init(args=args)
    print("executed once")
    # shutdown the ROS communication
    rclpy.shutdown()

if __name__ == '__main__':
    main()  
```