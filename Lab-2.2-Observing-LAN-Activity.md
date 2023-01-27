# Step 1: Observe a simple capture - Ping the Default Gateway 

1. Capture a "ping" to the default gateway

use the **ip route show** command to get the Ip addres 

_Ip address for the default gateway: 192.168.3.250_

![image](https://user-images.githubusercontent.com/113212665/215130628-900fb39f-565d-4125-bbbf-4d3db7694cf5.png)

2. Start capture of the Ethernet Interface 

![image](https://user-images.githubusercontent.com/113212665/215131021-38f5cb99-f0fa-4e76-80dc-0b2defbda218.png)

3. In the command prompt, ping the default gateway 

![image](https://user-images.githubusercontent.com/113212665/215131881-087b940c-9773-4ccc-8fc4-f30603779532.png)
 
## Inspect the results in Wireshark: Default Gateway Inspection

1. Click on the ICMP Ping **Request** packet

![image](https://user-images.githubusercontent.com/113212665/215132862-ae9d61fd-97be-4eea-a256-ad0ea1b6d4e3.png)

2. Record the Source and Destination MAC addresses of the request packet 

![image](https://user-images.githubusercontent.com/113212665/215133345-7c99d27a-23b2-4703-a372-85ea8e995a87.png)

3. Click on the ICMP Ping **Reply** packet 

![image](https://user-images.githubusercontent.com/113212665/215133969-b5e83f0a-9fe0-4399-a68c-979e6b483e47.png)

4. Record the Source and Destination MAC addresses of the reply packet 

![image](https://user-images.githubusercontent.com/113212665/215134265-b49d6ce3-e6f5-4b6b-aa4a-9c29db28cf14.png)





