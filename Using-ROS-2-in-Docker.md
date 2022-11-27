# Set-Up for ROS2 on Docker

## One-time set-up

Install Docker

Add the following to the .profile that initialises your new terminals:

    export DROS_NET='rosnet'
    export DROS_IMAGE='osrf/ros:rolling-desktop'
    export DROS_WS='/Users/grege/robotics/ros2/ros2_ws'

    alias novnc='docker run -d --net=${DROS_NET} --env="DISPLAY_WIDTH=3000" --env="DISPLAY_HEIGHT=1800" --env="RUN_XTERM=no" --name=novnc -p 8080:8080 theasp/novnc:latest'
    alias dros='docker run -it --rm --net=${DROS_NET} -v ${DROS_WS}:/root/ros2_ws --env="DISPLAY=novnc:0.0" ${DROS_IMAGE} bash'

I'm using `zsh` shells on a Mac, so in my case, I added the above to my `~/.zshrc` file.

Create a Docker network:

    docker network create ${DROS_NET}

## Usage

Use the alias `novnc` to start a container that runs noVNC as a web application, listening on port 8080.
You can then see the noVNC interface at http://localhost:8080/vnc.html .

    novnc

You can repeatedly use the alias `dros` to launch a bash shell in a new ROS 2 container that:

* directs any GUI output to my _novnc_ instance (so the GUI will appear in my web browser);
* bind-mounts my ROS workspace directory (defined in `DROS_WS`) to the directory `/root/ros2_ws` in the container.

I'll refer to these bash shells that run in a ROS2 container as `dros` shells.

    dros

## Example Use

Open a terminal and start the _novnc_ container:

    novnc

In a `dros` shell, start the _turtlesim_ node:

    ros2 run turtlesim turtlesim_node

In a `dros` shell, start the _turtle_teleop_key_ node:

    ros2 run turtlesim turtle_teleop_key

In a `dros` shell, start the _rqt_graph_ application:

    rqt_graph

You should be able to drive the turtle and see it move at http://localhost:8080/vnc.html . You should also be able to see the rqt_graph window.

## References
See: 

* https://hub.docker.com/r/theasp/novnc
* http://docs.ros.org/en/rolling/index.html

Inspired by https://github.com/nebohq/mac-ros

