<h1 align="center">Francesco Marani</h1>

<p align="center">
  <img src="https://github.com/user-attachments/assets/220b0e06-b50c-4c44-a409-171289620bfb" height="60" alt="TU Delft">&nbsp;&nbsp;&nbsp;
  <img src="https://github.com/user-attachments/assets/4ea709bc-6594-4c5a-907b-bf7c4cfc634d" height="60" alt="Politecnico di Milano">&nbsp;&nbsp;&nbsp;
  <img src="https://github.com/user-attachments/assets/9b132ee6-00ac-48c3-b015-bb2f430b7980" height="60" alt="Formula Student Team Delft">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/francesco-marani-/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTEgOGg1djE1SDF6TTMuNSAxYTIuNyAyLjcgMCAxIDEgMCA1LjQgMi43IDIuNyAwIDAgMSAwLTUuNHpNOSA4aDQuN3YyYy44LTEuNCAyLjQtMi40IDQuNi0yLjQgNC41IDAgNS4yIDMgNS4yIDYuOFYyM2gtNXYtNy42YzAtMS44IDAtMy44LTIuNC0zLjhTMTQgMTMuNCAxNCAxNS4zVjIzSDl6Ii8%2BPC9zdmc%2B" alt="LinkedIn"></a>
  <a href="https://github.com/francescomarani/francescomarani/blob/main/CV_Marani_Francesco.pdf"><img src="https://img.shields.io/badge/CV-24292F?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTUgMWg5djdoN3YxNUg1ek0xNiAxbDUgNWgtNXoiLz48L3N2Zz4%3D" alt="CV"></a>
  <a href="mailto:francesco.marani7@gmail.com"><img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail"></a>
</p>

I'm an MSc Robotics student at **TU Delft**, with a BSc in Automation and Control Engineering from **Politecnico di Milano**. I lead the autonomous software of the race car at **Formula Student Team Delft**.

I work on the software of autonomous vehicles and robots: perception, state estimation, planning, control and simulation. My projects go from model predictive control to robot manipulation and imitation learning. I also build hardware: a 6-axis robotic arm, an FPV quadcopter and a Tesla coil.

## Experience

**Chief Autonomous Software**, *Formula Student Team Delft, 2026 – present*  
I lead 8 engineers who develop the driverless system of a Formula Student race car.

**Research project**, *Politecnico di Milano, 2024 – 2025*  
Data-driven predictive control of a ball-balancing Stewart platform, in simulation.

## Projects

- **[MPC Pick-and-Place for a Mobile Manipulator](https://github.com/francescomarani/albert-mobile-manipulator)**: Carries a bottle across a bar, from one table to another. I formulated the MPC and wrote the RRT and RRT\* planners. With RRT\* it made 42 deliveries out of 42.  
  *Python · MPC · RRT\* · PyBullet*

- **[MPC for Vehicle Yaw Stability](https://github.com/francescomarani/vehicle-yaw-stability-mpc)**: An MPC that keeps a car from spinning in a swerve at 100 km/h. It cuts the yaw-rate error by 76% compared to no control and beats both PD and LQR. I designed the control approach and formulated the MPC.  
  *MATLAB · Simulink · MPC · ACADO*

- **[Autonomous Greenhouse Inspection Robot](https://github.com/francescomarani/rosie-greenhouse-robot)**: Explores an unknown greenhouse, builds its own map and inspects the flower boxes with a camera on its arm. I developed the localisation, with an extended Kalman filter, and the arm motions.  
  *ROS 2 · Nav2 · MoveIt 2 · YOLO*

- **[Point-Cloud Obstacle Avoidance for a Mobile Robot](https://github.com/francescomarani/mirte-self-driving)**: Finds barrels in the point cloud of a depth camera, steers between them and stops for people. Five test drives, no barrel touched.  
  *ROS 2 · C++ · PCL · Gazebo*

- **[Haptic Guidance for Robot Learning from Demonstration](https://github.com/francescomarani/haptic-teaching)**: Learns a path from hand demonstrations while a haptic device guides the person. With six people, the best guidance cut the workload from 68 to 14 out of 100.  
  *Gaussian Processes · Haply · Python*

- **[3D Pedestrian Detection with Camera, LiDAR and Radar](https://github.com/francescomarani/pedestrian-detection-3d)**: Finds pedestrians in the camera image and measures where they stand with LiDAR and radar.  
  *YOLOv4 · sensor fusion · Python*

- **[Vision-Based Imitation Learning for Object Collection](https://github.com/francescomarani/duck-imitation-learning)**: Learned to collect rubber ducks by copying how a person drives, using only a small camera image. It picks up 94% of the ducks in rooms it was not trained on.  
  *Python · imitation learning · scikit-learn · MiniWorld*

- **[System Identification of a DC Motor](https://github.com/francescomarani/dc-motor-identification)**: Predicts the speed of a real motor from its voltage, with a model built from 14 recorded tests. It follows the measured speed with an average fit of 91.5%.  
  *MATLAB · System Identification Toolbox · Python*

- **[Multi-Drone Routing with Mixed-Integer Optimization](https://github.com/francescomarani/multi-drone-routing)**: Plans the routes of four drones that measure every point of a building and come back as early as possible. On a house the plan is proven to be the best possible one, and on a tower with 696 points it is within 7% of it.  
  *Python · mixed-integer programming · simulated annealing · Python-MIP*

## Tools

<table>
  <tr><td><b>Languages</b></td><td>Python · C++ · C · MATLAB · Java</td></tr>
  <tr><td><b>Robotics &amp; Simulation</b></td><td>ROS 2 · Nav2 · MoveIt 2 · Gazebo · RViz · Foxglove · PyBullet · MuJoCo · Pinocchio</td></tr>
  <tr><td><b>Control &amp; Optimization</b></td><td>Simulink · CasADi · acados · ACADO</td></tr>
  <tr><td><b>Perception &amp; SLAM</b></td><td>PCL · Open3D · OpenCV · YOLO · g2o</td></tr>
  <tr><td><b>Machine Learning</b></td><td>PyTorch · TensorFlow/Keras · scikit-learn · JAX</td></tr>
  <tr><td><b>Development &amp; Tools</b></td><td>Git · Linux · Docker · GitHub Actions</td></tr>
</table>
