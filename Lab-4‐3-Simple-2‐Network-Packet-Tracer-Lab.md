This lab is about understanding how packets cross through routers to switches to devices
---

the first part of the lab is to set up a router connecting two switches each with their own devices on them
![image](https://github.com/user-attachments/assets/bf599359-31c4-42e1-918b-0c98fccf2dcf)
--- 
MAKE SURE TO TURN ON PORT STATUS 
do this by checking the box for each ethernet connection
![image](https://github.com/user-attachments/assets/93754fb2-7e3c-41ff-9e27-14774a317d18)
--- 
set the default gateways in the router on each of their respective connections
![image](https://github.com/user-attachments/assets/a41a4a2a-bba6-4f06-833d-d226baf76583)

then add in ipv4 addresses for both the server and laptop ( click on them and check the config settings then FastEthernet0)

![image](https://github.com/user-attachments/assets/2876276b-8eb3-4130-a945-45f2a918cced)


then set default gateway (in the global settings tabs on each devices)
![image](https://github.com/user-attachments/assets/3f88840e-ad43-43f7-95f2-6a390b5636a3)
---
ping from the laptop to the server using the ip address (do not use the default gateway)

![image](https://github.com/user-attachments/assets/69614bd6-3811-4792-8c3b-c3a04b5bc1cc)
--- 
now use simulation mode (bottom right) then open the web browser on the the foster laptop then enter the ip address of the server
![image](https://github.com/user-attachments/assets/21cf0963-a454-4ce3-a3cd-c216a5b7912b)
and start the simulation until you see a HTTP packet with in and out layers
![image](https://github.com/user-attachments/assets/7083bc64-3c8b-4358-82d5-c85a1b4ba001)
---
go back to the real time mode then save the vram on then turn off the router on physical mode 
![image](https://github.com/user-attachments/assets/25300bc3-4554-4d68-9824-9eead8d6427d)
if you did this correctly the router should still hold the ipv4 and subnet.

