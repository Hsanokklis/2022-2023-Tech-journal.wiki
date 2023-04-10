### Objective: Demonstrate understanding of VLAN uses and limitations and simple configuration of routing between VLANs

Goals: 

* Configure inter-vlan routing on a multi-layer switch
* Research what is router on a stick
* How to implement router on a stick in Packet Tracer

[Doc Link](https://docs.google.com/document/d/1TiZdtigyBLGqkMDPK1Gd-YYyJv4a08wuHJkgpwZD9Wk/edit?usp=sharing)

At the end of Lab 11-1, PC's on the same VLAN should be able to ping each other.  But, without a router acting as the default gateway for each of the VLANs/subnets - the PC's cannot ping PC's on different VLANs.

To fix that, you will need to configure the router. This concept is router on a stick. You will need to create sub-interfaces on a router for your VLANS. These are virtual interfaces and on each sub-interface you can configure an IP address. 

***

**1. On 3rd Floor Switch Only:**

* Go to Config Tab GigabitEthernet0/1 and change to Trunk

![image](https://user-images.githubusercontent.com/113212665/230821788-5644d4d3-fada-43ab-9c6d-ea2b5c6af990.png)

**2. Connect Router interface FastEthernet0/0 to GigabitEthernet0/2 on 3rd Floor Switch using a straight-through cable**

![image](https://user-images.githubusercontent.com/113212665/230821810-acdba1d6-bae1-42dd-9bb3-ab5b43001839.png)

**3. Define the VLANs on the Router as you did on the switches**

![image](https://user-images.githubusercontent.com/113212665/230821871-64c34a33-fedf-4a4d-8601-579d7b47a012.png)

**4. configure the sub-interfaces on the router**

![image](https://user-images.githubusercontent.com/113212665/230823519-04c1b394-d602-4845-b827-78f0583490b0.png)

_I used the code from this link to configure the router https://www.packettracerlab.com/router-on-a-stick-configuration/_

**5. There is an error in the router configuration for the vlan 10 sub which is as follows. There should NOT be a native at the end of the encapsulation.**

![image](https://user-images.githubusercontent.com/113212665/230824075-09abf398-c0ac-4ac8-9c62-e604ba0da45b.png)

**Successful pings across VLANs!**

![image](https://user-images.githubusercontent.com/113212665/230824279-5c39f9dc-c9d5-4fa9-9e29-7d5babc0354f.png)





