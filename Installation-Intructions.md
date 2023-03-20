The following instructions are provided to setup the environment to execute the examples provided in the textbook and to solve the assignments given in the CSE180 class ("Introduction to Robotics") offered at the University of California, Merced.

It is assumed you have Ubuntu 20.04 installed and it is recommended you install the binary packages.

* Install ROS2 Foxy: follow instructions for Desktop Install on https://docs.ros.org/en/foxy/Installation/Ubuntu-Install-Debians.html.
* Install Gazebo: `sudo apt install ros-foxy-gazebo-*`
* Install the turtlebot packages: `sudo apt install ros-foxy-turtlebot3*`  (you can skip this step if you do the optional step described below)
* Install the nav2 packages: `sudo apt install ros-foxy-navigation2 ros-foxy-nav2-bringup` (see also https://navigation.ros.org/build_instructions/index.html for more details)
* Install colcon: follow instructions on https://colcon.readthedocs.io/en/released/user/installation.html
* Optional: Install additional ROS2 packages: `sudo apt install ros-foxy-*`  (be patient -- this will take some time and a lot of space!).
* It is advised that you add the following command to your startup scripts (e.g., .basrc)
 `source /opt/ros/foxy/setup.bash`
