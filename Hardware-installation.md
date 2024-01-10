The robot has been built and the first few bits of software have been installed already. The next step is to install ROS2, the Linorobot2 packages and some other necessities to be able to start configuring the robot.

All of the following steps have to be installed on the robot computer.

### ROS2 and linorobot2 installation
It is assumed that you already have ROS2 and linorobot2 package installed. If you haven't, go to [linorobot2](https://github.com/NTheuws/linorobot2_software) package for installation guide. In here follow all steps until you're referd back to the hardware/this page.

### Download linorobot2_hardware

    cd $HOME
    git clone https://github.com/linorobot/linorobot2_hardware -b $ROS_DISTRO

### Install PlatformIO
Download and install platformio. [Platformio](https://platformio.org/) allows you to develop, configure, and upload the firmware without the Arduino IDE. This means that you can upload the firmware remotely which is ideal on headless setup especially when all components have already been fixed. 
    
    curl -fsSL -o get-platformio.py https://raw.githubusercontent.com/platformio/platformio-core-installer/master/get-platformio.py
    python3 get-platformio.py
    
Add platformio to your $PATH:

    echo "PATH=\"\$PATH:\$HOME/.platformio/penv/bin\"" >> $HOME/.bashrc
    source $HOME/.bashrc

### UDEV Rule
Download the udev rules from Teensy's website:

    wget https://www.pjrc.com/teensy/00-teensy.rules

and copy the file to /etc/udev/rules.d :

    sudo cp 00-teensy.rules /etc/udev/rules.d/

### Install Screen Terminal

    sudo apt install screen

<br><br>
##
<p align="left"> Previous step: <a href="RVIZ-configuration">RVIZ configuration</a></
<p align="right"> Next step: <a href="Firmware">Firmware</a></