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






