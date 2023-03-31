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

**2. Configuring RIP on routers**

**Router2**

* In CLI type in **router rip** 
* The type in **version 2**
* specify network connected to the router (**network 192.168.30.0** and network **10.10.20.0**)

![image](https://user-images.githubusercontent.com/113212665/229156668-60ec0bdb-056a-4eec-b3f0-923e105f41e8.png)

**Router1**

* router rip 
* version 2
* network 192.168.20.0
* network 10.10.10.0
* network 10.10.20.0

*ena is enable 
* config t is configure terminal 
