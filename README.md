### Mohamed Eyad
 
Robotics software engineer working with ROS 2. I build the software between a robot's sensors and its motors: perception, control and planning, tested in simulation and packaged so others can run it.
 
MSc Robotics Engineering, University of Genova; thesis at ETH Zurich (SCAI Lab) on real-time multimodal sensing with ROS 2. Open to junior robotics software roles in Europe and to freelance ROS 2 work.
 
<p align="center">
  <a href="https://github.com/mohamedeyaad/g1-walk-sim2sim"><img src="g1-walk.webp" width="224" height="168" alt="Unitree G1 walking policy running in MuJoCo"></a>
  <a href="https://github.com/mohamedeyaad/aruco_visual_servoing"><img src="rosbot-servoing.webp" width="224" height="168" alt="Camera view from a Husarion ROSbot 2 turning to an ArUco marker and centering it"></a>
  <a href="https://github.com/mohamedeyaad/ros2-plansys2-aruco-explorer"><img src="plansys2-mission.webp" width="168" height="168" alt="RViz map of the robot following its planned path during a PlanSys2 mission"></a>
  <a href="https://mohamedeyaad.github.io/pages/robusta.html"><img src="robusta.webp" width="126" height="168" alt="Robusta, a three-tier service robot, driving across a tiled floor"></a>
  <br>
  <sub>G1 walking policy in MuJoCo · ROSbot 2 camera view centering an ArUco marker (real robot)<br>PlanSys2 mission in RViz (Gazebo simulation, sped up) · Robusta, built in a 2022 team project (real robot)</sub>
</p>
 
#### Projects
 
- **Humanoid walking policy: RL training to ROS 2 nodes, in simulation.**
  [g1-walk-sim2sim](https://github.com/mohamedeyaad/g1-walk-sim2sim): solo project, Python. A Unitree G1 walking policy trained with PPO in MuJoCo Playground, exported to ONNX and run sim-to-sim in CPU MuJoCo at 50 Hz, as separate policy and simulator ROS 2 nodes. One `docker compose up`; CI runs a walk test on every push. The policy fell with 40 ms of action delay; fine-tuning with delay randomization removed the falls up to 60 ms in all 3 seeds, at the cost of walking 6–12% slower than commanded. Not hardware-ready: no Unitree SDK bridge or safety layer. [90-second video](https://youtu.be/H-Zr9YOG1nA).
- **Perception-to-motion loop, in Gazebo and on a real ROSbot 2.**
  [aruco_visual_servoing](https://github.com/mohamedeyaad/aruco_visual_servoing): ArUco detection, a state machine and proportional control in ROS 2 Jazzy and Gazebo Harmonic; the same control logic then ran on a Husarion ROSbot 2. [Real-robot video](https://youtu.be/kGFVGT41RqY).
- **A ROS 2 sensor driver.**
  Pupil Labs Neon eye-tracker driver for ROS4Healthcare: gaze, eye events, IMU and scene video. [Pull request #22](https://github.com/ros-healthcare/ros4healthcare/pull/22), in review.
- **Task-level autonomy.**
  [ros2-plansys2-aruco-explorer](https://github.com/mohamedeyaad/ros2-plansys2-aruco-explorer): PDDL planning with PlanSys2, three C++ action executors (move, survey, take picture) and Nav2, in Gazebo. A two-phase mission: survey waypoints, then visit markers in ID order. Simulation only. [Video](https://www.youtube.com/watch?v=UrN_7yXdufQ).
- **A service robot designed and built in a team.**
  [Robusta](https://mohamedeyaad.github.io/pages/robusta.html): a 2022 team course project, a mobile robot for serving in coffee shops. Jetson Nano, RPLidar, an STM32 running PID wheel control, and ROS 1 with Gmapping and the Navigation Stack; odometry fuses a BNO055 IMU with the wheel encoders. The built robot mapped a real room with Hector SLAM; navigation and the full service cycle were tested in Gazebo. I worked across the build: mechanical CAD, electronics, simulation and ROS software.
- **Wearable gait sensing.**
  [Step-Scope](https://github.com/mohamedeyaad/Step-Scope): a 2023 team course project, a smart insole prototype (5 force sensors, 2 IMUs) for relative plantar pressure and rule-based gait phases. In 2026 I ported the PC-side software from ROS 1 to ROS 2 Jazzy and added CI and a demo mode that replays a 2023 recording. The port is checked against that recording only, not on the insole.
- **When does synthetic data help? A controlled study.**
  [fewshot-gaussian-splatting](https://github.com/mohamedeyaad/fewshot-gaussian-splatting): adding diffusion-generated views to few-shot 3D Gaussian Splatting, over 242 runs with 3 seeds and a fixed held-out set. With 5 real views, outpainted views helped slightly (up to +0.29 dB PSNR). By 20 real views, they hurt (down to −0.98 dB).
 
#### Now
 
Working on motion imitation for humanoids in MuJoCo, building on the G1 walking project.
 
#### Stack
 
ROS 2 (Jazzy), Python, C++, Linux, Docker, GitHub Actions, Gazebo, MuJoCo, Nav2, PlanSys2, OpenCV, ONNX Runtime, JAX, PyTorch
 
#### Contact
 
[Portfolio](https://mohamedeyaad.github.io) · [LinkedIn](https://www.linkedin.com/in/mohamed-eyad-b73404191) · mooeyad@gmail.com
 
