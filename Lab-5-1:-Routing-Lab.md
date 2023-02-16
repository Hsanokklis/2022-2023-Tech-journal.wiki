**Objective: Configure and observe a simple routed network.**

Goals:

* Configure a network
* Observe the Layer 2 header changes as a packet crosses a router
* Recognize the role of the default gateway

Doc Link 


***

### Part 1: Building the Network 

**1. Connect the network:**

_Use the Router-PT-Empty. You will need to add three PT-ROUTER-NM-1CFE Modules to the router_

* Go to the physical tab of the router

![image](https://user-images.githubusercontent.com/113212665/219229377-d931cab3-bb84-41b2-ae58-e9675f44a381.png)

* Turn off router

![image](https://user-images.githubusercontent.com/113212665/219229548-f75a8d7c-803a-475e-ab39-3a473e1c5e7a.png)

* Drag 3 PT-Router-NM-1CFE modules to the rightmost slots in the router

![image](https://user-images.githubusercontent.com/113212665/219229680-347a44e3-a76b-4d9d-b213-43bc142d76f7.png)

![image](https://user-images.githubusercontent.com/113212665/219229706-4e561434-4410-4aed-aa75-91ec9e00c987.png)

2. Connect the devices on your network

_IF THE SWITCH SAYS EMPTY IT WILL NOT HAVE ETHERNET PORTS TO CONNECT TO (use Switch-PT not empty or add ethernet ports)_ 

* PC HELLO!(FastEthernet0) --> Switch0(FastEthernet0/1)

* PC1(FastEthernet0) --> Swicth0(FastEthernet1/1)

* PC2(FastEthernet0) --> Swicth0(FastEthernet2/1) 

* PC3(FastEthernet0) --> RouterPT(FastEthernet0/0)

* PC Ping Me(FastEthernet0) --> RouterPT(FastEthernet1/0)

* SwitchPT(FastEthernet3/1) --> RouterPT(FastEthernet2/0)

_YOU SHOULD USE A COPPER-CROSS OVER CABLE WHEN CONNECTING DEVICES ON THE SAME OSI LAYER(HUB-HUB, PC-PC, PC-ROUTER, PC-PRINTER)._ 

_COPPER STRAIGHT-THROUGH WIRES ARE USED TO CONNECTED DEVICES OPERATEING AT DIFFERNT OSI LEVELS(HUB-ROUTER, SWITCH-PC)_

![image](https://user-images.githubusercontent.com/113212665/219233616-6547e2a5-0c36-4305-865e-dc238ce57cb8.png)

**3. Configure the IPs on the router interfaces. You will need 3 different network/IPs**

* FastEthernet0/0 

![image](https://user-images.githubusercontent.com/113212665/219234565-deb0c17d-c09b-4f23-a6de-26b69e8fc9d5.png)

* FastEthernet1/0

![image](https://user-images.githubusercontent.com/113212665/219234527-38c1c2b9-0bd7-4754-bb4c-ec6c105312be.png)

* FastEthernet2/0 

![image](https://user-images.githubusercontent.com/113212665/219234771-3e01c14b-cf5a-49aa-a14f-3956e5e1f718.png)


4.  Set the appropriate IP's to your workstation's. Workstations IP should be in same network as default gateway. 






_the router is connecting LANs, the switch is connecting the PCs_ 

