### Objective: Demonstrate understanding of VLAN uses and limitations and simple configuration of routing between VLANs

Goals: 

* Demonstrate  need and impact of  VLANs on networks
* Recognize the distinction between logical and physical switching
* Determine the difference between Trunk and Access ports
* Configure a switch to support multiple VLANs
* Configure switch access ports
* Configure switch trunk ports

Doc Link

*** 

## Configure Switchports for VLANs

**1. On 1st Floor Switch, Go to Config/VLAN Database and add the VLANs to the switch**

![image](https://user-images.githubusercontent.com/113212665/230629531-346492f8-93d6-4f66-902f-ae1bb1ba890e.png)

**2. configure which ports are in which VLAN from Config tab by changing the VLAN number for the Access Port configuration per interface**

* FastEthernet 0/1 is VLAN 10 (ENG)

![image](https://user-images.githubusercontent.com/113212665/230630227-79dfbaa5-5b07-4d22-9cc1-390d46f6ab9d.png)

* FastEthernet 0/2 is VLAN 20 (MKT)

![image](https://user-images.githubusercontent.com/113212665/230630060-ba4b9054-5f2b-4fdc-8a03-9646b41ef0e7.png)

* FastEthernet 0/3 is VLAN 30 (ACT)

![image](https://user-images.githubusercontent.com/113212665/230630149-d97af175-99e7-4b69-8ed6-78fa49f21981.png)

_IOS command to add a VLAN to the VLAN config is "vlan 30" and then "name ACT"_

![image](https://user-images.githubusercontent.com/113212665/230631813-e8661b2b-6a47-499a-a256-60d685b6e82b.png) 

_IOS command to switch to a certian ethernet is "interface FastEthernet0/3"_ 

![image](https://user-images.githubusercontent.com/113212665/230631853-a08b23e0-dafc-4951-a59b-e9675c006a14.png)

_IOS command is "switchport access vlan 30" to configure the access port_

![image](https://user-images.githubusercontent.com/113212665/230631904-8627c787-6807-4d27-aabc-9c886362e511.png)

**3. configure the Trunk port that will be used to connect the switch to the 2nd Floor Switch**

_GigabitEthernet 0/1 change to Trunk and add VLANs 10, 20, and 30 (leaving the other default VLANs checked is fine)_

![image](https://user-images.githubusercontent.com/113212665/230630810-4922ba6a-0596-40bb-91c7-a096b93f3c83.png)

_IOS command to put it into trunk mode_ 

![image](https://user-images.githubusercontent.com/113212665/230632435-9ea1f00f-535a-472c-9d73-010ffc152b71.png)

**4. Repeat 1-3 on 2nd Floor and 3rd Floor switches**

* VLAN configuration for 2nd floor switch: 

![image](https://user-images.githubusercontent.com/113212665/230632604-84fab9d2-dc3f-4e45-a68f-8f89926268ce.png)

_FastEthernet0/1, FastEthernet0/2, and FastEthernet0/3 have been configured with access VLAN ports and VLAN numbers 10,20, and 30_

* GigabitEthernet0/1 and GigabitEthernet0/2 both configured with Trunk 

![image](https://user-images.githubusercontent.com/113212665/230632908-76ff2987-3646-4d79-832d-549f492ab74a.png)

* VLAN configuration for 3rd floor switch 

_FastEthernet0/1, FastEthernet0/2, and FastEthernet0/3 have been configured with access VLAN ports 

* GigabitEthernet0/1 configured with Trunk 

![image](https://user-images.githubusercontent.com/113212665/230806457-daae3224-a849-4c0e-a9c6-333650a7bd90.png)

##  Connect Devices

**1. Assign Appropriate IP configurations to the PC's**

**ENG-PC3**

![image](https://user-images.githubusercontent.com/113212665/230807422-648778cf-677f-47c2-b01d-b58ae1bf38aa.png)

**ENG-PC2** 

![image](https://user-images.githubusercontent.com/113212665/230808525-02a72887-af73-4137-b13d-3f953b23a5af.png)

**ENG-PC1**

![image](https://user-images.githubusercontent.com/113212665/230807618-03ae976e-7bda-446b-ba40-4635fe2c3edf.png)

*** 

**MKT-PC3**

![image](https://user-images.githubusercontent.com/113212665/230807859-3ab9af75-93a2-421a-8c84-6818ca086253.png)

**MKT-PC2** 

![image](https://user-images.githubusercontent.com/113212665/230807927-0ba9bcb3-4d93-4958-a0e7-f54fac5202fe.png)

**MKT-PC1** 

![image](https://user-images.githubusercontent.com/113212665/230808041-29098185-df02-4115-8a19-54e0f92510f4.png)

*** 

**ACT-PC3** 

![image](https://user-images.githubusercontent.com/113212665/230808165-ea69024f-9bcf-4665-b08f-1171a89c4e63.png)

**ACT-PC2** 

![image](https://user-images.githubusercontent.com/113212665/230808260-55bd4ff6-0c65-4ced-88f4-7a4e871a844b.png)

**ACT-PC1** 

![image](https://user-images.githubusercontent.com/113212665/230808368-51842232-5a7a-442e-a8e2-d2d9c6433989.png)

**2. Connect PC's to the switch on their floor.**

![image](https://user-images.githubusercontent.com/113212665/230808826-134b47b7-9c9e-49c6-8c59-780fdeba28a5.png)

**3. Connect switches to each other using Crossover Cables  and the configured Trunk ports**

![image](https://user-images.githubusercontent.com/113212665/230812848-0c17ce81-f953-455c-9fb2-e9be4341e9d3.png)

**4. If everything is connected and addressed correctly**

* All PC's on the same VLAN should be able to ping each other
* But, PC's on different VLANs (even on the same switch) should not be able to ping

_TROUBLESHOOT my PCs could not ping each other on the VLANs and I could not figure out why, but I realized I didn't connect my switches with gigabit ports, I connected them with ethernet ports. I also didn't connect the correct ethernet ports to the correct switch ports, so I had to just reconnect them._ 

### Machine Pinging

ENG-PC1 pinging ENG-PC2 

![image](https://user-images.githubusercontent.com/113212665/230813240-6dce9f42-5909-44ab-9231-a94d261701ec.png)

MKT-PC2 pinging MKT-PC3 

![image](https://user-images.githubusercontent.com/113212665/230813295-f235ac99-afab-4956-aa00-ac20c4c25193.png)

ACT-PC1 pinging ACT-PC3

![image](https://user-images.githubusercontent.com/113212665/230813350-75f56ba7-f118-4bd6-8414-58580d369440.png)

Why can't PC's on different VLANs ping one another?

VLANs are designed to isolate and fragment devices on a network so devices on different VLANS cannot ping each other without being connected to a router. 

What is Router on a Stick and how do you implement it?

Router on a Stick: A router on a stick is a router that has one physical connection to the network, which in the case of VLANs, can be used to allow VLANs to communicate with other VLANs 

https://www.packettracerlab.com/router-on-a-stick-configuration/

***

Creating VLANs on a Switch:

* Go into the configuration section of the switch. Go to the VLAN database.
* Add the name and number of the VLAN you want to create.

Configuring an Interface as an Access Port:

* On each switch, assign the access port on a FastEthernet to a given VLAN
* That FastEthernet should be wired to the corresponding PC that is on the same VLAN.

Configuring an Interface as a Trunk Port:

* When configuring the switch or routers, there is one cable and the device will need to know about multiple VLANs.
* On a switch, configure the gigabit ethernet to be a trunk port with all of the VLANs selected.
* Do the same to all needed switches and routers.

Full network: 

![image](https://user-images.githubusercontent.com/113212665/230814301-2e407002-7cf0-494c-9c8d-8ce2e80b9972.png)










