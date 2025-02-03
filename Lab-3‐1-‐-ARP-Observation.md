this lab is to understand how ARP broadcasts work and how pings work during ARP broadcasts


### Commands 
- ipconfig to find domain name 
- ARP -d clears the ARP cache 
- ARP -a Shows current ARP  connections 
### lab 
I initially ran into the trouble of not having the request pop up and figured out that there can be quite a bit of delay in it 

I first went into a command prompt with administrator privileges and pulled up wire shark alongside it.
I then used ARP -d to clear the ARP cache. started a capture and pinged the default gateway 
![image](https://github.com/user-attachments/assets/2aa7ad37-ec8d-41c1-a0ef-ea2c215eaa02)


It is important to understand that MAC addresses cannot be seen out of Local Area Networks 