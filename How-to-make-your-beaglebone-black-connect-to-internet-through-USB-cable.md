https://www.youtube.com/watch?v=fzRVVtGNfj8     
If you want to update or install, first you need connect it to the internet.    
I was trying hard to install tightvncserver as I mentioned yesterday, and today I found that is because i dont have internet, so first thing is connect to internet.    
And if you have a ethernet cable, then everything gonna be easier.    
And for me I dont have, so I need to connect it by usb cable.    
And this video works well. I tried many other ways but nothing worked in my case.    

Now is the things I did:   
1.plug your beaglebone black to your computer    
2.Go to settings of your computer and set the internet.    
3.Use Putty to communicate with your beaglebone black   
4.After login then write:   
 # sudo su    
 # /sbin/route add default gw 192.168.7.1    
5.Then try   
 # Ping 8.8.8.8    
6.if it shows PING 8.8.8.8 64 bytes from data then you success in this step    
7.In the terminal    
 # cd /etc    
 # more resolv.conf    
 # sudo nano resolv.conf      
  And then add nameserver 8.8.8.8    
  Save and leave.  （Ctrl+X，Y，Enter）  
8.Try to go to google to test if you can access to the internet     
 # In the terminal     
 # Ping www.google.com    
 if it shows that PING WWW.GOOGLE.COM 64byte from data     
  Then success.    
9.Now you can do install and update.    