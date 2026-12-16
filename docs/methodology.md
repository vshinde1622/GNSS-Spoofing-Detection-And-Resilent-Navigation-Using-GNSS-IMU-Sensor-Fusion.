Project Methodology:-

1. System Overview

The proposed system uses an ESP32 microcontroller to acquire and process data from a NEO-M8N GNSS module and an MPU6050 Inertial Measurement Unit (IMU).
The system will analyse both sources of information to investigate GNSS anomalies and support more reliable navigation through sensor fusion.

2. Hardware Integration

The hardware consists of:

- ESP32 Development Board
- NEO-M8N GNSS Module
- MPU6050 IMU
- GNSS Antenna

The GNSS module provides satellite-based positioning information, while the MPU6050 provides acceleration and angular velocity measurements.
The ESP32 acts as the central processing unit and interfaces with both sensors.

3. Data Acquisition

The GNSS module communicates with the ESP32 through serial communication and provides navigation information through NMEA messages.
The MPU6050 communicates through the I2C interface and provides accelerometer and gyroscope readings.
Both sensor outputs will be collected and prepared for further processing.

4. GNSS Anomaly Detection

The acquired GNSS information will be analysed to identify suspicious changes or inconsistencies.
The detection approach will investigate the relationship between GNSS positioning changes and the motion measurements obtained from the IMU.
Selected abnormal conditions will be used to evaluate the detection logic.

5. GNSS–IMU Sensor Fusion

Sensor fusion combines measurements from different sensors to obtain a more useful estimate of system motion.
A Kalman filter will be explored to integrate GNSS measurements with inertial sensor data.
The filter will use sensor measurements and a motion model to estimate navigation states while accounting for measurement uncertainty.

6. Resilient Navigation

When GNSS measurements are identified as unreliable, the system will investigate using inertial measurements to support short-term navigation estimates.
When reliable GNSS measurements are available, they can help correct accumulated inertial estimation errors.

7. Testing and Performance Evaluation

The developed system will be evaluated through experiments involving:

- GNSS data reception and positioning.
- IMU measurement accuracy and consistency.
- Detection of selected abnormal GNSS conditions.
- GNSS–IMU sensor fusion performance.
- Navigation behaviour during unreliable GNSS measurements.

The experimental results will be documented to identify the performance, limitations and possible improvements of the system.

8. Development Status

The hardware interfacing and initial sensor communication have been tested. GNSS positioning, anomaly detection, sensor fusion and resilient navigation remain under development and will be validated through subsequent experiments.
