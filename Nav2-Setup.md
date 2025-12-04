# Used git repos
- Main repo: https://github.com/Sayantani-Bhattacharya/unitree_go2_nav/tree/main
- Submodule: https://github.com/Sayantani-Bhattacharya/unitree_ros2/tree/1b3b20c626f881d910046c1452aeb47b24cac752

### Changes in the submodule
Exclude cyclonedds when compiling unitree_go and unitree_api packages   
```bash
source /opt/ros/foxy/setup.bash # source ROS2 environment
colcon build --packages-skip cyclonedds cyclonedds_cpp rmw_cyclonedds_cpp # Compile packages in the workspace
```