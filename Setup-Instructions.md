# Ubuntu 16.04

## Install ROS Kinetic

* http://wiki.ros.org/kinetic/Installation/Ubuntu

`sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'`

`sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116`

`sudo apt update`

`sudo apt upgrade`

`sudo apt install ros-kinetic-desktop`

`sudo rosdep init`

`rosdep update`

`echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc`

`source ~/.bashrc`

## Additional dependencies

`sudo apt install git htop`

`sudo apt install ros-kinetic-moveit ros-kinetic-pcl-ros`

## Setting dialout permission for Arbotix

* Replace yourUserAccount with the system account you are using

`sudo usermod -a -G dialout yourUserAccount`

`sudo reboot`

## Clone phantomx_pincher_arm repository and build:

`mkdir -p ~/phantomx_pincher_arm/src`

`cd ~/phantomx_pincher_arm/src`

`git clone https://github.com/Interbotix/phantomx_pincher_arm.git .`

`git clone https://github.com/Interbotix/arbotix_ros.git -b parallel_gripper`

`cd ~/phantomx_pincher_arm`

`catkin_make`

## Test execution with MoveIt!

`cd ~/phantomx_pincher_arm`

`source devel/setup.bash`

`roslaunch phantomx_pincher_arm_bringup moveit.launch`
