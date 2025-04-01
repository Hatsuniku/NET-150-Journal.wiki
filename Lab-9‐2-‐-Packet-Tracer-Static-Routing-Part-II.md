# Overview
In this lab setup two routers with two networks each then connect it with static routes 
# Lab
![image](https://github.com/user-attachments/assets/e9ddad21-c6ee-4098-a5c6-4b0769229fb6)
Ip route 10.0.0.0 255.255.254.0 192.168.0.1
Ip route 10.0.2.0 255.255.255.0 192.168.0.1 
Ip route 10.0.3.0 255.255.255.128 192.168.0.2
Ip route 10.0.3.128 255.255.255.192 192.168.0.2
Using Ip route commands in the routers and building a sub net table 
![image](https://github.com/user-attachments/assets/a1399e53-34da-488b-a820-c82312f26f17)
)
And remember these rules when subnetting 
Network address should always be even 
Highest useable should be even 
Broadcast should be odd 
Your first useable should be odd
The highest useable Ip is 2 below the start of the next network 

