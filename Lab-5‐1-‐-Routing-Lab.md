this lab we learn how to use a packet sniffer | setup empty routers and switches | Make IP addresses | Setup computers connected to a router and to a switch.
---

Start out by creating this setup in cisco packet tracer and make sure to (use the PT-Empty router and switch for this)
![image](https://github.com/user-attachments/assets/812bd205-6909-44a7-a0fa-01753e1ee2df)

--- 
How did you connect to a router?
An Important component of this lab is that each connection to the router needs its own default gateway. next each device needs its own Ip. devices in this case being the PCs. (the default gate way has to has to have different characters than the Ip's on it Example Ip: 192.168.10.1 Default Gateway: 192.168.10.20) When connecting individual PCs to the router you must use a copper crossover cable. Another part of individually connected pcs is that they each need their own default gateway. 

(Do not forget to turn port status on this is located in each port in the settings of the router)

![image](https://github.com/user-attachments/assets/8d1c9b93-ba5b-4f26-9a6e-6ce3bda29965)
--- 
Once you have this set up put a sniffer in-between the router and the switch but use a copper crossover cable between the switch and the router
Then ping from one device to a device across the sniffer. Find the ICMP packet in the sniffer and identify the source and destination to make sure it is the correct packet

![image](https://github.com/user-attachments/assets/f0731d85-1fa7-4496-a6db-4ddba6c1241b)
![image](https://github.com/user-attachments/assets/b65dd3db-e801-4294-8e6a-e3807818591f)




