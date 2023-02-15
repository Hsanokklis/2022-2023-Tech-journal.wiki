### Summary: 

Goals:

* Observe the Layer 2 header changes as a packet crosses a router
* Recognize the role of the default gateway

Doc link

***

### Part 1: Configuring the Network

**1. Download the file and open it in packet tracer, it should look like this**

![image](https://user-images.githubusercontent.com/113212665/218629834-451580f9-b291-4c73-8b91-cf943350ef61.png)


**2. Assign the following IP addresses and subnet masks to the PCs**

_What is a subnet mask?_ 

It's used to divide Ip addresses into 2 parts. One part identifies the host computer and the other identifies the network it belongs to. 

![image](https://user-images.githubusercontent.com/113212665/218629950-b46ddda9-920b-40d4-8c63-c5f602664e15.png)

**3. Since we'll be pinging across different networks, we'll need to define the gateway addresses for our PCs.**

* to define the default gateway for a PC go to PC --> Config --> settings(make sure its static) 

_Define default gateway?_

The default gateway allows for connection between networks. If you are on a LAN and you want to communicate with google, you have to go through the default gateway first. 


**4. Enter the following gateway IPs for each PC:**

![image](https://user-images.githubusercontent.com/113212665/218630442-877baf07-3282-4b71-b65a-3033a252eb4c.png)

**5. Now we need to set the IP/gateway on the multilayer switch to match the configurations we did on the PCs **

![image](https://user-images.githubusercontent.com/113212665/218630805-d3170965-df43-469f-9fc2-b9ab289ac7ec.png)

* go to switch --> config --> Interface(FastEthernet0/1 etc) 

**6. Enter the following IPs on these interfaces:**

![image](https://user-images.githubusercontent.com/113212665/218631019-deacc14a-bf14-4d20-89b8-01c13f8f0826.png)

**7. Once all of the interfaces are configured, try pinging PC1 and PC2 from PC0. If configured correctly, the pings should succeed!**

* Pinging PC1 from PC0

![image](https://user-images.githubusercontent.com/113212665/218631576-fc32a9bd-cc9c-4127-a712-e9259d1e2dfd.png)

* Pinging PC1 from PC0 

![image](https://user-images.githubusercontent.com/113212665/218631612-ccc3f674-5777-4b46-894a-993d7d15676c.png)

### Part 2: Packet Tracer Simulation Mode

**1. Click on the Simulation button in the bottom-right corner of the Packet Tracer window.**

![image](https://user-images.githubusercontent.com/113212665/218631782-b3942d26-1a1f-4fb3-a0b4-32cee4f96e46.png)

**2. Click Show All/None and then click edit filters and choose ICMP in the IPv4 section**

![image](https://user-images.githubusercontent.com/113212665/218631922-2a817c9f-a9ad-455b-9877-ad1f49d11a6d.png)

**3. ping PC1 from PC0. The initial ping packet should appear in the simulation window.**

_you can see the ping in the event list_ 

![image](https://user-images.githubusercontent.com/113212665/218632662-ac1bb447-d81f-43de-93f8-5fdb3a73b806.png)

_you can watch the packets go between the switch and each other_ 

![image](https://user-images.githubusercontent.com/113212665/218632749-bab9d85d-28fc-4f37-90e3-fc56a81494ad.png)

**4. Click on the packet as it arrives at the switch.**

* It shows the OSI model 

![image](https://user-images.githubusercontent.com/113212665/218633250-26a53a64-92f1-44e9-90b3-4d7fd472f695.png)

*If you click on the inbound details it shows how details are formatted in the packet 

![image](https://user-images.githubusercontent.com/113212665/218632975-4ff69648-ef23-4cf2-8887-729fec252736.png)


**What is the Source and Destination MAC address of the packet as it arrives at the switch?**

![image](https://user-images.githubusercontent.com/113212665/218633454-7a5ebb56-73ac-472f-bbdc-a60e24485903.png)![image](https://user-images.githubusercontent.com/113212665/218633393-1e04587b-f56e-4330-ac6b-581d0b40b6aa.png)

**What is the Source and Destination MAC address of the packet as it leaves the switch?**

![image](https://user-images.githubusercontent.com/113212665/218633821-8e73d12e-0dd6-4bd4-b38d-4142bb9ff993.png)![image](https://user-images.githubusercontent.com/113212665/218633844-d4d94c88-5c0a-46a8-8663-98b6d08fa5d2.png)

**Why does the Destination MAC of the packet arriving at the switch match the Source MAC of the packet leaving the switch?**

This is because PC0 first destination is really the switch, so that will be the destination of the packet arriving at the switch. The packet leaving the switch will be leaving from the source which is technically the switch so it will be the same as the previous destination. 


How do you set the gateway address on a workstation in Packet Tracer?
How do you set the IP and subnet mask on different interfaces of a multilayer switch?
How do you enter simulation mode in Packet Tracer?
How do you set which types of packets you want to see in Simulation Mode?



