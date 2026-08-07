The following instructions are provided to setup the environment to execute the examples provided in the textbook and to solve the assignments given in the CSE180 class ("Introduction to Robotics") offered at the University of California, Merced.

It is assumed you have Ubuntu 24.04 installed and it is recommended you install the Ubuntu deb packages for the Jazzy ROS 2 distribution. If you have an older Ubuntu version, you cannot install ROS2 Jazzy. The code in this repository has been developed and tested only on Jazzy and is not expected to work on other ROS 2 versions (although it may work...) See also https://docs.ros.org/en/jazzy/Releases.html for more details on ROS/Ubuntu distributions. If you have a different operating system (e.g., Windows or Mac Os), follow the instructions for Docker. 

* Install ROS2 Jazzy: follow the instructions for _Desktop Install_ on https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html.
* Next, install the nav2 and the clearpath packages: 

`sudo apt install ros-jazzy-navigation2 ros-jazzy-nav2-bringup ros-jazzy-clearpath-simulator ros-jazzy-kortex-description` 

(see also  https://docs.nav2.org/ for more details)

* Optional: Install additional ROS2 packages: 

`sudo apt install ros-jazzy-*`  

(be patient -- this will take some time and a lot of space!).
* It is advised that you add the following command to your startup scripts (e.g., .basrc)

 `source /opt/ros/jazzy/setup.bash`
