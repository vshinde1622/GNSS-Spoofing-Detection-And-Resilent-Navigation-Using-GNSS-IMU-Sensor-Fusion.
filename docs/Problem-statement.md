Problem Statement:-

Global Navigation Satellite Systems (GNSS) are widely used for accurate positioning and navigation. However, GNSS receivers are vulnerable to spoofing attacks, in which counterfeit signals can mislead receivers and produce incorrect navigation information.

A navigation system that relies only on GNSS may continue using manipulated positioning data without immediately recognizing that the information is unreliable.

Therefore, there is a need for a navigation approach that can identify suspicious GNSS measurements and use additional sensor information to improve reliability.

This project aims to develop a GNSS spoofing detection and resilient navigation system using GNSS–IMU sensor fusion. By integrating a NEO-M8N GNSS receiver and an MPU6050 IMU through an ESP32 microcontroller, the system will explore the detection of inconsistencies between satellite-based positioning and inertial measurements.

The proposed approach will investigate how unreliable GNSS information can be identified and how inertial measurements can support navigation when GNSS data is unavailable or suspected to be manipulated.
