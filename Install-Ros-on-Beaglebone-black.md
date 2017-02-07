### Now I have Ubuntu 16.04 on my beaglebone black, so next step is install Ros on beaglebone black.   
### You can find the steps from wiki page of Ros: http://wiki.ros.org/indigo/Installation/UbuntuARM   
### And also you can follow my steps here:   
### After connecting to the internet, do the following steps:    
**1.Setup your sources.list**   
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'    
**2.Set up your keys**     
sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116    
**3.Installation**    
sudo apt-get update    
And choose one package to install from below.    
(1)Desktop-Full Install: (Recommended) : ROS, rqt, rviz, robot-generic libraries, 2D/3D simulators, navigation and 2D/3D perception    
   sudo apt-get install ros-kinetic-desktop-full    
(2)Desktop Install: ROS, rqt, rviz, and robot-generic libraries    
   sudo apt-get install ros-kinetic-desktop    
(3)ROS-Base: (Bare Bones) ROS package, build, and communication libraries. No GUI tools.     
   sudo apt-get install ros-kinetic-ros-base     
(4)Individual Package: You can also install a specific ROS package (replace underscores with dashes of the package name):   
   sudo apt-get install ros-kinetic-PACKAGE    
   e.g.     
   sudo apt-get install ros-kinetic-slam-gmapping    
To find available packages, use:   
   apt-cache search ros-kinetic   
**4.Initialize rosdep**   
sudo rosdep init    
rosdep update    
**5.Environment setup**    
echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc    
source ~/.bashrc    
**6.Getting rosinstall**    
sudo apt-get install python-rosinstall    
    
Now we finish installing Ros on beaglebone, you can try to use it now.