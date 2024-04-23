# Project Overview

## Project and Scenario Description
Controlling a TurtleBot through a USB foot pedal interface using ROS.

## KPI

## System Overview

## Sensor Integration

### Sensors Used
Lidar, and foot pedal.

### Data required
Point cloud and torque.

### Integration
The foot pedals are connected to the stm32 nucleo board through a USB OTG cable, the nucleo board records the torque of the pedals from a rest position. This data is then sent to the m5core through UART and then sent via ROS communications protocol to the raspberry pi that controls the TurtleBot’s movement and velocity.

The Lidar is connected to the raspberry pi and then this data is then processed through the raspberry pi to calculate a given distance. This distance is then further processed through a Kalman filter utilizing velocity data to further improve the accuracy of the distance calculated.

## Wireless Network Communication

## Algorithms Schemes used

The algorithm used for data fusion is the Kalman Filter. 

## DIKW