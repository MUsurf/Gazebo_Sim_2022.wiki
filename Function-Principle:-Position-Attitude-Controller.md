The purpose of the position and attitude control node is to issue thrust and torque vector commands which, if applied correctly by the thrust allocator node, will tend to bring the vehicle to the preset "desired" attitude and position. To do this, the controller node receives position data from Gazebo on the "/jelly/pose_gt" topic under the "Odometry" message type. Attitude data is received from the "/jelly/imu" topic under the "Imu" message type. Command force/torque vectors are sent in the "/jelly/controller/command_wrench" topic with "WrenchStamped" as the message type- "wrench" refers in this context to the combination of two 1x3 vectors representing force and torque.

As of 10/04/2022, the controller node in the develop branch hosts five services, which can be called by the main function to control the behavior of the controller. Those services are:

* "set_controller_state" - Takes a boolean input and only iterates through the difference equations if self.controller_state is True. Otherwise, output wrench is set to zero.
* "set_command_position" - Takes 1x3 numpy array input of position in meters and allows main to dynamically choose desired vehicle position.
* "set_command_attitude" - Takes 1x4 numpy array input of quaternions and allows main to dynamically (while controller is running) choose desired vehicle attitude.
* "set_attitude_gains" - Enables dynamic control of the quaternion and angular velocity gains within the attitude controller. Input is a 1x2 numpy array.
* "set_position_gains" - Enables dynamic control of the proportional, integral, derivative, and filter gains of the proportional controller.

The next section of this entry will walk through the code as a computer would encounter it. To follow along, please refer to the #%$1 marks in the feature-NACrum branch.

### Import and Setup - #%$#1
custom_controller_stab starts as all Python3 ROS nodes do with the
#!/usr/bin/env python3
line. The standard rospy library, as well as numpy are imported. Additionally, necessary messages and services are imported. Finally, we initialize the node itself with the rospy.init_node command (without this command, roscore would not know that your node was running and would not be able to interact with it). An update_rate of 50Hz is selected and a rospy.Rate object is created with update_rate.
### Controller Class Creation - #%$#2
Our next marker occurs at the bottom of the page, as this is where Python will look for the next command it should perform. Python will initially skip down to this location because the entirety of this node's functionality is stored in the PositionAttitudeController class. To use this class, we first must create an object of the class, which is done with the node variable name. Upon class initialization, the class's __init__ function is run, which will be covered in the next section. We then start a while loop which repeatedly calls the difference equation method that is at the heart of the Controller node. Notice also the rate.sleep() command. rate.sleep() is a method of the Rospy rate object we created upon node initialization. This command acts as time.sleep for the duration specified in the rate initialization: however, asynchronous ROS tasks like subscriber data input/processing and services can run during the downtime. Thus, the difference equations run every 1/50th of a second, and the rate.sleep command ensures that they have new data upon every iteration.
### Controller Class Init Function - #%$#3
