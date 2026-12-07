# mecanum_car

![ROS Noetic](https://img.shields.io/badge/ROS-Noetic-22314E?style=flat-square&logo=ros&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![Gazebo](https://img.shields.io/badge/Gazebo-simulation-FF6F00?style=flat-square)

English · [한국어](README.ko.md)

ROS Noetic package for a mecanum-wheel AGV. In a Gazebo simulation it performs IR line tracing and ultrasonic
obstacle stopping, and keyboard teleop drives the omnidirectional motion unique to mecanum wheels (strafing and diagonal moves).

## System overview

Based on the nodes in `launch/line_tracking.launch` and the Gazebo plugin topics in `urdf/agv.urdf`. The teleop nodes are not in the launch file and are run from a separate terminal.

```mermaid
flowchart LR
    IR["2 IR cameras<br/>L_front · R_front"] -->|"/ir_sensor/*/image_raw"| LT["line_tracer.py<br/>PID line tracing"]
    US["Ultrasonic front/rear"] -->|"/ultrasonic/front · rear"| OD["obstacle_detector.py<br/>within-30 cm check"]
    OD -->|/obstacle_status| LT
    LT -->|/cmd_vel| AGV["Gazebo AGV<br/>libgazebo_ros_planar_move"]
    KB["Keyboard"] --> TELEOP["mecanum_teleop.py<br/>mecanum_controller.py"]
    TELEOP -->|/cmd_vel| AGV
```

## Folder structure

```
mecanum_car/
├── config/line_follower_params.yaml   AGV physical and control parameters
├── launch/line_tracking.launch        Gazebo + URDF spawn + driving nodes in one launch
├── scripts/
│   ├── line_tracer.py                 2-channel IR PID line tracing (main)
│   ├── obstacle_detector.py           Ultrasonic front/rear obstacle check
│   ├── mecanum_controller.py          Single-command keyboard control
│   └── mecanum_teleop.py              pynput-based continuous teleop
├── urdf/agv.urdf                      AGV model
└── worlds/agv.world                   Gazebo world with the line drawn on it
```

## Nodes and topics

| Node | Subscribes | Publishes |
|---|---|---|
| `line_tracer` | `/ir_sensor/L_front/image_raw` (`sensor_msgs/Image`, mono8)<br>`/ir_sensor/R_front/image_raw`<br>`/obstacle_status` (`std_msgs/Bool`) | `/cmd_vel` (`geometry_msgs/Twist`) |
| `obstacle_detector` | `/ultrasonic/front` (`sensor_msgs/Range`)<br>`/ultrasonic/rear` | `/obstacle_status` |
| `mecanum_controller` / `mecanum_teleop` | Keyboard | `/cmd_vel` |

The IR sensors output grayscale images through the Gazebo camera plugin, and `line_tracer` converts the mean
brightness of each image into a sensor value.

## Control logic (`line_tracer.py`)

- **Error** `error = right_value - left_value` (difference in mean brightness between the left and right IR)
- **PID** `Kp=0.006, Ki=0.000, Kd=0.008`, integral term ±1000 anti-windup, 20 Hz
- **Speed** `linear.x = max(0.05, 0.35 - |angular.z| * 0.1)` — slows down as steering increases
- **Line-loss detection** if both sides stay at brightness > 200 for 60 ticks (about 3 s), it is treated as the end point
- **End behavior** `turn_180()` rotates 180° in place (`angular.z=0.8`, `π/0.8` s), then drives back
- **Obstacle** stops while `/obstacle_status` is `true`; when cleared, resumes with the PID state kept

`obstacle_detector` treats anything within 30 cm in front or behind as an obstacle.

## Build and run

```bash
cd ~/catkin_ws/src
git clone https://github.com/do-gongil/mecanum-car-ros.git mecanum_car
cd ~/catkin_ws && catkin_make
source devel/setup.bash

roslaunch mecanum_car line_tracking.launch
```

Run teleop from a separate terminal:

```bash
rosrun mecanum_car mecanum_teleop.py      # continuous arrow-key control (requires pynput)
rosrun mecanum_car mecanum_controller.py  # w/s/a/d/q/e/z/c/x single commands
```

### Dependencies

`rospy` `roscpp` `std_msgs` `sensor_msgs` `geometry_msgs` `gazebo_ros` `gazebo_plugins`
`robot_state_publisher` `joint_state_publisher` `tf` `cv_bridge`, Python: `numpy` `opencv-python` `pynput`

## Known issues

- The PID gains in `config/line_follower_params.yaml` (`kp=15.0` etc.) are not currently loaded by any node.
  `line_tracer.py` hardcodes its gains in the code.
