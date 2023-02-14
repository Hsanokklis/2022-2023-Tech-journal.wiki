**Objective: Configure and observe a simple routed network.**

Goals:

* Configure a network
* Observe the Layer 2 header changes as a packet crosses a router
* Recognize the role of the default gateway

Doc Link 


***

### Part 1: Building the Network 

**1. Connect the network:**

PC HELLO!(FastEthernet0) --> Switch0(FastEthernet0/1)

PC1(FastEthernet0) --> Swicth0(FastEthernet1/1)

PC2(FastEthernet0) --> Swicth0(FastEthernet2/1) 

PC4(FastEthernet0) --> RouterPT(FastEthernet0/0)

PC Ping Me(FastEthernet0) --> RouterPT(FastEthernet1/0)

SwitchPT --> RouterPT(FastEthernet4/0)

![image](https://user-images.githubusercontent.com/113212665/218794661-48f7eeee-16cf-4b78-a13d-a8e7f5781286.png)

**2. Configure the IPs on the router interfaces. You will need 3 different network/IPs  Deliverable 2: Screen capture of router IP settings.  5 points**

![image](https://user-images.githubusercontent.com/113212665/218795072-47961676-c39a-4d85-8dd4-692998d42364.png)

_the router is connecting LANs, the switch is connecting the PCs_ 

