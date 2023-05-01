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
Set-up the Ubuntu repo and keys:
```
sudo apt install software-properties-common
```
```
sudo add-apt-repository universe
```
```

```
```
```
```
```