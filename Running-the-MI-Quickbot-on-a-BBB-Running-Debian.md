Set up Debian, as described in [Setting-Up-Debian-on-a-Beaglebone-Black](Setting-Up-Debian-on-a-Beaglebone-Black)

## Clone the code
Clone the repository onto the BBB (I have my own clone of the original repository on Github):

    git clone https://github.com/IAmContent/quickbot_bbb.git

In order to run it I had to install `numpy`, which took about an hour to run:

    pip install numpy

And the `serial` library:

    pip install serial

Run the QuickBot server, as described in https://github.com/IAmContent/quickbot_bbb, for example:

    cd ~/quickbot_bbb
    ./run.py -i 192.168.68.101 -r 192.168.68.111