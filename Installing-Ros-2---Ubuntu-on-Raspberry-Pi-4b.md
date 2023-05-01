# Install Ubuntu
Using [Raspberry Pi Imager](https://www.raspberrypi.com/software/), install latest Ubuntu, Ubuntu Server 22.04.2 LTS (64 bit) in my case.
Use the advanced options to set the Wifi details, host name and user name/password.

On first start, wait a five minutes before logging in. The log-in prompt appears long before a set-up program called cloud-init completes.

See https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi

# Install ROS 2
Follow the instructions in [the ROS documentation](https://docs.ros.org/en/rolling/Installation/Ubuntu-Install-Debians.html). In my case, this entailed the following.
Check that the `UTF-8` local is installed:
```
local
```
Set-up repositories and keys:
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
Install ROS 2
```

```
```

```
```

```
```

```
```

```