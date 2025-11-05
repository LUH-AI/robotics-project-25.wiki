## Techstack
- Robot Interaction
  - [ROS2](https://docs.ros.org/en/foxy/index.html): Interaction between our Agent and the Robot
- Pathfinding
  - [NAV2](https://github.com/LUH-AI/robotics-project-25/wiki/Technical-Overview-of-Robotic-Autonomy-Stacks/_edit#nav2--path-planning-and-motion-control): Pathfinding Environment, building a Behaviour Tree.
- RL Agent:
  - [StableBaseline3](https://stable-baselines3.readthedocs.io/en/master/guide/algos.html): RL Agent implementation.
  - [Gym](https://gymnasium.farama.org/): Environment to train the Agent in.
  - [IsaacLab](https://developer.nvidia.com/isaac/lab): Simulation of the Environment (compatible with Gym Envs)
  - Exploration
    - [Frontier-Based Exploration](https://github.com/LUH-AI/robotics-project-25/wiki/Technical-Overview-of-Robotic-Autonomy-Stacks/_edit#exploration--frontier-based-exploration): ROS2 Exploration module.
    - Intrinsic Rewards:
      - Go-Explore (link to [paper](https://arxiv.org/pdf/1901.10995))
      - 
- Input to Agent
  - [Visual SLAM](https://github.com/LUH-AI/robotics-project-25/wiki/Technical-Overview-of-Robotic-Autonomy-Stacks/_edit#slam--lidar-visual-and-point-cloud-approaches): Building a RTAB-Map (Point Cloud) from Image inputs.




### SLAM – LiDAR, Visual, and Point Cloud Approaches

Simultaneous Localization and Mapping (SLAM) addresses two coupled problems: estimating the robot’s pose while simultaneously building a map of the environment. For the Go2 EDU, several SLAM methods can be applied depending on the available sensors.

**LiDAR SLAM using the L1 Sensor**
The Go2 EDU includes the L1 4D LiDAR, which provides 3D point clouds. For standard 2D navigation, this data is projected onto a horizontal plane (using tools such as `pointcloud_to_laserscan`) and processed by `slam_toolbox`. The algorithm performs scan matching and graph optimization to produce a 2D occupancy grid and continuously estimate the robot’s pose. It publishes `/map`, `/odom`, and `/tf` transforms. LiDAR-based SLAM is robust and independent of lighting conditions or surface textures.
* https://sayantani-bhattacharya.github.io/posts/quadruped-fleet/
* https://www.youtube.com/watch?v=HLEDBnuZWu8

**Visual SLAM (Camera-Based)**
Visual SLAM relies on image sequences to estimate motion and reconstruct the environment. It uses feature-based or direct methods (for example, `vslam` from Isaac ROS, ORB-SLAM2/3, or RTAB-Map RGBD). These detect visual features between consecutive frames, triangulate their 3D positions, and compute the camera’s trajectory. The Go2 EDU’s front camera is monocular, so an additional scale reference is needed from IMU or odometry data. Visual SLAM performs best in textured and well-lit environments.
* https://medium.com/@kabilankb2003/visual-slam-in-nvidia-isaac-sim-with-jetson-orin-nano-enabling-hardware-in-the-loop-for-real-world-517f401bc155
* https://youtu.be/afNVwoX_zd0?t=65

**Point Cloud SLAM (3D SLAM)**
For complete 3D mapping, SLAM systems such as LIO-SAM or FAST-LIO2 can be used. These algorithms fuse LiDAR and IMU data to generate a full six-degree-of-freedom (6D) pose estimate and a 3D map representation. While 3D SLAM is computationally intensive, it produces high-fidelity results. The 3D output can be reduced to a 2D occupancy map for use by Nav2.
* https://h-naderi.github.io/projects/1-slam
---

### Nav2 – Path Planning and Motion Control

Nav2 (Navigation 2) is the high-level planning and navigation framework in ROS 2. It integrates mapping, localization, and path execution into a unified system. Input data includes the global map from SLAM, the robot’s current pose from `/tf`, and target goals (`PoseStamped`).

The system is composed of several functional servers:

* **Planner Server:** generates global paths (e.g., Smac Hybrid-A*).
* **Controller Server:** computes real-time velocity commands (e.g., Regulated Pure Pursuit).
* **Recovery Server:** performs automatic recovery behaviors (clear costmap, spin, etc.).
* **Costmaps:** represent obstacles using LiDAR or projected scans (`voxel_layer` or `obstacle_layer`).

Nav2 sends `Twist` messages on `/cmd_vel`, which are translated by the Unitree control stack into legged motion commands. This separation keeps high-level path planning independent from the robot’s gait or balance controller.
* https://www.youtube.com/watch?v=KDMI70BuDs0
* https://github.com/h-naderi/unitree-go2-slam-nav2
* https://youtu.be/1jlpu-zfNac?t=54
---

### Exploration – Frontier-Based Exploration

Exploration refers to autonomous discovery of unknown space. ROS 2 provides modules such as **m-explore-ros2** or **explore_ros2** for this purpose. These nodes analyze the occupancy grid, identify frontiers (boundaries between known and unknown cells), and generate exploration targets.

Each target is published as a `PoseStamped` goal to the `NavigateToPose` action server in Nav2. Nav2 then plans and executes a path to the target and reports completion. The exploration node continuously generates new targets until the map is fully explored. This division of labor allows Nav2 to focus solely on navigation while the exploration node handles target selection.

* https://github.com/robo-friends/m-explore-ros2
* Alternative: SOTA exploration for drones with a port for the go2! https://github.com/Zhefan-Xu/NavRL
* From the same author: https://github.com/Zhefan-Xu/isaac-go2-ros2
---

### YOLO – Visual Object Detection and Navigation Integration

The Go2’s front camera can be used for real-time object detection through YOLO-based networks (e.g., `yolov8_ros2`). YOLO subscribes to `/camera/image_raw` and publishes detection results as `vision_msgs/Detection2DArray`, including class labels, bounding boxes, and confidence values.

To integrate object detection into navigation, a dedicated ROS 2 node processes these YOLO outputs and converts detections into navigation goals:

1. The node subscribes to `/detections` (YOLO output) and identifies the object’s direction in the image frame.
2. It converts the direction into a world-frame vector (e.g., using the `map` or `odom` frame) and searches along that ray for a free space position in the costmap.
3. This position is converted into a `PoseStamped` message and sent to Nav2’s `NavigateToPose` action server.
4. Nav2 plans and executes the motion to reach the object.

If no object is detected, navigation goals are supplied by the exploration module. When a detection occurs, the YOLO-driven node temporarily overrides the exploration goals to move the robot toward the detected object. This structure maintains full modularity within the ROS 2 architecture, allowing perception, planning, and control to remain independent yet interoperable.

* https://www.einfochips.com/blog/amr-reorientation-the-power-of-yolov8-and-ros2-for-precise-object-detection-and-tracking/
---


### Grounding DINO – Concept-Aware Open-Set Object Detection

Grounding DINO is an open-set object detection model that combines visual understanding with natural language prompts. Unlike YOLO, which requires fixed, pre-trained object classes, Grounding DINO can detect arbitrary objects described by text inputs. This means commands like “find a person wearing a hat” or “locate a pullover” are understood semantically, even if such specific combinations were never part of the training data.

Technically, Grounding DINO extends DINOv2’s visual transformer backbone with a cross-modal attention mechanism that fuses image embeddings and text embeddings. It performs phrase grounding: mapping linguistic concepts directly to visual regions in an image. This allows for flexible object search without retraining and supports compositional queries that go beyond class labels.

In a robotics pipeline, Grounding DINO can replace or augment YOLO by generating object detections from text-based goals. These detections can then be converted into navigation targets using the same Nav2 integration process. The advantage is higher generalization and adaptability in open-world environments where predefined object categories are insufficient.

* [https://github.com/IDEA-Research/GroundingDINO](https://github.com/IDEA-Research/GroundingDINO)
* [https://arxiv.org/abs/2303.05499](https://arxiv.org/abs/2303.05499)
* https://blog.roboflow.com/grounding-dino-zero-shot-object-detection/

