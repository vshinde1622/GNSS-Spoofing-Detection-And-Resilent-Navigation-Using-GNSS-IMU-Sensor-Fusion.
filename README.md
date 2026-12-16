#Title:-GNSS Spoofing Detection And Resilent Navigation Using GNSS And IMU Sensor Fusion.

Project Status:- Ongoing Development.

1.Project Overview:-

This project focuses on developing a navigation systym that can identify unreliable or potentially spoofed Global Navigation Satellite Systym (GNSS) data and improved navigation reliability using an Inertial Measurement Unit (IMU).
The proposed systym uses an ESP32 microcontroller and an MPU6050 IMU.It aims to compare satellite based navigation information with inertial sensor measurement to identify inconsistencies and support navigation when GNSS information becomes unreliable.

2.Problem Statement:-

GNSS-based navigation systems can be affected by spoofing attacks, in which misleading satellite-like signals cause a receiver to calculate an incorrect position or velocity.
Such misleading information can affect navigation accuracy and system reliability.
This project aims to explore a method of detecting suspicious GNSS information and using GNSS–IMU sensor fusion to support more reliable navigation.

3.Proposed Systym:-

The proposed system consists of three main components:
- ESP32: Main microcontroller responsible for processing sensor data.
- NEO-M8N GNSS Module: Receives satellite navigation data.
- MPU6050 IMU: Measures acceleration and angular velocity.
The system will analyse the relationship between GNSS and IMU measurements. Inconsistent measurements may indicate unreliable GNSS information. Sensor fusion techniques, including a Kalman filter, will be explored to improve navigation estimates.

4.Hardware Components:-

- ESP32 Devlopment Board.
- NEO-M8N GNSS Module.
- MPU6050 IMU.
- GNSS Antenna.

5.Current Development Status:-

Implemented
- ESP32 development environment setup.
- MPU6050 communication and initial sensor readings.
- NEO-M8N serial data reception and initial outdoor testing.

In Progress
- Reliable GNSS positioning and data collection.
- GNSS and IMU data integration.
- Development of spoofing detection logic.

Planned
- Kalman filter implementation.
- GNSS anomaly detection and evaluation.
- Resilient navigation when GNSS data is unreliable.
- Experimental testing and performance evaluation.

6.Technologies Used:-
- ESP32
- Embedded C/C++
- Arduino IDE
- GNSS
- IMU
- Sensor Fusion
- Kalman Filtering

7.Applications:-
- Unmanned Aerial Vehicles (UAVs)
- Autonomous navigation systems
- Aerospace navigation
- Robotics
- Navigation systems requiring GNSS reliability

8. Project Objectives:-

- Study GNSS spoofing and its effects on navigation.
- Acquire GNSS and IMU sensor measurements.
- Develop a method to identify suspicious GNSS data.
- Explore sensor fusion for improved navigation estimates.
- Evaluate the system through experimental testing.

9. Future Work:-
The next development stages will focus on implementing GNSS anomaly detection, integrating GNSS and IMU measurements, developing the sensor fusion algorithm and evaluating the navigation performance under different conditions.

10. Project Status:-
This repository documents the ongoing development of the project, including hardware implementation, software development, experiments, observations and final results.
