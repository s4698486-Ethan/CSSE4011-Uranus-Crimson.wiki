# Project Overview

## Project and Scenario Description
Controlling a TurtleBot through a USB foot pedal interface using ROS.

## KPI
-	Moving as a response of foot pedal depression. Success for this criteria is described by just having the turtlebot move when either or both foot pedals are depressed, with no consideration to speed or direction.

-	Speed control, modifiable by foot pedal depression. Success is described by clear speed changes with increasing or decreasing the depression of the foot pedal. Specifically, a smooth range of acceleration is experienced when increasingly depressing the foot pedal, through until the foot pedal is maximally depressed.

-	Direction, dependent on the extent of the depression of each wheel’s corresponding pedal. For example, if the left pedal is fully depressed and the right pedal is not depressed, then there is a maximal left rotation, but if the right pedal is increasingly depressed the rotation will be less left. Success is defined by experiencing smooth increase in one-directional rotation when increasingly depressing one pedal, and then a smooth decrease in this same directional rotation as the other pedal is increasingly depressed.

-	Staying within the grid. Success for this criteria is described by the turtlebot automatically detecting that it has moved outside of the grid, and then turning around so that it can stay within the grid. Specifically, this means that it ignores foot pedal input until the turtlebot is facing the direction to re-enter the grid.

-	Displaying on a web dashboard. Position of the turtlebot displayed in a UI representation of the grid. Also, LiDAR-only position displayed as an (x, y) coordinate, alongside the Kalman-filter fused position incorporating both LiDAR and velocity. 

-	Success is defined by accurately representing the turtlebot’s position in the grid, alongside displaying accurate measurements for fused and unfused positions.

-	Data fusion to combine LiDAR and our motion model. Point cloud generates estimated location of the turtlebot, which is fused together with the motion model described by the velocity/torque of the wheels. Success is described by the position of the turtlebot becoming more accurate (and, specifically, more resistant to anomalous readings from the LiDAR) when using a Kalman filter to combine both data sources.

-	LiDAR actually works to track position. LiDAR pings in a 360 direction off a surrounding boundary, with this reading being processed into a point cloud, which we use to locate the turtlebot’s location. Success is described by the LiDAR being able to accurately locate the position of the turtlebot within the grid (within a 20x20cm box of error)


## Sensor Integration

### Sensors Used
Lidar, and two Ultrasonics.

### Data required
Point cloud and distance.

### Integration
The ultrasonics are connected to the the nucleo board and the ultrasonic board calculates a distance from the two ultrasonics. If a distance of less than 5cm is read on both ultrasonics, this toggles the mode to gesture mode. In this mode specific gestures can be done or data patterns and then the identified gestures are sent of to the TurtleBot. Otherwise the distances of the two ultrasonics is sent to the TurtleBot controlling the motion.

The Lidar is connected to the raspberry pi and then this data is then processed through the raspberry pi to calculate a given distance. This distance is then further processed through a Kalman filter utilizing velocity data to further improve the accuracy of the distance calculated.

## Wireless Network Communication
The Message Queueing Telemetry Transport (MQTT) protocol will be utilised to establish communication between the M5 core and TurtleBot. The M5 core will publish control data to the TurtleBot based on ultrasonic readings received serially from the nucleo board. The TurtleBot will publish position and velocity data to the M5 Core derived from the onboard LiDAR and wheel encoders.

![network](https://github.com/s4698486-Ethan/CSSE4011-Minerva-Blue/assets/159104045/8f9f98c5-9dea-4d21-afbc-21746702eb75)

## Algorithms Schemes used

The algorithm used for data fusion is the Kalman Filter. 

## DIKW