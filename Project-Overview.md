# Project Overview

## Project and Scenario Description
Controlling a TurtleBot using ultrasonic proximity and gestures.

## KPI
-	Detection of proximity to ultrasonic sensor. Success for this criteria is described by having each ultrasonic sensor correctly display the distance it is reading on its user interface.

-	Timing synchronisation of both ultrasonic sensors, specifically the ability for both ultrasonic sensors to detect changes in distance in relatively the same amount of time (required for gesture control). Success for this criteria is described by successfully measuring both sensors adapting to a significant change in distance within 0.5 seconds of each other.

-	The ability to enter gesture control mode. Specifically, the synchronised detection of both sensors reading a distance of <=5cm and the representation of the system being in "gesture mode" being reflected in the UI.

-	Motional capabilities of turtlebot, driven generally by the ultrasonic. Specifically, this criteria just requires each wheel pair of the turtlebot to move if the ultrasonic detects a "non-infinite" distance, and stop moving if no distance is recorded.

-	Speed control, modifiable by ultrasonic distances. Success is described by clear speed changes with increasing or decreasing the proximity to the ultrasonic sensor. Specifically, a smooth range of acceleration is experienced when slowly minimising the ultrasonic distance, up until maximal acceleration when the ultrasonic sensors read ~5cm. Further, response to these speed modifications must occur in real-time, with <1s of lag time permitted.

-	Direction, dependent on the distance reading of each ultrasonic sensor. For example, if the left ultrasonic reads distances of ~5cm and the right ultrasonic reads no distances, then there is a maximal left rotation, but if the right ultrasonic's distance reading is increasingly decreased, the rotation will be less left. Success is defined by experiencing smooth increase in one-directional rotation when decreasing the distance readings of one ultrasonic sensor, and then a smooth decrease in this same directional rotation as the distance readings of the other ultrasonic sensor decreased. Further, response to these directional modifications must occur in real-time, with <1s of lag time permitted.

-	Accurate detection of gestures (such as moving hands in certain patterns between ultrasonic sensors at a fixed distance of ~1m) and representation of this in the UI. Success for this criteria does not involve turtlebot motion, but rather the accurately UI display of the detected gesture.

-	Upon detecting a gesture, the turtlebot successfully moves in a way described by this gesture. Success for this criteria is initially described by the turtlebot accurately responding to one gesture type (whilst simultaneously ignoring other non-gesture ultrasonic readings) and then will be described by the turtlebot correctly responding to all ~5 of our gesture types.

-	Staying within the grid. Success for this criteria is described by the turtlebot automatically detecting that it has moved outside of the grid, and then turning around so that it can stay within the grid. Specifically, this means that it ignores gesture or ultrasonic input until the turtlebot is facing the direction to re-enter the grid.

-	Displaying on an M5Core2. Position of the turtlebot displayed in a UI representation of the grid. Also, LiDAR-only position displayed as an (x, y) coordinate, alongside the Kalman-filter fused position incorporating both LiDAR and velocity. Success is defined by accurately representing the turtlebot’s position in the grid, alongside displaying accurate measurements for fused and unfused positions.

-	Data fusion to combine LiDAR and our motion model. Point cloud generates estimated location of the turtlebot, which is fused together with the motion model described by the velocity/torque of the wheels. Success is described by the position of the turtlebot becoming more accurate (and, specifically, more resistant to anomalous readings from the LiDAR) when using a Kalman filter to combine both data sources.

-	LiDAR actually works to track position. LiDAR pings in a 360 direction off a surrounding boundary, with this reading being processed into a point cloud, which we use to locate the turtlebot’s location. Success is described by the LiDAR being able to accurately locate the position of the turtlebot within the grid (within a 20x20cm box of error)



## Sensor Integration

### Sensors Used
LiDAR, and two ultrasonic sensors.

### Data required
Point cloud (from the LiDAR sensor) and distances from the ultrasonics.

### Integration
The ultrasonics send out a sound wave signal and measure the amount of time it takes to return, which it them communicates the nucleo board via UART. The nucleo board then divides this time by the speed of sound to work out the distance that the sound wave travelled, before processing these distances from both sensors. If a distance of less than 5cm is read on both ultrasonics, the "operation mode" of the system toggles. The system can either be in "gesture mode" or "normal mode". 

When the system is in gesture mode, specific gestures (continuous patterns of distances read in by the ultrasonic sensors over a brief amount of time, such as moving a hand back and forth between the two sensors at approximately 1m away) can be performed and are detected within the Nucleo board code, with these gestures being communicated to the raspberry-pi within the turtlebot. When the system is in normal mode, the distances from the two ultrasonics are directly sent to the TurtleBot to control the motion.

The nucleo board then communicates this information to the M5Core2 using UART (implemented through JSON) and the M5Core2 (which has created a subscription-based MQTT communication protocol) then forward this message out to the Raspberry Pi within the turtlebot, which has subscribed to the Core's MQTT protocol. At this stage, the ultrasonic sensor data has reached the raspberry pi, which is the location of the second type of integrated sensor.

The LiDAR sensor is attached to the raspberry pi and will output a point cloud of nearby objects, generated by light pulses. This data will then be processed by in-built libraries (such as sensor_msgs -> point_cloud2 in python) which can directly convert point clouds into (x, y) coordinates of boundary objects with respects to the current positions of the turtlebot. Using positions of bounding objects (specifically, enclosing the 2x2 arena with cardboard walling for better location of the turtlebot), the turtlebot's position can then be extrapolated and fed back to the M5Core2 (using the same MQTT subscription-based protocol) for UI display. 

The LiDAR and ultrasonic sensors will then be fused together using Kalman filtering. Specifically, as the ultrasonic data directly corresponds to turtlebot velocity, the Kalman filtering will use weighted correlation of the turtlebot's velocity, alongside the predicted turtlebot position using the LiDAR ranging. Specifically, the correlation of this data will be skewed to favour the velocity, which we know is 100% accurate, over the uncertain LiDAR positioning.

Finally, this fused data will also be communicated back to the M5Core2 over MQTT.


## Wireless Network Communication
The Message Queueing Telemetry Transport (MQTT) protocol will be utilised to establish communication between the M5 core and TurtleBot. The M5 core will publish control data to the TurtleBot based on ultrasonic readings received serially from the nucleo board. The TurtleBot will publish position and velocity data to the M5 Core derived from the onboard LiDAR and wheel encoders.

![network](https://github.com/s4698486-Ethan/CSSE4011-Minerva-Blue/assets/159104045/8f9f98c5-9dea-4d21-afbc-21746702eb75)

## Algorithms Schemes used

The algorithm used for data fusion is the Kalman Filter. 

## DIKW