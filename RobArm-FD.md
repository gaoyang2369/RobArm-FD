# RobArm-FD

# RobArm-FD: A Dataset for Industrial Robot Fault Diagnosis Across Multiple Operating Conditions

### 1. Dataset Overview

RobArm-FD is a multidimensional time-series dataset designed for fault diagnosis tasks in industrial robots under various operating conditions. The data is collected from a six-axis industrial robot experimental platform. The platform communicates with the robot’s low-level controller, PLC, or servo drive system via industrial communication protocols to directly read the command and feedback states of each joint axis during operation.

This dataset is designed for fault diagnosis and cross-condition generalization research on industrial robots under different motion trajectories and load conditions. The data sampling frequency is 25 Hz. Each sample point contains 36-dimensional operational state variables, corresponding to six types of command/feedback signals across the six joint axes.

The dataset includes 7 categories of healthy/failure states:

| Label ID | Category Name             | Fault Location | Fault Type                   | Description                                                  |
| -------- | ------------------------- | -------------- | ---------------------------- | ------------------------------------------------------------ |
| 0        | Normal                    | -              | Normal                       | The robot is operating without faults                        |
| 1        | J3 Transmission Looseness | J3             | Loose transmission chain     | J3 Shaft Drive Chain Looseness Failure Scenario              |
| 2        | J3 High Current           | J3             | Bearing Wear                 | A J3-axis high-current anomaly scenario constructed by adjusting relevant servo control parameters, used to characterize degradation patterns associated with bearing wear |
| 3        | J3 Low Current            | J3             | Motor Failure                | A J3-axis low-current anomaly scenario constructed by adjusting servo control parameters, used to characterize degradation modes associated with motor failure |
| 4        | J6 Transmission Looseness | J6             | Transmission Chain Looseness | J6-axis transmission chain looseness failure scenario        |
| 5        | J6 High Current           | J6             | Bearing Wear                 | A J6-axis high-current anomaly scenario constructed by adjusting relevant servo control parameters, used to characterize degradation patterns associated with bearing wear |
| 6        | J6 Low Current            | J6             | Motor failure                | A low-current anomaly scenario for the J6 axis, constructed by adjusting servo control parameters, used to characterize degradation patterns associated with motor failure |

It should be noted that abnormally high and abnormally low current are current anomaly modes constructed for fault diagnosis tasks and should not be directly interpreted as real-world samples of bearing wear or motor damage obtained through a complete natural degradation process.

### 2. Data Acquisition Platform

The data acquisition platform is built on a six-axis industrial robot. Each joint axis of the robot is driven by a servo motor and a transmission mechanism. When executing motion programs, the controller generates command data in real time and receives feedback data from the underlying servo system.

Unlike traditional fault diagnosis data that relies on external vibration sensors, this dataset primarily consists of internal operational data from the robot control system. This approach eliminates the need for additional vibration sensors and more closely aligns with data acquisition methods used in existing control systems in industrial settings.

![robarm](Picture\robarm.png)

### 3. Operating Conditions

The dataset includes 6 operating conditions, consisting of 2 motion trajectories and 3 load combinations.

| Operating Condition ID | Trajectory Type     | Load | Description                    |
| ---------------------- | ------------------- | ---- | ------------------------------ |
| LDF0                   | Official Trajectory | 0 kg | Official trajectory, unloaded  |
| LDF5                   | Official Trajectory | 5 kg | Official trajectory, 5 kg load |
| LDF7                   | Official Trajectory | 7 kg | Official trajectory, 7 kg load |
| UD0                    | Custom Trajectory   | 0 kg | Custom path, no load           |
| UD5                    | Custom Trajectory   | 5 kg | Custom path, 5 kg load         |
| UD7                    | Custom path         | 7 kg | Custom path, 7 kg load         |

Where:

> LDF = Official trajectory UD = Custom trajectory Numeric suffix = Payload size, in kg

For example:

LDF5 indicates a 5 kg load condition under the official trajectory; UD7 indicates a 7 kg load condition under the custom trajectory

### 4. Signal Channels

Each sampling point contains 36-dimensional data corresponding to 6 joint axes, with each joint axis comprising 6 signal channels.

| Channel Abbreviations | Meaning                            | Unit             | Description                                                  |
| --------------------- | ---------------------------------- | ---------------- | ------------------------------------------------------------ |
| vcmd                  | Command Speed                      | degrees (mm)/sec | Speed command generated by the controller based on the motion program |
| vfb                   | Feedback speed                     | (mm/s)           | Actual speed feedback calculated from the feedback position or encoder status |
| acmd                  | Command acceleration               | degrees (mm)/sec | Acceleration command generated by the controller             |
| afb                   | Feedback acceleration              | (mm)/s           | Acceleration feedback derived from changes in feedback velocity |
| ecmd                  | Command current-related variable   | Dimensionless    | Internal controller current loop command or current control variable |
| efb                   | Feedback current-related variables | Dimensionless    | Internal values related to the current feedback of the servo system |

Channel naming format:

> axis{axis_id}_{signal_name}

where `axis0` through `axis5` represent the robot’s 6 joint axes. For example:

`axis0_vfb` represents the feedback speed of the J1 axis; `axis5_efb` represents the feedback current of the J6 axis

### 5. Additional Notes

#### 5.1. Current Channel Notes

The current-related variables in this dataset should not be interpreted as absolute physical current values in amperes.

According to available information, current feedback in the robot control system originates from internal sampling and calculation processes within the servo drive system.Current sensors or shunt resistors in the motor drive circuit convert current changes into voltage signals, which are then processed through analog-to-digital conversion and internal controller calculations to form digital values or normalized values readable by the controller. Since this dataset does not provide low-level hardware parameters such as voltage, resistance, sensor gain, ADC conversion coefficients, reference voltage, or internal driver normalization rules, it is impossible to reverse-calculate the feedback current variables into actual physical current values.

Consequently, " `efb` " or " `flow` " in the legacy variable system is better interpreted as:

> A digital quantity / scalar / state variable related to current feedback within the controller

![image.png](Picture/image.png)

#### 5.2. Fault Construction Method

The fault scenarios in this dataset were constructed by experimenters based on common failure modes encountered in industrial settings. The fault types primarily target the robot’s joint drive systems and servo drive systems, including loose drive chains, abnormal current patterns related to motor malfunctions, and current patterns related to bearing wear.

For current-abnormal-type faults, the experiments construct abnormal operating states by adjusting parameters related to the closed-loop control within the servo drive. For example, by modifying control parameters such as the proportional gain of the feedback current loop, the stability of the original current loop or speed loop is disrupted, causing the robot to generate abnormal current responses during operation. In severe cases, this may trigger stalling, shutdown, or protective mechanisms.

Based on the fault semantics, this dataset classifies: high current anomalies → as indicative of bearing wear-related degradation patterns; low current anomalies → as indicative of motor failure-related degradation patterns.

It should be noted that the terms “bearing wear” and “motor failure” here represent semantic correspondences based on fault phenomena and control responses observed in industrial settings, rather than actual degradation processes obtained through long-term natural wear or comprehensive physical damage experiments.