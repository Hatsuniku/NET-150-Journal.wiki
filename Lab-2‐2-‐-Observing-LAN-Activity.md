In this lab I used wire shark to record ping commands on the command terminal.
## Commands
### Ip config 
this command shows network information such as the MAC address or ipv4
### Ping
the ping command allows you to send packets to an Ip address/URL
## Key words
### NIC
Network interface card
### MAC address
Media Access control
## Part 1 
### Pull up the command prompt and use the ipconfig /all command (make sure you are looking at the Ethernet adapter Ethernet section or the correct section for your device)
![{6297DC29-9037-4B32-B206-5B495B4E1B3B}](https://github.com/user-attachments/assets/48f66898-f482-4a87-b3b5-213a6a2e5f86)
### pull up wire shark and look for the ethernet section and start a capture ping your default gateway during this capture. once the ping is over end the capture using the red square in the top left
![image](https://github.com/user-attachments/assets/6163f279-ff8f-4b3f-9ebe-63058ef25bcd)
 
the The workstations mac address is ![image](https://github.com/user-attachments/assets/95f21684-38e9-4565-8b99-79a77add87d5)
 and the default gateway router is ![image](https://github.com/user-attachments/assets/9990e172-1dd6-4fa7-aa4b-38fcd7db03ac)
## Part 2 
### Ping www.timeslive.co.za while taking a capture
![image](https://github.com/user-attachments/assets/7f8af6b4-8897-4a8c-be0f-22ce8229de8d)

The Mac addresses for destination and source will be the same for both pings due to the first being your own MAC and the second being the connecting routers MAC



What is a MAC address and what are its components?
A Mac address is a hexadecimal code for each individual physical device on a system
How to get a MAC address.
 you can find an Ip address using Ipconfig /all
What is Wireshark and how to use it.
Wire shark is a Packet sniffer. A packet sniffer can be used to traffic that goes out and in certain ports. this can s 
How to find a protocol in Whireshark.
you can find what protocol a packet has by looking in the protocol tab or typing it into the apply a display filter  
