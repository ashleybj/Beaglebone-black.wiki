### Now we have Ros on our beaglebone, and our goal is to use Images to guide robot do some insertion, so one of the important steps is setting a bridge between Ros and 3D Slicer, which supports sending and receiving Transformations, Images, Strings, PolyData, Points and Pointclouds.
### Here is how I set up this function.
### There is a package called ROS-IGTL-Bridge on github to communicate between Ros and 3D Slicer, So we can just download it.
### In Ros, we need to download packages in the direction: /catkin_ws/src and the build it to active it.
### So follow the steps from the github page: https://github.com/openigtlink/ROS-IGTL-Bridge/tree/ros_igtl_bridge

## Build Instruction

Install ROS and follow the standard ROS instructions to create your ROS workspace if necessary.

$ mkdir -p ~/catkin_ws/src
$ cd ~/catkin_ws/src
$ catkin_init_workspace
$ source devel/setup.bash
Then download the ros_igtl_bridge package from GitHub:

$ git clone https://github.com/openigtlink/ROS-IGTL-Bridge/ --branch ros_igtl_bridge
and execute catkin_make in your workspace directory:

$ cd ~/catkin_ws/
$ catkin_make
Launch the test procedure for communication with 3D Slicer:

$ roslaunch ros_igtl_bridge test.launch
To simply run the bridge without sending test sample data, type:

$ roslaunch ros_igtl_bridge bridge.launch
It is possible to edit the launch files and set your IP & Port in the file. Run the node as server or client by adjusting the parameter RIB_type. Open the file and uncomment the lines:

  $ <!--param name="RIB_server_ip" value="111.111.111.111" type="str"/-->
  $ <!--param name="RIB_port" value="18944" type="int"/-->
  $ <!--param name="RIB_type" value="client" type="str"/-->
The node can be run as server or client. If you executed the test procedure, the node will send a "ROS_IGTL_Test_Transform" with random translation, a random "ROS_IGTL_Test_Point", a random "ROS_IGTL_Test_Pointcloud" including 20 points, a "ROS_IGTL_Test_String" and a "ROS_IGTL_Test_PolyData", which is a rendered model of the 3D Slicer MRHead sample data. Any data received from 3D Slicer is published to a ROS topic by the bridge node and displayed by the test node.    

### When I was in the catkin_make step, came out many errors. One of the reason is I didn't install Ros package: cv_bridge, and VTK, and after informed that I don't need these function in my project, my supervisor deleted all the related codes in the Ros-IGTL-Bridge packages, and then build them again. Then some new errors showed up, because I was install it on arm, but the code if for the Intel so there are some incompatible things. After my supervisor fixed these errors, I built it successfully.    

### Now we can connect it with 3DSlicer. Running your 3D Slicer, and go to OpenIGTLinkIF module.    
### 1.Ros as a server:      
  In 3D Slicer, add a client, in the hostname place write:192.168.7.1, then active.      
  Also run `$ roslaunch ros_igtl_bridge test.launch `    in your terminal window, then it will ask you to choose from server and client. Choose 1.server, and input socket port:18944        
  Now in 3D Slicer, active your client. If the "status" change to 'on' then congratulations, 3D Slicer now is connecting with ROS, you can send data now.         
### 2. Ros as a client      
In 3D Slicer, add a server then active.     
  Also run `$ roslaunch ros_igtl_bridge test.launch `    in your terminal window, then it will ask you to choose from server and client. Choose 2.client, input the hostname as: 192.168.7.1, and input socket port:18944     
   If the "status" change to 'on' then means 3D Slicer now is connecting with ROS as a client.      

 

