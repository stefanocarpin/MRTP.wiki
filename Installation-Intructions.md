The following instructions are provided to setup the environment to execute the examples provided in the textbook and to solve the assignments given in the CSE180 class ("Introduction to Robotics") offered at the University of California, Merced.

It is assumed you have Ubuntu 24.04 installed and it is recommended you install the Ubuntu deb packages.

* Install ROS2 Jazzy: follow the instructions for Desktop Install on https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html.
* Install the nav2 packages: 

`sudo apt install ros-jazzy-navigation2 ros-jazzy-nav2-bringup` 

(see also  https://docs.nav2.org/ for more details)

* Optional: Install additional ROS2 packages: 

`sudo apt install ros-jazzy-*`  

(be patient -- this will take some time and a lot of space!).
* It is advised that you add the following command to your startup scripts (e.g., .basrc)

 `source /opt/ros/jazzy/setup.bash`
