Introduction:-

1. Background

Global Navigation Satellite Systems (GNSS) are widely used to determine the position, velocity and time of a receiver. These systems are important in aviation, maritime navigation, transportation, defence and autonomous systems.
However, GNSS signals are relatively weak when they reach Earth and can be vulnerable to interference and intentional attacks. One such threat is GNSS spoofing.

2. GNSS Spoofing

GNSS spoofing is an attack in which misleading signals are transmitted to a GNSS receiver to manipulate the navigation information it calculates.
Unlike ordinary signal loss, spoofing can cause a receiver to produce incorrect positioning information while appearing to operate normally.
This creates a potential risk for navigation systems that depend entirely on satellite-based positioning.

3. Role of IMU in Navigation

An Inertial Measurement Unit (IMU) measures physical motion using sensors such as accelerometers and gyroscopes.
Unlike GNSS, an IMU does not depend on satellite signals. It can provide motion measurements even when satellite positioning is unavailable.
However, inertial measurements accumulate errors over time. Therefore, combining GNSS and IMU measurements can help improve navigation estimates.

4. Motivation

The increasing use of drones, autonomous vehicles and advanced navigation systems creates a need for reliable positioning methods.
A system that can identify suspicious GNSS information and use additional sensor measurements may improve navigation reliability during GNSS disturbances.

5. Project Approach

This project explores GNSS spoofing detection and resilient navigation using GNSS–IMU sensor fusion.
An ESP32 microcontroller is used to interface with a NEO-M8N GNSS module and an MPU6050 IMU.
The proposed approach involves analysing GNSS and IMU measurements, identifying inconsistencies and exploring sensor fusion techniques such as Kalman filtering.
The objective is to develop and experimentally evaluate a system that can detect potentially unreliable GNSS information and support navigation using inertial measurements.
