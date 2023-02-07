## Install Debian on the Beaglebone Black
Download the latest Debian image from https://beagleboard.org/latest-images

I used the image `bone-debian-10.3-iot-armhf-2020-04-06-4gb.img.xz` because I don't want to waste space, boot time and power running a desktop.

Follow the instruction on https://beagleboard.org/getting-started#update to burn that image onto a microSD card.

I could not flash the eMMC of my BBB because it is a BBB revision C, which only has 2GB of eMMC storage.

### Use the whole SD card
Run `sudo /opt/scripts/tools/grow_partition.sh` to expand the partition to use the full SD card, as described in
https://elinux.org/Beagleboard:Expanding_File_System_Partition_On_A_microSD.

## Upgrade the Kernel and set up the WiFi
Follow the instructions at https://beagleboard.org/upgrade, which includes instructions for setting up the WiFi.

My USB WiFi dongle gets ignored (it's light doesn't even come on) unless I plug it in **after** Debian has booted up.

In order to SSH to the BBB from my Apple Mac, I needed to add the following to a file at ~/.ssh/config:

    ServerAliveInterval 100
    Host beaglebone.local
        KexAlgorithms +diffie-hellman-group1-sha1
        HostKeyAlgorithms=+ssh-rsa

## Setting up the Python IO Library (Adafruit_BBIO) for BBB
Following the instructions at https://learn.adafruit.com/setting-up-io-python-library-on-beaglebone-black/installation-on-ubuntu:

Install the dependencies:

    sudo apt-get update
    sudo apt-get install build-essential python-dev python-setuptools python-pip python-smbus -y

Since the upgrade steps above seem to have installed a recent version of the DTC (Device Tree Compiler), I skipped the step to patch the DTC.

Install the BBIO library:

    sudo pip install Adafruit_BBIO

Test that the library is installed:

    sudo python -c "import Adafruit_BBIO.GPIO as GPIO; print GPIO"

You should see something like this:

    <module 'Adafruit_BBIO.GPIO' from '/usr/local/lib/python2.7/dist-packages/Adafruit_BBIO/GPIO.so'>