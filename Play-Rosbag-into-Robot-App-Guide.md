## 0. Install Terminator (optional)

Terminator is a terminal emulator that allow you to split your terminal in more tabs that you can use and see simultaneously. It can be useful to work with ROS.

Note that Terminator will open instead of Terminal when pressing **Ctrl + Alt + T**, but not in the context menu (**Open Terminal Here**).

Use these commands to install Terminator:

`sudo add-apt-repository ppa:gnome-terminator`

`sudo apt-get update`

`sudo apt-get install terminator`

In case you want to remove it:

`sudo apt remove terminator`

## 1. Setup ROS

### 1.1. Remove previous ROS versions (not tested yet)

Execute:

`sudo apt-get purge ros-*`

`sudo rm -rf /etc/ros`

Check your .bashrc file to remove ROS configuration lines.

`gedit ~/.bashrc`

### 1.2 Install

Follow this [guide](http://wiki.ros.org/noetic/Installation/Ubuntu) to install ROS Noetic on your Ubuntu 20.04 LTS.
Install the **desktop-full** version.

### 1.3 Check if it works

Open a terminal and run:

`roscore`

If everything is ok, open another terminal tab and run:

`rostopic list`

It should output two topic names.

## 2. Create and build a workspace

Note: these commands won't work if you have not followed this [guide](http://wiki.ros.org/noetic/Installation/Ubuntu) till the end.

Create the workspace:

`mkdir -p ~/catkin_ws/src`

Navigate into it:

`cd ~/catkin_ws/`

Build the workspace:

`catkin_make`

After you have successfully built the workspace, run this command to source it into your terminal sessions automatically:

`echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc`

Now run this command:

`echo $ROS_PACKAGE_PATH`

and verify that the output is similar to this one:

`/home/youruser/catkin_ws/src:/opt/ros/kinetic/share`

## 3. Create a Package

Navigate into your brand new catkin workspace and create a package:

`cd ~/catkin_ws/src`

`catkin_create_pkg app_testing std_msgs rospy roscpp`

Note: app_testing is just a name, you can give it the name you like most.

Now build the package by rebuilding the workspace:

`cd ~/catkin_ws`

`catkin_make`

Finally you should close your terminal session and open a new one to source your update to the catkin workspace, or you can source it manually (see Sec. 2)

## 4. Create a Launch File