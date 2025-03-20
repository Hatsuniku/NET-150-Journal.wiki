# Overview
this lab is about setting up static routes (don't do this there is dynamic routing)

# Lab
Setting up static routes is about attaching the networks behind other routers that the router cannot see to visible Ip addresses

### Start by figuring out the routes between networks 
![image](https://github.com/user-attachments/assets/49472d2a-4041-4b39-8375-1c4f4a8fe6d1)


this can be done by going into the cli of the selected router type "enable" then type "config terminal" 
this allows you to type ip route commands into your terminal 

the commands need to be network address subnet Ip address EX: ip route 192.168.30.0 255.255.255.0 10.10.20.2 

these commands can be figured out by looking at the router ip address then subnet then the network address for the network behind it 

it would look like this for a router connecting to two other networks
R1(config)#ip route 192.168.30.0 255.255.255.0 10.10.20.2 

R1(config)#ip route 192.168.10.0 255.255.255.0 10.10.10.2 
for two networks and a connecting router 
R2(config)#ip route 192.168.10.0 255.255.255.0 10.10.20.1 

R2(config)#ip route 10.10.10.0 255.255.255.0 10.10.20.1 

R2(config)#ip route 192.168.20.0 255.255.255.0 10.10.20.1 





# Terms 
### Static routing 
