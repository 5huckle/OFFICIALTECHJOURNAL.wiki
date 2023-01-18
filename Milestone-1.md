## Server Setup

This is the entire process I went through to set up the server

### RAM Upgrade

First we unscrewed the server case and upgraded the 32GB ram to 64GB ram.

### Cables and Wiring

We used KVM (keyboard video mouse) cables to connect the switch to a monitor that we used to learn the IP address. In my case the IP address is 192.168.3.131. I am not sure if it is always an internal IP address. 

We used ethernet cables ported directly into the IPMI (IP Management Interface). This allowed for the IPMI interface to have wired connection directly.

There is also a USB with ESXi that we are using

### SETUP

After everything is installed, browse to the IP address of the server in a web browser. The username is ADMIN and the password should be written down in your notes somewhere. 

Browse to remote control > iKVM/HTML5. This will launch the iKVM/HTML5 and allow you to manage the server remotely
![image](https://user-images.githubusercontent.com/71235453/213238479-524484af-620a-4942-8587-22e6fad48525.png)

After that, you should restart the server and hit f11 at the appropriate time to go into the boot menu. From there, select general boot and select the EXSi option
![image](https://user-images.githubusercontent.com/71235453/213239793-1245631a-ede0-4c7b-98a7-334afc3a5d10.png)


