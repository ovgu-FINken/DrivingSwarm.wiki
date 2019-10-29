We altered the default turtlebot_teleop launchfile in a way that makes it easy to adapt it to our multimaster setup.

The teleop script can be executed via
`roslaunch core teleop_mm.launch`
It optionally takes the parameter `namespace`, to be  able to control another turtlebot remotely.

If - for example - you wanted to control turtlebot1 from turtlebot3 or the turtlebook, you could use the following command:
`roslaunch core teleop_mm.launch namespace:=turtlebot1`