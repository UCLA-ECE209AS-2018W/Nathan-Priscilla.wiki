<h1>SecureCARLA</h1>
<h2>Abstract</h2>
Secure CARLA is a security framework built on the CARLA simulator specifically for autonomous vehicles. It enables researchers to define a variety of attacks on the vehicle sensors, observe the effects of these attack and implement defense strategies to mitigate their effects.
<h2>Introduction</h2>
Technological, research and commercial industries are abuzz with prospect of  autonomous vehicles becoming a reality and dozens of entities are scrambling to grab a piece of the pie and establish themselves as dominant players in what is speculated to be a multi-trillion dollar industry[1]. This incredibly competitive atmosphere is not conducive to fostering a  security conscious industry as many entities will be pressured into cutting corners. Compromised vehicles could cause significant damage not only to the passengers of the vehicle but outsiders as well.  As such the security community need to make it their goal to provide effective solutions and tools to assist with securing autonomous vehicles against malicious agents. This project takes the first step towards accomplishing that goal.
<h2>CARLA Simulator</h2>
<img src="https://github.com/UCLA-ECE209AS-2018W/Nathan-Priscilla/blob/master/images/1.jpg"/>
<br><center>CARLA simulator under different conditions [3]</center><br><br>
The CARLA simulator is a realistic driving simulator aimed at the self driving car industry. It consists of a Unreal Engine based server which provides the graphics and driving environment and a Python client that connects to the server to receive metrics and statistics and provide controls based on the measured data. The driving environment consists of one "player," which is the vehicle being driven by the client, and "agents," which are a configurable number of vehicles and pedestrians and a fixed number of traffic lights and speed signs set by the game environment on the server. The movements of the vehicles and pedestrians are automated by the game engine running on the server.   There are 2 different towns and 14 weather presets to choose from to set up the driving environment. It is possible to customize the graphics and objects in the driving environment and recompile the server. The framework developed for this project, however, focuses on the Python client and provides a way for researchers to simulate and customize attacks to the driver's camera, distance sensors, and speed measurements of vehicles in the vicinity.  A view of the system architecture is shown below:

<img src="https://github.com/UCLA-ECE209AS-2018W/Nathan-Priscilla/blob/master/images/2.jpg"/>
CARLA system Architecture

<h2>Sensor Data</h2>
The sensing capability on the CARLA simulator is still very limited since the system is still in its infancy. The primary sensor is a camera from which three sensing modalities are derived, the final scene, a depth map and semantic segmentation. The image below shows all three modalities:

<img src="https://github.com/UCLA-ECE209AS-2018W/Nathan-Priscilla/blob/master/images/3.jpg"/>
Three sensor modalities: final scene, depth map and semantic segmentation

<h2>Measurement Data</h2>
In tandem to the sensor data that is sent to the controller, the server also sends ground truth measurements of the player and non-player-agents in the environment to the client. The hierarchy of the measurement data for non-player-agents is shown below:

<img src="https://github.com/UCLA-ECE209AS-2018W/Nathan-Priscilla/blob/master/images/4.jpg"/>

The pose of all object is stored within the transform object. The box extent and speed are specific to pedestrians and vehicles where as state information is specific to traffic lights and speed limit signs. The measurement data for the player is shown below:

<img src="https://github.com/UCLA-ECE209AS-2018W/Nathan-Priscilla/blob/master/images/5.jpg"/>

Similar to the previous hierarchy the player has a pose and box extend as well as a speed and acceleration value. Furthermore other metrics are given about the player such as the number of collision it has had with people, vehicles and other object as well as the intersection of the vehicle with the opposite lane and the sidewalk. These measurements are useful for quantifying the quality of the self driving controller.

The framework's Secure Carla Python module reads parameters from a configuration file and injects customizable man-in-the-middle attacks on the different sensors of the vehicle. The attacks are tested against the  conditional imitation learning (CIL) autonomous driving model provided by the creators of CARLA. [2] Unlike typical end-to-end imitation learning models which learn driving policy strictly by imitating an expert, this conditional model also takes in high-level command input. The inputs into the system consist of an image, a vector of measurements, and a command (follow the road, turn left/right, go straight at the intersection). The system outputs an action such as acceleration and steering angle.  The image is processed by a module consisting of 8 convolutional and 2 fully connected layers, then is later processed alongside the measurement and command vectors to produce an action.

<h1>Methodology</h1>
<h2>Secure CARLA Architecture</h2>
The image below shows where the Secure CARLA system was placed in context to the original architecture:

<img src="https://github.com/UCLA-ECE209AS-2018W/Nathan-Priscilla/blob/master/images/6.png"/>

A more detailed description of Secure CARLA is shown below

<img src="https://github.com/UCLA-ECE209AS-2018W/Nathan-Priscilla/blob/master/images/7.png"/>

A configuration file flag determines whether  the attack type is predefined or if it is a generic attack. If the predefined attack option is chosen the configuration file parameters determine the attack specifics. The attacked data can be visualized once it has been manipulated for  verification and furthermore the data is saved to a CSV file for post process evaluation. The defense framework in part of both Secure CARLA and the controller since some controllers implement defensive control actions whereby the defense an control are closely coupled. 

<h2>Framework Overview</h2>
The SecureCarla Framework consists of the following components:

* Configuration file for camera attacks: gaussian noise, block, flip, warp, color, laser, sticker, blur
* Configuration file for simulated sensor measurements and time-based attacks: distance, speed, acceleration, delay, frame swap
* SecureCarla main module: contains higher level functions to attack each agent as well as functions for each specific non-camera sensor measurement attack and time-based attacks
* Camera attack module: contains the aforementioned camera attack functions
* SCSensor class: object to hold all true and adversarial sensor measurements for each agent that the player encounters in the environment
* Generic attack and defense modules: framework for constructing custom white, grey, and black box attacks and defending against them
* Plotting tool to compare true and adversarial sensor data

<h2>Attack Placement</h2>
The CIL main function creates a CarlaClient object to handle all communication with the server. During each frame, the client module calls a function read_data to stream data from the server, which is then parsed by _parse_raw_sensor_data to generate a dictionary of sensor labels and the readings. It is at this point after the data parsing where the adversarial injection occurs. A SecureCARLA object is initialized in the constructor of the CarlaClient class, and the user sets the flag adversarial to true to select the inject_adversarial function over the regular data parsing function, which will populate the dictionary of sensor readings with adversarial values rather than true values. This injection function will also modify the perceived speed and distance data of each of the relevant agents in the environment. 

<h2>Types of Attacks</h2>
<b>Distance sensor, Speed sensor, and Accelerometer</b>

In an autonomous driving system, drivers and objects in the environment are associated with a state, such as location and orientation in the environment, and a set of measurements such as camera view, speed, acceleration, and distance. Ground truth values of player and agent states and the player's camera view in the CARLA simulator are readily available as they are sent from the server to the client for the control algorithms running on the client side. Since the current version of CARLA only provides a camera and no distance sensors, euclidean distances from the player to each agent in the environment are inferred from the ground truth coordinates of each of the objects. Speed observations of vehicles and pedestrians are typically computed from relative speeds between them and the observer. However, since true speeds are already provided by the graphics engine, it was more practical to implement the attacks on these ground truth values as opposed to calculated values. In particular, the system allows a user to define the number of distance sensors on the car as well as the maximum range and field of view of the sensors. The image below is a appropriate description of the setup:

<img src="https://github.com/UCLA-ECE209AS-2018W/Nathan-Priscilla/blob/master/images/8.png"/>
Graphical description of the distance sensor setup [4]

Attacks are launched against the aforementioned measurement values during each frame of data read from the server. Attacks on a measurement  m, either a distance, speed, or accelerometer reading, consist of two additive gaussian variables, gaussian random noise n and an attack a, also defined by a gaussian distribution:

m' = m + n(µ_n, σ_n) + a(µ_a, σ_a) 

The random additive noise simulates camera noise in the environment, while the attack simulates a methodical attack on the sensors that produces additive values within the bounds of the expected the sensor values. Both mean and variance for gaussian noise and gaussian attack can be set in the configuration file as explained in the next section.

<b>Time-based Attacks</b>

Two types of time-based attacks were implemented in SecureCARLA: time delay attack and frame swap attack. As mentioned earlier, buffers consisting of raw camera images and measurements are sent from the server to the client for processing and control decision making. The time delay attack can emulate a real-life scenario such as a replay attack. In Secure CARLA, this is implemented by holding each measurement and sensor data packet sent from the server to the client in a FIFO of a user-specified fixed length, and releasing the frame at the front of the queue to the client's control algorithm upon each step of the program. The second time-based attack is the frame swap attack, which also holds a user-specified number of measurement packets in a buffer and releases a randomly selected packet to the control algorithm at each step of the program before replacing the now-empty slot with the latest received packet. This is implemented as a list of packets from which packets are cycled out randomly during each frame. It is important to note that there is no existing notion of true time in the CARLA simulator, that is, the received measurement packets at the client are not time-stamped. Rather, by default, the time-based attacks operate in units of frames, although it would be simple to extend the framework to include a notion of true time for the purpose of the time-based attacks. 

<b>Camera Attacks</b>

The camera data stream was also attacked. Two broad categories of attacks were implemented, the first could be categorized as internal attacks. These attacks could only realistically be implemented if the attacker had access to the raw camera data stream. Secondly external sensor attacks were implemented. These attacks could plausibly be carried out if the attacker had external access to the camera itself. 

<h2>Configuration Files</h2>

<img src="https://github.com/UCLA-ECE209AS-2018W/Nathan-Priscilla/blob/master/images/9.png"/> 
<br>config_cam_attack.ini (left)<br>
<img src="https://github.com/UCLA-ECE209AS-2018W/Nathan-Priscilla/blob/master/images/10.png"/>
<br>config_attack.ini (right)<br>

In the configuration files, users can toggle which attacks on specific sensors to activate and set their respective parameters. Parameters in the camera configuration file are organized by type of attack on the camera, and parameters in the measurement/time configuration file are arranged by type of agent. The option also exists to toggle whether mean and variance parameters for additive gaussian noise and additive gaussian attack are common across all types of agents. 

<h1>Results and Analysis</h1>
The framework was tested on the Conditional Imitation Learning algorithm in "Town 1", one of the simulator's environments. As the CIL algorithm achieved an 88% route completion rate in Town 1, it was safe to conclude that this algorithm and testbed combination provided appropriate conditions in which SecureCARLA could launch attacks with confidence that incorrect vehicle behavior would be an effect of the attacks and not a subpar algorithm. In Town 1, the vehicle turns right twice and stops at 3 traffic lights. With the number of vehicles and pedestrians adjustable in CARLA's main configuration file, the player's interaction with traffic lights, vehicles, and pedestrians while under attack can be assessed.

Because the simulated sensor measurements are not used as inputs in CIL, they are untested and are left for future work, particularly for the Secure State Estimation algorithm. Rather, this results section will focus on the effects of the time-based attacks and camera attacks.

<img src="https://github.com/UCLA-ECE209AS-2018W/Nathan-Priscilla/blob/master/images/11.png"/>
Town 1. 

<h2>Time-Based Attack Results</h2>
Adding a time delay by buffering incoming sensor data and measurements delays the response time of the player. This causes the player vehicle to swerve left and right especially after making turns, but this swerving is noticeable even when traveling in a straight line. A delay of 5 frames introduces slight instability to the system but causes no collisions, while a delay of 10 frames makes it difficult for the player to decelerate sufficiently to avoid other vehicles and pedestrians and causes the player to miss turns. A delay of 15 or more frames nearly guarantees that the player will always swerve off the road even while traveling in a straight line.

Swapping measurement frames from a buffer increases the stochasticity of the control outputs. This is expected, as the control decisions do not consider any long-term measurement data. Thus, swapping measurement frames adds spikes to the data and subsequently to the control output as well. This is most evident when the player vehicle is unable to smoothly decelerate when approaching a stopped vehicle directly ahead. Such an effect is noticeable even with a 10-frame buffer, as a stored frame may reside in the buffer for longer than 10 frames before it is swapped out, due to the random selection of frames to be swapped out.

<h2>Camera Attack Results</h2>
The attack type and observed effect on the system are listed below:

* Internal attacks 
   * Lens distortion (swirl): caused the vehicle to swerve and crash
   * Gaussian noise: had no effect or completely disabled the car
   * Flip/mirror: caused the car to veer right and crash immediately
* External attacks
   * Laser: caused the car to drift into the opposite lane and crash
   * Sticker/block: had no effect or completely disabled the car
   * Blur: caused the car to crash
   * Lens distortion (fisheye): caused the vehicle to crash 
   * Colour Filter: caused the vehicle to crash

<img src="https://github.com/UCLA-ECE209AS-2018W/Nathan-Priscilla/blob/master/images/12.png"/>
<img src="https://github.com/UCLA-ECE209AS-2018W/Nathan-Priscilla/blob/master/images/13.png"/>
<img src="https://github.com/UCLA-ECE209AS-2018W/Nathan-Priscilla/blob/master/images/14.png"/>
<img src="https://github.com/UCLA-ECE209AS-2018W/Nathan-Priscilla/blob/master/images/15.png"/>
<img src="https://github.com/UCLA-ECE209AS-2018W/Nathan-Priscilla/blob/master/images/16.png"/>
<img src="https://github.com/UCLA-ECE209AS-2018W/Nathan-Priscilla/blob/master/images/17.png"/>
<img src="https://github.com/UCLA-ECE209AS-2018W/Nathan-Priscilla/blob/master/images/18.png"/>
<img src="https://github.com/UCLA-ECE209AS-2018W/Nathan-Priscilla/blob/master/images/19.png"/>

Image order top to bottom: Swirl attack, noise attack, flip attack, laser attack, sticker attack, blur attack, fisheye lens attack, color attack

<h1>Demonstration Video</h1>
The laser attack is demonstrated in the video below

[Demo](https://www.youtube.com/embed/PujuPDkvIeo)

<h1>Future Work</h1>

This current SecureCARLA framework has thus far only been tested in normal daylight conditions. This framework would need to be tested under non-ideal conditions such as in rain and in low-light conditions to reveal more about sensor and control behavior to better implement defenses against the attacks developed in this project. As the camera attacks focus solely on the final scene, attacks on depth map and semantic segmentation camera views can also be developed. At the time of writing, CARLA had just recently added a LIDAR sensor which is a major step towards more accurate simulation of a self driving vehicle. Addition of the LIDAR and other new sensors would necessitate new attacks to be developed. With SecureCARLA, a user can easily integrate attacks for new sensors in the system by defining a new SecureCARLA function and adding relevant sections in the configuration files. The ultimate goal would be for SecureCARLA to serve not just as a framework for customizing and launching attacks, but to also be a framework for defenses against these attacks and thus be an end-to-end testbed for security research on self-driving cars.

<h1>References</h1>
[1] Lanctot, R., 2017. Accelerating the Future: The Economic Impact of the Emerging Passenger Economy. Strategy Analytics, p.5.

[2] Codevilla, F., Müller, M., Dosovitskiy, A., López, A. and Koltun, V., 2017. End-to-end driving via conditional imitation learning. arXiv preprint arXiv:1710.02410.

[3] Dosovitskiy, A., Ros, G., Codevilla, F., López, A. and Koltun, V., 2017. CARLA: An open urban driving simulator. arXiv preprint arXiv:1711.03938.

[4] http://tesla.com/autopilot