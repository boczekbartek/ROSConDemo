# Apple Kraken stack #

This repository contains two ROS2 packages:
 - o3de_kraken_nav
 - o3de_kraken_orchestration

## Packages Description

### O3DE Kraken Navigation

Provides navigation capabilities for the Apple Kraken vehicle.

### O3DE Kraken Orchestration

Allows the Apple Kraken vehicle to operate autonomously.

## ROS2 prerequisites

Please make sure to carefully follow the [installation guide](../README.md) before starting the Apple Kraken stack. The environmental variables need to be set correctly in every console, including:
- sourcing ROS 2
- installing and setting CycloneDDS as a default RMW implementation

```bash
source /opt/ros/jazzy/setup.bash
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
export DEMO_BASE=$HOME
```

### CycloneDDS participant limit

The multi-robot scenarios start many ROS 2 processes on one host (about 16 per robot). CycloneDDS limits the number of participants per host, and with the default limit the navigation stacks of the later robots fail to start or cannot discover each other. Raise the limit with a CycloneDDS configuration file:

```bash
mkdir -p ~/.ros
cat > ~/.ros/cyclonedds.xml <<'XML'
<?xml version="1.0" encoding="UTF-8"?>
<!-- Raise Cyclone's per-host participant limit.
     Multi-robot Nav2 (ROSConDemo kraken_nav) runs ~16+ processes per robot. -->
<CycloneDDS xmlns="https://cdds.io/config">
  <Domain Id="any">
    <Discovery>
      <MaxAutoParticipantIndex>200</MaxAutoParticipantIndex>
    </Discovery>
  </Domain>
</CycloneDDS>
XML
```

and point CycloneDDS to it in every terminal, including the one running the simulation:

```bash
export CYCLONEDDS_URI=file://$HOME/.ros/cyclonedds.xml
```

All terminals (simulation, navigation stacks, orchestration, service calls) must use the same `RMW_IMPLEMENTATION`, `CYCLONEDDS_URI` and `ROS_DOMAIN_ID`.

### Packages

On top of dependencies for the [agricultural demo project](https://github.com/o3de/ROSConDemo), you will also need additional ROS2 packages.

1.  Run the following command to install the required ROS 2 packages
    ```bash
    sudo apt install ros-${ROS_DISTRO}-slam-toolbox ros-${ROS_DISTRO}-navigation2 ros-${ROS_DISTRO}-nav2-bringup ros-${ROS_DISTRO}-pointcloud-to-laserscan ros-${ROS_DISTRO}-teleop-twist-keyboard ros-${ROS_DISTRO}-ackermann-msgs ros-${ROS_DISTRO}-topic-tools
    ```

3.  Run the following command to install [colcon](https://colcon.readthedocs.io/en/released/user/installation.html) for building the workspace.
    ```bash
    sudo apt install python3-colcon-common-extensions
    ```

### Libraries

The o3de_kraken_orchestration package uses the [python-statemachine](https://pypi.org/project/python-statemachine/) library.\
You can install it by running the following command
```bash
pip install --user --break-system-packages python-statemachine
```

**Note:** Make sure you have the pip Python package manager installed (`sudo apt install python3-pip`). On Ubuntu 24.04 a plain `pip install` fails with `error: externally-managed-environment`, hence `--user --break-system-packages`: the package goes to your user site-packages, where the ROS 2 nodes can import it.

## Installation ##

Build the workspace (assuming `$DEMO_BASE` is your working directory in which `ROSConDemo` is cloned):

```bash
cd $DEMO_BASE/ROSConDemo/kraken_nav
colcon build --symlink-install
```

## Running the simulation

1. Launch the simulation as detailed in the [README file](../README.md).

## Usage scenario

## Base step (for every scenario)
Make sure that you have Apple Kraken ROS 2 workspace sourced, in every terminal:

```bash
source /opt/ros/jazzy/setup.bash
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
export CYCLONEDDS_URI=file://$HOME/.ros/cyclonedds.xml
source $DEMO_BASE/ROSConDemo/kraken_nav/install/setup.bash
```

## Between scenarios
Each scenario starts from an empty scene. Before starting another scenario:
1. stop all running commands (Ctrl-C in every terminal with `ros2 launch` or `ros2 run`),
2. restart the simulation binary (`ROSConDemo.GameLauncher`), so that no robots spawned by the previous scenario are left in the scene.

### Single robot teleoperation with joystick

1. Start teleoperation launch, make sure that you have your joystick plugged in
```bash
ros2 launch o3de_kraken_nav teleop.launch.py namespace:=apple_kraken_rusty_1
```

2. Spawn a single robot
```bash
ros2 service call /spawn_entity gazebo_msgs/srv/SpawnEntity '{name: 'apple_kraken_rusty', xml: 'line1'}'
```

3. You should be able to drive the robot

### Single robot navigation

> Note: Slam is turned off by default since we have ground truth information about the robot's position from the simulator. However, it is possible to enable `slam_toolbox` forcefully. You can allow slam by adding `use_slam:=True` to the navigation launch command.


1. Run the navigation stack
```bash
ros2 launch o3de_kraken_nav navigation_multi.launch.py namespace:=apple_kraken_rusty_1 rviz:=True
```

2. Spawn the robot
```bash
ros2 service call /spawn_entity gazebo_msgs/srv/SpawnEntity '{name: 'apple_kraken_rusty', xml: 'line1'}'
```

3. You should be able to send a goal to the robot. 
Make sure that you use only the first `2D Goal Pose`. Press, drag and release to draw an arrow: its start is the goal position and its direction is the robot heading at the goal.
   - Once the robot is moving, you can overwrite the current goal by using the `2D Goal Pose` tool again.
   - If the navigation gets stuck and you see `Goal Failed` after setting a new goal, focus the simulation window and drive the robot manually with the arrow keys, then set the goal again.

### Multiple robots navigation

> Note: Slam is turned off by default since we have ground truth information about the robot's position from the simulator. However, it is possible to enable `slam_toolbox` forcefully. You can allow slam by adding `use_slam:=True` to the navigation launch command.

1. Run the first navigation stack with `Rviz` param set to `True`:
```bash
ros2 launch o3de_kraken_nav navigation_multi.launch.py namespace:=apple_kraken_rusty_1 rviz:=True
```

2. Run the navigation stack for the remaining robots (in separate terminals):
```bash
ros2 launch o3de_kraken_nav navigation_multi.launch.py namespace:=apple_kraken_shiny_2 rviz:=False
ros2 launch o3de_kraken_nav navigation_multi.launch.py namespace:=apple_kraken_rusty_3 rviz:=False
ros2 launch o3de_kraken_nav navigation_multi.launch.py namespace:=apple_kraken_shiny_4 rviz:=False
```

> **Note:** Until the robots are spawned in step 3, the navigation stacks print errors (missing transforms, no sensor data). This is expected: after step 3 the errors disappear from the navigation stack logs.

3. Spawn multiple robots
```bash
ros2 service call /spawn_entity gazebo_msgs/srv/SpawnEntity '{name: 'apple_kraken_rusty', xml: 'line1'}' &&
ros2 service call /spawn_entity gazebo_msgs/srv/SpawnEntity '{name: 'apple_kraken_shiny', xml: 'line2'}' &&
ros2 service call /spawn_entity gazebo_msgs/srv/SpawnEntity '{name: 'apple_kraken_rusty', xml: 'line3'}' &&
ros2 service call /spawn_entity gazebo_msgs/srv/SpawnEntity '{name: 'apple_kraken_shiny', xml: 'line4'}'
```

4. You should be able to send goals to multiple robots.

<!-- TODO: add the multi-robot navigation screenshot (Screenshot from 2026-12-17 12-21-09.png, taken on robo-pc-126) as static/screenshots/kraken_nav_multi_robot.png -->
![Four Apple Krakens navigating in RViz2](../static/screenshots/kraken_nav_multi_robot.png)

### Multiple robots with Kraken stack 

In this scenario on top of four navigation stacks, the orchestrator nodes are executed.
Those are providing navigation stacks with goals and trigger apple gathering.

1. Run the first navigation stack with `Rviz` param set to `True`:
```bash
ros2 launch o3de_kraken_nav navigation_multi.launch.py namespace:=apple_kraken_rusty_1 rviz:=True
```

2. Run the navigation stack for the rest of the robots (in separate terminals):
```bash
ros2 launch o3de_kraken_nav navigation_multi.launch.py namespace:=apple_kraken_shiny_2 rviz:=False
ros2 launch o3de_kraken_nav navigation_multi.launch.py namespace:=apple_kraken_rusty_3 rviz:=False
ros2 launch o3de_kraken_nav navigation_multi.launch.py namespace:=apple_kraken_shiny_4 rviz:=False
```

3. Run the orchestration nodes for all the robots (in separate terminals):
```bash
ros2 run o3de_kraken_orchestration kraken_orchestration_node --ros-args -p robot_name:=apple_kraken_rusty_1 -p spawn_line:=line1
ros2 run o3de_kraken_orchestration kraken_orchestration_node --ros-args -p robot_name:=apple_kraken_shiny_2 -p spawn_line:=line2
ros2 run o3de_kraken_orchestration kraken_orchestration_node --ros-args -p robot_name:=apple_kraken_rusty_3 -p spawn_line:=line3
ros2 run o3de_kraken_orchestration kraken_orchestration_node --ros-args -p robot_name:=apple_kraken_shiny_4 -p spawn_line:=line4
```
