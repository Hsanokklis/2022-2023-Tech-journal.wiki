## **Summary**: In this lab our objective was to understand the role of MAC addresses in LAN communication. To do this we used Wireshark to monitor a ping from our host computer to the default gateway, and a ping to an external website. 

[Doc Link](https://docs.google.com/document/d/1PboL3ebi2yHRsy7sfGLYeWv74gXcNEP4s6RQ7jTQii8/edit?usp=sharing)

***

## Part 1: Observe a simple capture - Ping the Default Gateway 

1. Capture a "ping" to the default gateway

use the **ip route show** command to get the Ip address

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

_MAC address of the source(host computer): 00:0c:29:6f:4e:25_

_MAC address of the destination(default gateway): ec:13:db:c8:8e:81_

3. Click on the ICMP Ping **Reply** packet 

![image](https://user-images.githubusercontent.com/113212665/215133969-b5e83f0a-9fe0-4399-a68c-979e6b483e47.png)

4. Record the Source and Destination MAC addresses of the reply packet 

![image](https://user-images.githubusercontent.com/113212665/215134265-b49d6ce3-e6f5-4b6b-aa4a-9c29db28cf14.png)

_MAC address of source(defualt gateway): ec:13:db:c8:8e:81_

_MAC address of the destination(host computer): 00:0c:29:6f:4e:25_

**Question: What is the MAC address of your workstation's NIC? What is the MAC address of the Default Gateway Router interface (NIC)?**

It is the MAC address of the Source in the request packet because the MAC address is burned into the NIC so its the same.  

![image](https://user-images.githubusercontent.com/113212665/215135365-afc1bbcb-38df-49c5-8b04-c6ab102846a2.png)

## Part 2: Observe a simple capture - Ping outside LAN IP addresses

1. Repeat the Wireshark capture of a ping - but this time use https://www.timeslive.co.za/

![image](https://user-images.githubusercontent.com/113212665/215136612-b1cc8e0a-b43f-4879-b504-101a540419c8.png)

2. What is the first IPv4 IP address from the site?

![image](https://user-images.githubusercontent.com/113212665/215165561-a088797f-0c57-4288-b406-7a711c552a6c.png)

![image](https://user-images.githubusercontent.com/113212665/215165660-ef4ab929-5047-4b54-a30d-5eff537524c5.png)

_you can find the IP address in both packet tracer and the command line when the site was pinged_

3. Click on the ICMP Ping Request packet and record the the source and destination MAC addresses. 

![image](https://user-images.githubusercontent.com/113212665/215166178-f76dfb8c-24df-40c7-812d-b3ab5387aeb8.png)

![image](https://user-images.githubusercontent.com/113212665/215166692-bf3b8b56-ac3e-4d94-bbe9-48ad0905a315.png)

_MAC address of source: 00:0c:29:6f:4e:25_

_MAC address of destination: ec:13:db:c8:8e:81_

_The reason that you don't see the MAC address for the server that the website is on is because you can't. You are only able to see the MAC of the host device and the default gateway._

__






## **Summary**: In this lab our objective was to understand the role of MAC addresses in LAN communication. To do this we used Wireshark to monitor a ping from our host computer to the default gateway, and a ping to an external website. 

***

## Part 1: Observe a simple capture - Ping the Default Gateway 

1. Capture a "ping" to the default gateway

use the **ip route show** command to get the Ip address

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

_MAC address of the source(host computer): 00:0c:29:6f:4e:25_

_MAC address of the destination(default gateway): ec:13:db:c8:8e:81_

3. Click on the ICMP Ping **Reply** packet 

![image](https://user-images.githubusercontent.com/113212665/215133969-b5e83f0a-9fe0-4399-a68c-979e6b483e47.png)

4. Record the Source and Destination MAC addresses of the reply packet 

![image](https://user-images.githubusercontent.com/113212665/215134265-b49d6ce3-e6f5-4b6b-aa4a-9c29db28cf14.png)

_MAC address of source(defualt gateway): ec:13:db:c8:8e:81_

_MAC address of the destination(host computer): 00:0c:29:6f:4e:25_

**Question: What is the MAC address of your workstation's NIC? What is the MAC address of the Default Gateway Router interface (NIC)?**

It is the MAC address of the Source in the request packet because the MAC address is burned into the NIC so its the same.  

![image](https://user-images.githubusercontent.com/113212665/215135365-afc1bbcb-38df-49c5-8b04-c6ab102846a2.png)

## Part 2: Observe a simple capture - Ping outside LAN IP addresses

1. Repeat the Wireshark capture of a ping - but this time use https://www.timeslive.co.za/

![image](https://user-images.githubusercontent.com/113212665/215136612-b1cc8e0a-b43f-4879-b504-101a540419c8.png)

2. What is the first IPv4 IP address from the site?

![image](https://user-images.githubusercontent.com/113212665/215165561-a088797f-0c57-4288-b406-7a711c552a6c.png)

![image](https://user-images.githubusercontent.com/113212665/215165660-ef4ab929-5047-4b54-a30d-5eff537524c5.png)

_you can find the IP address in both packet tracer and the command line when the site was pinged_

3. Click on the ICMP Ping Request packet and record the the source and destination MAC addresses. 

![image](https://user-images.githubusercontent.com/113212665/215166178-f76dfb8c-24df-40c7-812d-b3ab5387aeb8.png)

![image](https://user-images.githubusercontent.com/113212665/215166692-bf3b8b56-ac3e-4d94-bbe9-48ad0905a315.png)

_MAC address of source: 00:0c:29:6f:4e:25_

_MAC address of destination: ec:13:db:c8:8e:81_

_The reason that you don't see the MAC address for the server that the website is on is because you can't. You are only able to see the MAC of the host device and the default gateway._

__







