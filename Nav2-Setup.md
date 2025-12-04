# Setup
We used the following repo with the related submodule for the nav2 integration.
- Main repo: https://github.com/Sayantani-Bhattacharya/unitree_go2_nav/tree/main
- Submodule: https://github.com/Sayantani-Bhattacharya/unitree_ros2/tree/1b3b20c626f881d910046c1452aeb47b24cac752

Since there were problems, we had to make some changes that are listed here. For everything else we could follow the readme. This is wip, please add problems and fixes.

### Changes in main repo
Add an `world/` folder under `~/Desktop/IsaacSim-ros_workspaces/humble_ws/src/navigation/unitree_go2_nav/go2_description/`


### Changes in the submodule
Here we are working in the `~/Desktop/IsaacSim-ros_workspaces/humble_ws` directory.   
Exclude cyclonedds when compiling unitree_go and unitree_api packages   
```bash
source /opt/ros/foxy/setup.bash # source ROS2 environment
colcon build --packages-skip cyclonedds cyclonedds_cpp rmw_cyclonedds_cpp # Compile packages in the workspace
```