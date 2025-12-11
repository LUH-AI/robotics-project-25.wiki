
# Overview

## Current TODO
- Get familiar with Visual SLAM & how to use it
- Write out Simulation World
- ... 

## usda_files
USDA Files are a environment/World defined via the visual editor of IsaacSim. 
These can be loaded and used for the simulation / training environment. 


(Attempt to generate isaasim actiongraphs.
actiongraphs: manualy map robot input/output to ros2)

-----

## Find out git repo at: 
`~/robo_project/robotics-project-25`

----

## Start Isaacsim (5.1) (Conda Environment)
Isaacsim/lab is installed via `pip` in a Conda environment (see <https://isaac-sim.github.io/IsaacLab/main/source/setup/installation/pip_installation.html>).
To start the environment run:
```bash
conda activate env_isaaclab3
```
In here you can simply type `isaacsim` to start the program. 
Alternatively you can execute the following command in order to start IsaacSim with a simple World & Go2 robot set up 
```bash
cd /home/rlproject25/robo_project/test_some_stuff/isaaclab_own_project_test/TestOwnIsaaclabProject/source/TestOwnIsaaclabProject/TestOwnIsaaclabProject/tasks/direct && \
python test_script2.py
```
See the file `/home/rlproject25/robo_project/test_some_stuff/isaaclab_own_project_test/TestOwnIsaaclabProject/source/TestOwnIsaaclabProject/TestOwnIsaaclabProject/tasks/direct/tests_script2.py` for implementation details 



## Visualize topic in rviz2
1. Type in terminal `rviz2`
2. In the bottom right select `Add`, go to `By Topic` and select whatever topic you would like to visualize.
3. Set the `Fixed Frame` in the Global Options to the `fixed_frame` of the Topic (e.g. `world`).


## Start VISUAL SLAM ROS
See <https://nvidia-isaac-ros.github.io/v/release-3.2/repositories_and_packages/isaac_ros_visual_slam/isaac_ros_visual_slam/index.html>
(We are using verison 3.2; Select at the bottom left of the Docs-page)

Start container: 
```bash
cd ${ISAAC_ROS_WS}/src/isaac_ros_common && \
   ./scripts/run_dev.sh
```

If a command does not work in here, maybe install 
```base
sudo apt-get install -y ros-humble-isaac-ros-visual-slam
```
and 
```base
sudo apt-get install -y ros-humble-isaac-ros-examples ros-humble-isaac-ros-realsense
```

## Alternative: RTAB Map
```
cd /home/rlproject25/robo_project/test_some_stuff/go2-slam-nav/src; 
source ../../rslidar_sdk/install/local_setup.bash;
source ../../rslidar_sdk/install/local_setup.bash;
source ../../rslidar_sdk/install/local_setup.bash;
```

Start via: 
``` 
ros2 launch go2_slam_nav rtab_lidar.launch.py
```


## Current Focus: `unitree_go2_nav`
Repo: <https://github.com/Sayantani-Bhattacharya/unitree_go2_nav>

*Build:*

See 
<https://github.com/Sayantani-Bhattacharya/unitree_ros2/tree/1b3b20c626f881d910046c1452aeb47b24cac752>

and follow Steps under *2. Compile cyclone dds*.

### Creating publishers in python
https://stackoverflow.com/questions/74976911/create-an-odometry-publisher-node-in-python-ros2
https://docs.omniverse.nvidia.com/extensions/latest/ext_replicator/custom_writer.html
