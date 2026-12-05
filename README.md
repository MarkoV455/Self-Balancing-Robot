#  Self-Balancing Robot: Hardware & Interactive Web Simulation

This repository contains the complete source code, hardware documentation, and interactive web simulation for a two-wheeled self-balancing robot. 

Built as a practical exploration of **control theory**, **sensor fusion**, and **real-world robotics challenges**, this project goes beyond a simple tutorial by documenting the physical limitations (power delivery, motor deadbands, and center of gravity) encountered when moving from a tethered test to a free-standing robot.

##  Demo

<p align="center">
  <!-- REPLACE 'robot_balancing.gif' WITH YOUR ACTUAL GIF FILE NAME -->
  <img src="images/robot_gif.gif" width="500">
  <br>
  <i>Watch the PID controller stabilize the robot</i>
</p>

##  Key Features

*   **Physical Build:** A low-cost, 3D-printed chassis powered by an Arduino Uno, MPU6050 (IMU), and an MX1508 dual H-bridge motor driver.
*   **Sensor Fusion:** Utilizes a Complementary Filter to fuse accelerometer and gyroscope data for a stable, drift-free tilt angle.
*   **PID Control:** A custom-written PID loop in C++ to keep the inverted pendulum balanced.
*   **Interactive Web App:** A browser-based simulation (HTML/JS) with live sliders for `Kp`, `Ki`, and `Kd`, allowing users to visualize how PID tuning affects the robot's stability in real-time.
*   **Research-Oriented:** Designed to serve as the foundation for a formal research paper on practical PID tuning and the physics of inverted pendulums.

##  Hardware Architecture

*   **Microcontroller:** Arduino Uno
*   **IMU:** MPU6050 (I2C communication)
*   **Motor Driver:** MX1508 (Dual H-Bridge)
*   **Actuators:** 2x TT DC Gear Motors (with wheels)
*   **Power:** 9V battery pack (Arduino) + 6V battery pack (Motors)
*   *Note: A common ground is strictly required between the batteries, driver, and Arduino.*

<p align="center">
  <img src="images/Robot1.jpg" width="400">
  <br>
  <i>Figure 1: The physical self-balancing robot prototype.</i>
</p>
<p align="center">
  <img src="images/Robot2.jpg" width="400">
  <br>
  <i>Figure 2: The physical self-balancing robot prototype (Top view).</i>
</p>
<p align="center">
  <img src="images/wiring_2.webp" width="600">
  <br>
  <i>Figure 3: System wiring and connection schematic.</i>
</p>

##  The Engineering Journey (Why this project is unique)

Getting a robot to balance on a desk while tethered to a USB cable is easy. Getting it to balance on its own is hard. This repository documents several critical "real-world" hurdles:
1.  **The "USB Leash" Effect:** Discovered that the USB cable was physically damping the fall, masking severe power delivery issues.
2.  **Voltage Sag & Motor Deadbands:** Addressed brownouts and motor stalling by tuning the minimum PWM output and adding filter capacitors.
3.  **Center of Gravity:** Demonstrated how shifting heavy battery packs closer to the wheel axle drastically slows the angular acceleration, making the PID controller's job significantly easier.

##  Interactive Web Simulation

**[Launch the Self-Balancing Robot Lab](https://markov455.github.io/Self-Balancing-Robot/simulation/)**

To make PID tuning accessible and educational, this project includes a web-based simulator. 
*   Adjust `Kp`, `Ki`, and `Kd` in real-time.
*   Watch how a high `P` value causes violent oscillation, while the right `D` value acts as a shock absorber to stabilize the system.
*   Perfect for students learning control theory.

##  Getting Started (Physical Build)

1. Wire the components according to the schematic in the `/image/wiring_2` folder.
2. Open the `Self_Balancing_Robot.ino` file in the Arduino IDE.
3. Install the `MPU6050_tockn` library via the Library Manager.
4. Upload the code. **Keep the robot perfectly still during the initial gyro calibration phase.**
5. Adjust `Kp` and `Kd` in the code until the robot balances.

##  Future Work & Research

This repository is actively being developed alongside a research paper. Future iterations will include:
*   Implementing an **LQR (Linear Quadratic Regulator)** controller for comparison against PID.
*   Adding **wheel encoders** to enable position tracking and speed control (preventing the robot from drifting away).
*   Formal mathematical modeling of the system's dynamics.

##  License
This project is open-source and available under the [MIT License](LICENSE).
