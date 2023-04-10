Package creation and use: http://docs.ros.org/en/rolling/Tutorials/Beginner-Client-Libraries/Creating-Your-First-ROS2-Package.html

Cloning an SD Card on MacOS, according to https://medium.com/@ccarnino/backup-raspberry-pi-sd-card-on-macos-the-2019-simple-way-to-clone-1517af972ca5 :
1. Open Disk Utility.
2. Select View > Show All Devices.
3. Then right-click the **parent device** (not the image inside it) and select _Image from ..._
4. Choose _DVD/CD master_ as the format and then save.
5. Change file suffix from _.cdr_ to _.iso_
6. Use Balena Etcher to write to a new SD card of the same size.