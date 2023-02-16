**Objective: Configure and observe a simple routed network.**

Goals:

* Configure a network
* Observe the Layer 2 header changes as a packet crosses a router
* Recognize the role of the default gateway

[Doc Link](https://docs.google.com/document/d/1JigHc94TAIqqK6ZUHkF4eX2tLv43u4xUNOblOl8hxfE/edit?usp=sharing)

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

* FastEthernet0/0(PC3) 

![image](https://user-images.githubusercontent.com/113212665/219248766-d1b0e7a8-b6d2-44a3-9b48-b7970e6127b2.png)

* FastEthernet1/0(Ping Me)

![image](https://user-images.githubusercontent.com/113212665/219248872-4cefe742-b23a-4695-85ba-ed3e33c4ce48.png)

* FastEthernet2/0(Switch0) 

![image](https://user-images.githubusercontent.com/113212665/219248941-f9423159-f815-4112-83ce-8681b9f0b30c.png)

_THESE THREE IPS WILL BE USED AT THE DEFAULT GATEWAY IP ADDRESSES SINCE YOU ARE TECHNICALLY CONNECTING 3 LANS_ 

**4.  Set the appropriate IP's to your workstation's. Workstations IP should be in same network as default gateway.**

**IP addresses for the PCs**

* Ping Me(Ethernet1/0) 

![image](https://user-images.githubusercontent.com/113212665/219250590-ee4fa3c2-f201-44a0-9a0f-e298c9abd976.png)

![image](https://user-images.githubusercontent.com/113212665/219249195-a08f944e-4d49-404f-a699-a667c3d82ac4.png)

* PC3 (FastEthernet0/0)

![image](https://user-images.githubusercontent.com/113212665/219250519-bd756937-5ce7-4820-b3b2-81e212a38fdb.png)

![image](https://user-images.githubusercontent.com/113212665/219249325-c3d20b1e-9b48-46d2-906b-0564529ffba6.png)

* PC HELLO! 

![image](https://user-images.githubusercontent.com/113212665/219250428-2503fc23-17af-4d01-b081-1edd0f3f0d74.png)

![image](https://user-images.githubusercontent.com/113212665/219249736-f9d82484-8bfa-436c-80b9-69e78d22c1fc.png)

* PC1

![image](https://user-images.githubusercontent.com/113212665/219250377-cd1041df-5a16-4c3c-91cd-76563882f7d9.png)

![image](https://user-images.githubusercontent.com/113212665/219249888-f7cde70a-e4ba-46de-b548-334dfdf53560.png)

* PC2

![image](https://user-images.githubusercontent.com/113212665/219250332-bb8e795d-09a7-48c4-8aed-9635875bb928.png)

![image](https://user-images.githubusercontent.com/113212665/219249975-de5b640e-43a7-4a93-b45f-8d78868f407f.png)

**5.Once all of the interfaces are configured, try pinging from HELLO! laptop to Ping Me laptop**

_successful ping from HELLO!(192.168.3.30) to Ping Me(192.168.2.10)_

![image](https://user-images.githubusercontent.com/113212665/219251090-e7c79e02-677f-4c29-8504-30724260f7af.png)

**Diagram of Understanding:**

![image](https://user-images.githubusercontent.com/113212665/219253180-3bd8a9e1-3719-4dba-8ec7-2ef4a370346b.png)

_the router is connecting LANs, the switch is connecting the PCs_ 

### Part 2: Packet Capture Observation

1. Install a Sniffer between the switch and the router 

* Go to end devices and drag the sniffer onto the screen 

![image](https://user-images.githubusercontent.com/113212665/219254320-0cd0c5e8-7e21-4975-955e-82be151a9eb2.png)

* Connect the switch and the router to the sniffer

![image](https://user-images.githubusercontent.com/113212665/219255525-8145fb8e-af6e-4c5a-9377-6d67375d6b5d.png)

_I had to use the copper cross over wire to connect the switch to the sniffer_ 


**2. Using the sniffer inspect packets going from HELLO! to Ping Me and back.  Ping both ways**

![image](https://user-images.githubusercontent.com/113212665/219255875-6499a74a-33d0-4abe-a5bb-dc8245ff3790.png)

![image](https://user-images.githubusercontent.com/113212665/219256329-4ea1eeb6-56f3-4347-8914-81006ac9ac96.png)

**3. Replace switch with a hub and repeat above steps**

![image](https://user-images.githubusercontent.com/113212665/219256690-aebc5a5e-bd73-42d1-8044-57f2250664a0.png)

* GUI with hub

![image](https://user-images.githubusercontent.com/113212665/219256866-23866517-b57d-42d2-8472-684d31d2691d.png)

**What was different about the sniffer information when it was connected to a hub?**

The hub sniffer GUI only displayed the ARP and ping packets that were broadcasted. The switch sniffer GUI had a lot more packets that were travelling such as STP and DTP.





