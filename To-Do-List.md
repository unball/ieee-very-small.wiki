* Create dummy_camera node, which will publish an image to a specific topic (e.g. "/camera/image_raw")
* Create vision node, which will subscribe to the camera topic, process the image, and publish important information about the robots, the ball, and the game in general (e.g. "/vision/robots_info")
* Write Git mini-tutorial