## Summary: 

[Doc Link](https://docs.google.com/document/d/170zB6ifn8f0XoTQ0BxRgiB7UQQOPqdXtGed9SAZmKCo/edit?usp=sharing)
***

### Part 1: Analyze Traffic to a Remote Network (different LAN)

1. Analyze the ICMP  Response from Google

![image](https://user-images.githubusercontent.com/113212665/218133195-3332661f-d7c8-44b7-a449-708ba4078a62.png)

Pinging Google 

_Source address: 00:0c:29:6f:4e:25_

_Destination address: ec:13:db:c8:8e:81_

![image](https://user-images.githubusercontent.com/113212665/218133336-644efc0b-fca3-433a-95b0-3597c7805fac.png)

**Does the source MAC address look familiar from prior labs? Do you think it is the Google Server's MAC address?**

Yes, the MAC address is the address of the default gateway. It is not the Google Server MAC address because we cannot access Google's LAN so we can't see the server MAC address. 

### Part 2: Examine both sides of a ping 

1. From your workstation, ping your partner's IP and make sure you get a response 

![image](https://user-images.githubusercontent.com/113212665/218134974-45b5bc1c-6ff0-407f-8b75-d79df7c103ee.png)

_Pinging Lily's workstation_

2. On your workstation analyze the capture. 

**What are the source and destination MACs in the ping reply**

_source: 00:0c:29:6f:4e:25_

_Destination: 00:0c:29:6c:b9:7e_

**What is your partner's MAC address?**

_00:0c:29:6c:b9:7e_

**Does the MAC address match the address from your traffic capture?**

My MAC address is the same, but the address that I am pinging now has a different MAC because it's has a different destination. 

### Part 3: Capture both sides of the ping request 

**On your workstation, what is the source and destination MACs from the pings?**

_Source: 00:0c:29:6f:4e:25_

_Destination: 00:0c:29:6c:b9:7e_


My ping request: 

![image](https://user-images.githubusercontent.com/113212665/218137209-c938b49a-a79f-49ad-aa00-a9395273b446.png)

Lily's ping request: 

![image](https://user-images.githubusercontent.com/113212665/218138538-be388ead-3dba-4a5e-a969-6d55b61b602c.png)




