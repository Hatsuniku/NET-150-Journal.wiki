this lab was for making a switch and computers connect and pinging them in the cisco network emulator tool and setting Ip addresses and subnet masks 
---

## Terms 
- Subnet masks are the 32 bit binary numbers that identify a network used to determine where packets are sent
- Ip addresses are sets of characters used as identifiers for computers on networks 
---
## Lab
- This lab starts off by making a switch and 4 computers then connecting the switch to the pc's in the cisco network emulator 


![image](https://github.com/user-attachments/assets/f1a69b49-f008-46fd-9036-8e885405eb00)




you can do this by looking at the bottom left finding the switch and pcs.
- once this is done you set the Ip addresses and subnet masks 
then ping from pc0 to pc3 

![image](https://github.com/user-attachments/assets/30601913-d7c3-435b-ade8-5196d1d02fc1)
---
# Commands
### `ipconfig`
this command shows the ethernet adapter information
IPv4 Address
Subnet Mask
Default Gateway
of the computer that it is used on 
### `ipconfig /all` 
is a command that gives even more information on  Ip configuration's such as
Physical address
DNS servers 
### `ping` 
the ping command pings a internet address listed after the command
such as ping www.google.com
### `arp -a`
 shows the arp table entries 
# troubleshooting 
Don't forget the default gateway is in settings in the cisco thing while eth/0 holds the rest of the network settings like ip, or subnet mask
