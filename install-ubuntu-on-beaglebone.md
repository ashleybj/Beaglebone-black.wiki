At first I was trying to install Ubuntu on windows system. And I followed the steps as below:    
1.Things to prepare:   
   Beaglebone Black、SD card(more than 2G)、Usb cable, PC   
2.Main Process （For windows）   
 (http://elinux.org/Beagleboard:Ubuntu_On_BeagleBone_Black)   
  The steps described here are steps you must take before installing any version  of Ubuntu described in this Wiki. These steps are for users with a Windows OS computer.    
（1）.  There is an image for flashing to the eMMC by Robert C Nelson found on this  page (look for the .img.xz file not .tar.xz) some options：    
http://s3.armhf.com/debian/precise/bone/ubuntu-precise-12.04.2-armhf-3.8.13-bone20.img.xz    
http://www.armhf.com/boards/beaglebone-black/   
https://rcn-ee.net/rootfs/2017-01-13/elinux/    
http://www.armhf.com/downloads-old/（windows）    
（2）.  After you have downloaded the .img.xz file you want, use a program such as 7zip to extract the image file      
（3）.  Once 7zip is installed, right click on .img.xz file you just downloaded and click 7zip > Extract Here, to extract the .img file    
（4）.  nsert the micro SD card into your computer (Using a microSD-to-SD or microSD-to-USB adapter is fine )     
（5）.  Use Win32 Disk Imager to write the image onto your micro SD       
（6）.  After Win32 Disk Imager has finished remove the micro SD card from your computer       
You are now ready to follow directions below that correspond to the version of Ubuntu/Debian/Sabayon you downloaded.     
3. Ubuntu On Micro SD    
（1）.After you have put the BeageBone Black Ubuntu image on a micro SD card, insert it into the powered-off BBB.    
（2）.While holding down the 'boot' button, apply power to the board. Continue to hold the 'boot' button until the USER LEDs begin to flash(in a kightrider pattern)     
（3）.Wait until all the lights off, it may take more than 20 minutes. And then take out the SDcard and connect your board with your computer again, now the system is already ubuntu. And you can use Putty to connect to your board.     
The ssh address is 192.168.7.2, user:ubuntu, password: temppwd     

I met some problems in this step. The light was in another pattern and never off. So I turned to my supervisor for help. Then we managed to install it on linux system by the following steps:      
(http://elinux.org/BeagleBoardUbuntu#eMMC:_BeagleBone_Black)    
using method 1: Download a Complete Pre-Configured Image:Demo image, flasher, raw microSD img        
And then we install it successfully.  

There is a video showing how to install linux on beaglebone black on windows. You can follow the steps showed in the video. The address is: 
https://www.youtube.com/watch?v=1V3lkhVfkwU