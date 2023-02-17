### Summary: 



**Goals:**
* To become familiar with Cisco's network emulator tool - Packet Tracer
* To gain some more exposure to Address Resolution Protocol and Ethernet and develop a deeper understanding of the relationship between these two protocols.

[Doc Link](https://docs.google.com/document/d/1q59XmcXlE__xAh06nVTozMPezS4ymWsMWcoawFWz0YU/edit?usp=sharing)


***

**1. Use the Devices Section in the lower left to build a simple network diagram using 4 PCs and a switch**

![image](https://user-images.githubusercontent.com/113212665/218624784-f1b4206f-5a75-464e-883e-4c16f723d474.png)

**2. Hold the mouse over each computer to see the configuration. Gather information about the devices and answer the following questions**

* What is the MAC address of the ethernet adapter on PC0?

000C.CFA8.1091

* Is there an IP address?

No, there is not a IP address

_Hold the mouse over the switch to see the configuration._

* Are there IP addresses assigned?

No, there are no IP addresses assigned. 

![image](https://user-images.githubusercontent.com/113212665/218937320-2ddeb17d-3fd0-423d-a9cd-3315c7c732aa.png)

**3. Click on PC0 --> desktop tab --> command prompt**

* Type arp  –a to  see the arp table and review to see if there are any entries

![image](https://user-images.githubusercontent.com/113212665/218625222-cf0a2bc4-bdd7-49bd-99d2-f2ed100d8999.png)

_There are no arp entries_

**4. Assign IP addresses to the computers (use 4 addresses on the same network : 10.10.10.X)**

_What does it mean for PCs to be "on the same network"?_

The first 3 numbers in the IP address are called the **network ID**. This means that if 2 PCs have the same first numbers in their IP addresses, they are on the same network. The last number is called the **host ID** and its the number assigned to your host machine. 

* select the computer --> config --> FastEthernet0

_use subnet mask 255.255.255.0_

* PC 0 IP Config

![image](https://user-images.githubusercontent.com/113212665/218626305-0938fa99-6875-4681-88ee-2163711857e9.png)

* PC 1 IP Config 

![image](https://user-images.githubusercontent.com/113212665/218626550-e0c7c744-69d5-4681-9503-345a100d7ac5.png)

* PC 2 IP Config 

![image](https://user-images.githubusercontent.com/113212665/218626659-d1c851f9-0389-4c98-86c1-db2ef4cf6e48.png)

* PC 3 IP Config 

![image](https://user-images.githubusercontent.com/113212665/218626771-a5ea4f23-3166-4022-9967-f8b96dd87142.png)

**5. Examine the address table of the switch**

* go to switch --> CLI 
* Go into admin mode: 

![image](https://user-images.githubusercontent.com/113212665/218627317-79a73b82-74f3-44cc-8147-2ee412e05aa1.png)

**6. Type in show mac-address-table**

![image](https://user-images.githubusercontent.com/113212665/218627518-f5b33dea-3e4e-4cfd-8e16-6f8b332e72f3.png)

**7.Use Ethernet cables to connect  the computers to the switch**

_Use copper straight-through wires since they are unalike devices_ 

![image](https://user-images.githubusercontent.com/113212665/218627751-aedaaf03-1c24-4ebd-8f11-ae7ddfc3fe83.png)

**8. On PC0, open the Desktop and select Command Prompt.**

**9. From the command prompt on PC0, ping PC3 using it’s IP address.**

![image](https://user-images.githubusercontent.com/113212665/218628065-5088f83c-aa3a-4a2a-b120-121e8b260969.png)

**10. Now, inspect the configuration of the Switch in the CLI using show mac-address-table.**

![image](https://user-images.githubusercontent.com/113212665/218628295-902439cc-dd2e-4641-a3d2-add35a2b7e09.png)






