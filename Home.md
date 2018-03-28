# Ground Control Station- Wadi Drone
## Overview of Wadi Drone
  Wadi Drone is a system that is designed to assist naturalists in monitoring large or hard to reach areas. Specifically, it uses a drone to collect recorded data from camera traps and return the data the the operator. It is specifically designed to allow for remote data collection at ranges larger than is feasible for wireless data transmission. 
## Specific Scope of Project
  Wadi Drone consists of a number of elements. Of relevance to our project are the drone itself, specifically the autopilot and on-board computer, the camera traps, and the ground control software(gcs) used to control missions called QGroundControl. For this project we would be modifying the software on the on-board computer, the camera traps and QGroundControl to achieve a few new functionalities.
## Functionality to be Added
### Enhanced Waypoint Selection
Currently QGroundControl allows a user to select a set of locations on a map, and passes these onto the autopilot. We will add the ability for the user to distinguish normal waypoints and camera traps
### Camera Trap Initialization
We will add the ability for QGroundControl to connect to new camera traps and allow the user to identify and place them using just the QGroundControl GUI.
### 