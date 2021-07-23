### Create executable
Put your executables inside `pkg/pkg` folder.
### Define executable
In the `setup.py`:
```
    entry_points={
        "console_scripts": ["simple = my_package.simple:main"],
    },
```
***
### Start and stop communication
```
rclpy.init(args=args)
rclpy.shutdown()
```
***
### Create the node as a class
```
class SimplePublisher(Node):
```
### Instantiate the node
```
simple_publisher = SimplePublisher()
```
### Handle `Ctrl+C`
```
rclpy.spin(simple_publisher)
```
### Delete the node
```
simple_publisher.destroy_node()
```
***
### Inside the node class
In the constructor `__init__`, initialize the node with a name:
```
super().__init__('simple_publisher')
```
### Define a publisher
```
self.publisher_ = self.create_publisher(Twist, 'cmd_vel', 10)
```
### Execution interval
```
self.timer = self.create_timer(timer_period, self.timer_callback)
```
***
### Make a message
```
msg = Twist()
```
### Write to a message
```
msg.linear.x = 0.5
```
### Publish a message
```
self.publisher_.publish(msg)
```
### Print to terminal
For a detailed data log:
```
self.get_logger().info('Publishing: "%s"' % msg)
```
or simply
```
print(msg)
```
***
### Simple Structure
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
***
### Example with class
```
import rclpy
from rclpy.node import Node
from geometry_msgs.msg import Twist

class SimplePublisher(Node):

    def __init__(self):
        super().__init__('simple_publisher')
        self.publisher_ = self.create_publisher(Twist, 'cmd_vel', 10)
        timer_period = 0.5
        self.timer = self.create_timer(timer_period, self.timer_callback)

    def timer_callback(self):
        msg = Twist()
        msg.linear.x = 0.5
        msg.angular.z = 0.5
        self.publisher_.publish(msg)
        self.get_logger().info('Publishing: "%s"' % msg)
            
def main(args=None):
    rclpy.init(args=args)
    simple_publisher = SimplePublisher()
    rclpy.spin(simple_publisher)
    simple_publisher.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```