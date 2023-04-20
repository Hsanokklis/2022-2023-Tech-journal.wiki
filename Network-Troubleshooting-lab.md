**Objective:**

Solve common network issues following an organized approach that incorporates some or all of the 6 troubleshooting methodologies.

**Goals:**

* Practice implementing the 6 troubleshooting methodologies to solve network issues
* Analyze the approach taken and explain the methods used
* Review network principles learned during the course including layer 2 and 3, routing, VLANs

*** 

### Challenge  1: 

**Foster Laptop should be able to ping Skiff Laptop**

![image](https://user-images.githubusercontent.com/113212665/233233545-7b6be75f-3458-4683-906a-7189fa3fdce4.png)

* Problem: Skiff laptop didn't have a default gateway assigned. Once I assigned the default gateway Foster laptop was able to ping skiff laptop.

![image](https://user-images.githubusercontent.com/113212665/233232301-81b363bd-990b-40f1-9aeb-bbfc3888c968.png)


### Challenge 2: 

**Foster Laptop should be able to ping Skiff Laptop**

![image](https://user-images.githubusercontent.com/113212665/233233380-4c5c29fb-63cd-4f72-bdd5-f9a3f103ef8b.png)

* Problem 1: The port on for the F0/1 interface on the CNCS router was turned off, so I turned it back on 
* Problem 2: The F0/1 interface was not configured with a IPv4(default gateway) and the subnet mask 

![image](https://user-images.githubusercontent.com/113212665/233233331-6889bcc2-848b-4213-9ed9-a0fad1acdab5.png)

### Challenge 3: 

**PC0, PC1, PC2, PC3 should all be able to ping PC4**

![image](https://user-images.githubusercontent.com/113212665/233236766-2c77dc41-5659-4dde-addb-e73958ed3b17.png)

Problem: The configurations for the interfaces on the router were switches and written wrong in the note someone wrote. 

Method: 

* I first checked the router and all the PCs to make sure they had the correct gateway 
* then I tested connectivity, I tried pinging the router with the 4 PCs attached and they couldn't ping it so I knew there was something wrong with the router. 

![image](https://user-images.githubusercontent.com/113212665/233236906-6f77c813-962f-460c-98ce-7ef4cd423a5b.png)

### Challenge 4: 

**PC0, PC1 should be able to ping PC2**

![image](https://user-images.githubusercontent.com/113212665/233238095-a80634d0-bdf9-4cfe-93b0-140481121e2c.png)

Problem: There was a missing static route on router3 

Method: 

* I checked the default gateways and IPv4s for all the devices 
* I watched the ping from PC0 to PC2 and saw that the ping could reach PC2 but it could not reply back and it failed at Router3, so the problem was at router 3


### Challenge 5: 

* All PC's should be able to ping each other

![image](https://user-images.githubusercontent.com/113212665/233242481-309d41e8-42ed-4637-9181-9f147305e17f.png)

Problem: The VLAN numbers were not configured correctly for the 2 switches

Method:

* I tried to ping PC's on their own VLANs and notices that I could not do that 
* I went through the all the VLAN databases to see if they all had the correct VLAN numbers 
* 




















