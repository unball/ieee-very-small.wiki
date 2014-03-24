## Pending:
Vision:
* Create vision node, which will subscribe to the camera topic, process the image, and publish important information about the robots, the ball, and the game in general (e.g. "/vision/robots_info")

Strategy:

Simulator:
* Find out why the ball sinks through the ground sometimes
* Lower the gravity center of the robots so that they dont move over time

Documentation:

## In progress:

Gabriel:
* Modify dummy_camera node so that it publishes a video to a specific topic (e.g. "/camera/image_raw") instead of a single image.

Tcholas:
* Create strategy node, which will subscribe to either the vision topic or the simulation topic and define the robots behaviour, publishing velocities in a topic (e.g. "/strategy/robots_velocities")

Ícaro:
* Create a simulation node, which will have a Gazebo plugin for controlling the robots and publish the state of the simulation.

## Done
Simulator:
* Model the field, the robot, and the ball on Gazebo SDF files.

Documentation:
* Write unit test section in the Development Guidelines.