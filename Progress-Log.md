# Uranus Crimson Project Progress

## 19/05/2024
* Finalises poster, alongside document containing configuration and reusability plans.
* Creates manuals to aid ease of field deployment of this product.

## 17/05/2024
* Localisation updated to use slam toolbox transform to map frame incorporating LiDAR
* Turtlebot turns around if 2x2 bounds are reached
* Gesture sequence and velocity refined

## 16/05/2024
* Localisation display on m5 core
* Wrote custom ROS Launch file to launch all necessary ROS nodes on remote PC (nav2, slam_toolbox)

## 14/05/2024
* All gestures operational. Successfully reads in patterns of ultrasonic distances and converts these to the 5 different gestures
  which are UART'd to M5Core and displayed on the Core, ready to be MQTTd to the turtlebot.
![image](https://github.com/s4698486-Ethan/CSSE4011-Uranus-Crimson/assets/141535269/dbded438-154b-42af-ab29-b2f30bcdb9ae)
![image](https://github.com/s4698486-Ethan/CSSE4011-Uranus-Crimson/assets/141535269/22f9c409-359f-4299-aa71-7372ddfd8950)
![image](https://github.com/s4698486-Ethan/CSSE4011-Uranus-Crimson/assets/141535269/f7876ba7-50cf-448e-8f17-f0e8dd2f58f0)
* Video: Uploading 442483355_7720159718049073_5730720020420599728_n.mp4…


## 12/05/2024
* Wrote and tested python script to get turtlebot position via subscription to odomotery topic. Tested with gazebo simulation

## 10/05/2024
* Remote operation of turtlebot operational
* Created python script to create ROS node which can publish movement commands to turtlebot
* Ultrasonic input directed to python ROS node to control turtlebot
* Video: https://github.com/s4698486-Ethan/CSSE4011-Uranus-Crimson/assets/159104045/6722e9e8-667f-45ed-9372-e39b4be39a75

## 07/05/2024
* Inital ROS setup & telemetry control tested. Remote control not working at this stage.

## 02/05/2024
* Adds (untested) driving for the turtlebot, including functionality for certain gestures and other stuff. Will test tomorrow provided turtlebot is available.

## 30/04/2024
* Added (untested) detection for gesture control, which will be UART'd into the core. This is provided in the code committed today.


## 26/04/2024
* M5 Core grid position display set up


![display](https://github.com/s4698486-Ethan/CSSE4011-Uranus-Crimson/assets/159104045/5c8a7c52-9282-4aa1-ab48-14e9b31ca215)

## 26/04/2024
* Nucleo set up to read from two ultrasonic sensors, one faulty sensor needs to be replaced.

## 25/04/2024
* Wiki completed, which provides a clear outline of the task, from the impact of all used sensors (and their integration within the project), to the ways in which elements of our design will communicate and interface. With the project formally laid out, more tangible progress can begin!
