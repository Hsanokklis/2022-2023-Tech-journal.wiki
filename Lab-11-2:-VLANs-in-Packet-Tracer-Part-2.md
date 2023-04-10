### Objective: Demonstrate understanding of VLAN uses and limitations and simple configuration of routing between VLANs

Goals: 

* Configure inter-vlan routing on a multi-layer switch
* Research what is router on a stick
* How to implement router on a stick in Packet Tracer

At the end of Lab 11-1, PC's on the same VLAN should be able to ping each other.  But, without a router acting as the default gateway for each of the VLANs/subnets - the PC's cannot ping PC's on different VLANs.

To fix that, you will need to configure the router. This concept is router on a stick. You will need to create sub-interfaces on a router for your VLANS. These are virtual interfaces and on each sub-interface you can configure an IP address. 

***


