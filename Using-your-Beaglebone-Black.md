Now is time to connect my computer with beaglebone black by SSH(Putty)   
The ip address is 192.168.7.2    
When connect it, you need to wait for about nearly 1min. And the light on the board is like only user0 in a heartbeat pattern.    
And then enter the user name: ubuntu, password: temppwd    
After logging in, I follow the video to do some easy work, like creating the first project. https://www.youtube.com/watch?v=c81tmb7WJxw      
But I met some problems again, 
1.When downloading tightvncserver, the terminal shows that “Unable to locate package tightvncserver”     
2.So I tried to upgrade and update, and then I followed some steps on google and found that i even could not update it, then I found not only tightvncserver cannot be downloaded, all the things using apt-get the package cannot be found.      
Then I realized that because the board was not connecting to the internet. So the next step is connect it to the internet.     

Beside these, I also watched some tutorial videos, and blogs, like:http://derekmolloy.ie/beaglebone/     