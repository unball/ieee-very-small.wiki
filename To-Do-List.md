## Pending:
Vision:
* Create vision node, which will subscribe to the camera topic, process the image, and publish important information about the robots, the ball, and the game in general (e.g. "/vision/robots_info")

Strategy:
* Create strategy node, which will subscribe to either the vision topic or the simulation topic and define the robots behaviour, publishing velocities in a topic (e.g. "/strategy/robots_velocities")

Simulator:
* Find out why the ball sinks through the ground sometimes

## In progress:

Gabriel:
* Create dummy_camera node, which will publish an image to a specific topic (e.g. "/camera/image_raw")

Tcholas:
* Create a simulation node, which will have a Gazebo plugin for controlling the robots and publish the state of the simulation.
* Write unit test section in the Development Guidelines.

Ícaro:
* Finish ROS tutorials

## Done
Simulator:
* Model the field, the robot, and the ball on Gazebo SDF files.