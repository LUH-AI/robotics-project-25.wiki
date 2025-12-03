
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
conda activate env_isaaclab
```
In here you can simply type `isaacsim` to start the program. 
Alternatively you can execute the following command in order to start IsaacSim with a simple World & Go2 robot set up 
```bash
cd ~/robo_project/robotics-project-25/isaac_sim/robotics_project_25/source/robotics_project_25/robotics_project_25/tasks/direct/robotics_project_25 && \
python test_new_script.py
```
See the file `~/robo_project/robotics-project-25/isaac_sim/robotics_project_25/source/robotics_project_25/robotics_project_25/tasks/direct/robotics_project_25/test_new_script.py` for implementation details 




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
