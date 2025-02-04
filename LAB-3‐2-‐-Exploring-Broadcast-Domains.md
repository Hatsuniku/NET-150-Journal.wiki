in this lab I analyzed ICMP responses and found out when MAC addresses are sent to the computer


![image](https://github.com/user-attachments/assets/56fb30b0-75b4-43b3-9f21-5d5cfd09a8fe)


the first step of this lab is to ping google 8.8.8.8 with a Wireshark capture open
we find out that the resulting capture will have the source of your computers MAC address and the destination as your routers MAC address

but if you ping a computer on the same network and then that computer pings you back you will find that. My pings show my MAC as the source and theirs as the destination and their pings show their MAC as the source and mine as the destination. They are both flipped but have the same two MAC addresses because it is the same two computers relaying to each other.
