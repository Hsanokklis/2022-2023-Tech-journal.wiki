### Summary: gain a better understanding of how to configure and troubleshoot RIP version 2 in this lab we will configure a basic lab topology, enable RIPv2 on the routers and configure them to advertise their networks.

* Review basic router and switch configuration.
* Enable RIPv2 on a router.
* Advertise networks using RIPv2.
* Observe and inspect RIPv2 Packets

The Routing Information Protocol (RIP) is one of the oldest distance-vector routing protocols, which uses the hop count as a routing metric. RIP avoids routing loops by employing a limit on the number of hops permitted in a path from the source to a destination. The maximum number of hops permitted for RIP is 15. A hop count of 16 is considered an infinite distance, in other words the route is considered unreachable. Despite this limitation, RIP works great for basic route communications between devices.

* Cisco routers don't enable RIPv2 by default. To use RIPv2, you must use the ver 2 command in RIP Router Configuration Mode.
* RIP uses hop count as it’s metric.

Doc Link

*** 

1. Using the same starter [Packet Tracer File](https://champlain.instructure.com/courses/2027978/files/255253317/download?wrap=1)[ Download Packet Tracer File](https://champlain.instructure.com/courses/2027978/files/255253317/download?download_frd=1)from the "Static Route" lab, we will now configure the network using RIP.  This means that the routers will learn about neighboring routers and network through RIP Broadcasts

![image](https://user-images.githubusercontent.com/113212665/229302860-1addd894-51cd-4624-a8e4-8a01fff90245.png)

**2. Configuring RIP on routers**

**ena is enable** 

**config t is configure terminal** 

_you might need to type in these commands to configure the routers_ 

**Router2**

* In CLI type in **router rip** 
* The type in **version 2**
* specify network connected to the router (**network 192.168.30.0** and network **10.10.20.0**)

![image](https://user-images.githubusercontent.com/113212665/229303007-d95a7034-aa92-416b-b3a0-edff753e007e.png)

![image](https://user-images.githubusercontent.com/113212665/229303172-221fa1e4-400f-4119-835d-443b1398f660.png)

**Router1**

* router rip 
* version 2
* network 192.168.20.0
* network 10.10.10.0
* network 10.10.20.0

![image](https://user-images.githubusercontent.com/113212665/229303059-3d3d031b-66bd-4f13-b9d9-652e832a1505.png)

![image](https://user-images.githubusercontent.com/113212665/229303157-790c0ca5-04b1-464c-9891-8818acd16cb7.png)

**Router3** 

* router rip 
* version 2 
* network 192.168.10.0
* network 10.10.10.0

![image](https://user-images.githubusercontent.com/113212665/229303142-8f4c0b43-a41f-4362-a6ae-cab8e5b6964f.png)

![image](https://user-images.githubusercontent.com/113212665/229303148-551574a5-366c-453e-8f76-bdf3636ea697.png)

_Your Devices should all be able to ping each other now!_ 

**3. Go to R2, exit "config" mode, and type "show ip route".**

**exit gets you out of config mode**

![image](https://user-images.githubusercontent.com/113212665/229303380-01eb0191-0e5d-46a9-9239-f467c936d789.png)

* show ip route 

![image](https://user-images.githubusercontent.com/113212665/229303461-5ada43a8-2b32-477a-b0b9-a5f18b60c798.png)

**Router1** 

* exit 

![image](https://user-images.githubusercontent.com/113212665/229303533-5d416609-5934-4c36-ba62-f64facbd64ac.png)

*show IP route 

![image](https://user-images.githubusercontent.com/113212665/229303543-7f857ac9-40b9-4c04-a890-9140773765d4.png)

**Router3** 

* exit

![image](https://user-images.githubusercontent.com/113212665/229303561-ee81dff4-1f04-483b-9424-ab3771a93053.png)

* show ip route 

![image](https://user-images.githubusercontent.com/113212665/229303575-73945d03-f7b8-49a3-823c-c1eeb726195f.png)

## Inspect RIP Activity

**1. In Packet Tracer - switch to "Simulation Mode"**

![image](https://user-images.githubusercontent.com/113212665/229303707-ed0ddeeb-e807-4579-b4e2-32adec35b650.png)

**2. Under Event List Filters - Visible Event - Click Show All/None**

**3. Then click Edit Filters - and Select RIP**

![image](https://user-images.githubusercontent.com/113212665/229303746-d0b6f35e-5052-4b9e-b722-52d70e596ee5.png)

**In the upper right Event List - find a packet for RIPv2 from R1 to R2**

![image](https://user-images.githubusercontent.com/113212665/229303993-4e5194cd-a824-4975-888d-bdf700e946a6.png)

![image](https://user-images.githubusercontent.com/113212665/229303830-ea86de6e-166e-42bb-8f36-2fef2e1390e2.png)

![image](https://user-images.githubusercontent.com/113212665/229304243-f622b969-d029-4567-82f1-f74944f46b56.png)

**4. Scroll down to RIP v2 section**

![image](https://user-images.githubusercontent.com/113212665/229304024-845244d5-8357-43b0-8fe0-4079f08ea1e8.png)

* Describe what is included in the packet details for the RIP v2 protocol section

The packet includes the network address, subnet mask, next hop and metric(hop count), Address family(which address is being broadcasted, 2 is IP) 

5. Find a pack from R3 to R1

![image](https://user-images.githubusercontent.com/113212665/229304427-e9844541-dd72-426a-9049-b3e2f67b19f7.png)

![image](https://user-images.githubusercontent.com/113212665/229304440-a612d634-2fbf-41fa-b559-82c87f1f8cc4.png)

* Describe what is included in the packet details for the RIP v2 protocol section

The packet includes the network address, subnet mask, next hop and metric(hop count), Address family(which address is being broadcasted, 2 is IP) 









