# Install Ubuntu
Using [Raspberry Pi Imager](https://www.raspberrypi.com/software/), install latest Ubuntu, Ubuntu Server 22.04.2 LTS (64 bit) in my case.
Use the advanced options to set the Wifi details, host name and user name/password.

On first start, wait a five minutes before logging in. The log-in prompt appears long before a set-up program called cloud-init completes.

See https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi

# Install ROS 2
Follow the instructions in [the ROS documentation](https://docs.ros.org/en/rolling/Installation/Ubuntu-Install-Debians.html). In my case, this entailed the following.

## Check that the `UTF-8` local is installed
```
locale
```

## Set-up repositories and keys
```
sudo apt install software-properties-common
```
```
sudo add-apt-repository universe
```
```
sudo apt update
```
```
sudo apt install curl -y
```
```
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
```
```
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
```
```
ls /etc/apt/sources.list.d/
```
```
cat /etc/apt/sources.list.d/ros2.list
```
## Install ROS 2
```
sudo apt update
```
```
sudo apt upgrade
```
```
sudo apt install ros-rolling-ros-base
```
Optionally, initialise ROS in every Bash terminal:
```
echo "source /opt/ros/rolling/setup.bash" >> ~/.bashrc
```
# Find the device's IP address, if required
```
sudo apt install net-tools
```
```
ifconfig
```
# Install ROS Examples and test them
```
sudo apt-get install ros-rolling-demo-nodes-py
```
In one terminal:
```
source /opt/ros/rolling/setup.bash
```
```
ros2 run demo_nodes_py talker
```
In another terminal:
```
source /opt/ros/rolling/setup.bash
```
```
ros2 run demo_nodes_py listener
```

# Install Colcon
To build packages you will need Colcon installed, as described [in the ROS docs](http://docs.ros.org/en/rolling/Tutorials/Beginner-Client-Libraries/Colcon-Tutorial.html#install-colcon)
```
sudo apt install python3-colcon-common-extensions
```

# Create a Workspace
```
mkdir -p ~/ros2_ws/src
```

# Create and build a package
As described [in the ROS docs](http://docs.ros.org/en/rolling/Tutorials/Beginner-Client-Libraries/Creating-Your-First-ROS2-Package.html#create-a-package).
## Create the package
Move to the workspace's source directory:
```
cd ~/ros2_ws/src
```
Create the package and edit its configuration files:
```
ros2 pkg create --build-type ament_python --node-name my_node my_package --license MIT
```
## Build the package
cd to the workspace directory (not the src directory)
```
cd ~/ros2_ws
```
Build all of the packages in the workspace, using symlinks instead of copying files from the source (so modifications to the Python files are picked up without a rebuild):
```
colcon build --symlink-install
```
Or build a specific package:
```
colcon build --packages-select my_package
```
Optionally, initialise this workspace in every Bash terminal:
```
echo "cd ~/ros2_ws" >> ~/.bashrc
```
```
echo "source install/setup.sh" >> ~/.bashrc
```

# Back-up the SD Card
Since I'm using a Mac, I followed [these instructions](https://medium.com/@ccarnino/backup-raspberry-pi-sd-card-on-macos-the-2019-simple-way-to-clone-1517af972ca5):

1. Use the 'Disk Utility' App
2. From the menu choose `View > Show All Devices`
3. Right-click the SD card device (not the partition inside of it) and choose `Image from “<<device-name>.”`
4. Save in the format `DVD/CD master`.
5. Once the backup file has been created, change its extension from `.cdr` to `.iso`.

The backup can be written to a new SD card using [Balena Etcher](https://www.balena.io/etcher).