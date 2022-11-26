# My Set-Up

I have Docker installed on a Mac.

I have the following added to the profile of my terminal:

    export DROS_NET='rosnet'
    export DROS_IMAGE='osrf/ros:rolling-desktop'

    alias novnc='docker run -d --net=${DROS_NET} --env="DISPLAY_WIDTH=3000" --env="DISPLAY_HEIGHT=1800" --env="RUN_XTERM=no" --name=novnc -p 8080:8080 theasp/novnc:latest'
    alias dros='docker run -it --rm --net=${DROS_NET} --env="DISPLAY=novnc:0.0" ${DROS_IMAGE} bash'

This allows me to use the command `novnc`, which starts a container that runs noVNC as a web application, listening on port 8080. I can then see the noVNC interface at http://localhost:8080/vnc.html .

As a one-time operation, I have created a Docker network:

    docker network create ${DROS_NET}

I can then repeatedly use the command `dros` to launch a bash shell in a new ROS 2 container that directs any GUI output to my _novnc_ instance (so the GUI will appear in my web browser).

**TODO**: Mount a local workspace into this container.

## Example
Open a terminal and start the _novnc_ container in the background:

    novnc &

Then start a bash shell in a new ROS2 container:

    dros

Then in that bash shell, start the _turtlesim_ node:

    ros2 run turtlesim turtlesim_node

Open a new terminal and start another bash shell in a new ROS2 container:

    dros

Then in that bash shell, start the _turtle_teleop_key_ node:

    ros2 run turtlesim turtle_teleop_key

You should be able o drive the turtle and see it move at http://localhost:8080/vnc.html .

## References
See: 

* https://hub.docker.com/r/theasp/novnc
* http://docs.ros.org/en/rolling/index.html

Inspired by https://github.com/nebohq/mac-ros

