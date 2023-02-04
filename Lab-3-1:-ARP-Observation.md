## Summary:

### Part 1: Capture and Analyze an ARP request 

1. Clear the arp cache with the command **"arp -d"**

_In order for this to work you have to put the host name after the command and go into root with the command **"sudo su"**_

![image](https://user-images.githubusercontent.com/113212665/216784258-65c71dac-1a6a-405f-8681-8855e46eddd7.png)

There is no entry because they have already been cleared 

_default gateway: 192.168.3.250_

2. Open WireShark and start a capture

3. Open a terminal and ping the default gateway

4. Stop Capture

5. Analyze Capture for ARP packets

**6. Find the ARP broadcast that your computer used to find the gateway's MAC address**

![image](https://user-images.githubusercontent.com/113212665/216785641-b57cc248-a8cf-4c8a-845f-2c945e6d34bd.png)

![image](https://user-images.githubusercontent.com/113212665/216785414-3b9fa94c-a460-43b1-8685-9dfbfaaded36.png)

_broadcast messages will be sent with a destination MAC address of all f's_ 

This is the ARP request: 

![image](https://user-images.githubusercontent.com/113212665/216785559-50e3c85a-c507-478f-8319-9a05003a7ea8.png)

_I know this is sent from my computer because the address is 192.168.3.135(which is the address of the computer )_

**7.  Find the ARP reply from the gateway back to your computer. What is the MAC address of the gateway?**

![image](https://user-images.githubusercontent.com/113212665/216785769-c10e2ce0-2d1b-4ada-b4a9-47f4d834c7d7.png)

_The MAC address being sent from the gateway back to my computer_

![image](https://user-images.githubusercontent.com/113212665/216785822-63aec121-c729-40ce-bba5-42e07f0d85cc.png)

_This is the ARP reply with the gatewat's MAC address._ 

8. What is the message sent in the ARP Request?  What is the message sent in the ARP Reply?

The message sent in the ARP request, is "Who has 192.168.3.250?" meaning at what MAC address does that IP address belong to. In the ARP reply the device at that IP address says "192.168.3.250 is at ec:13:db:c8:8e:81",  and sends that back to the IP address that first asked for the MAC in the ARP request. 

![image](https://user-images.githubusercontent.com/113212665/216786012-526981a5-d899-4d0b-96b3-8bb84e447793.png)

9. Ping another student system on your LAN

**10. Figure out how to create a display filter for ARP traffic only and provide a screenshot showing any ARP traffic related to your neighbor's system.**

**11. Draw out the sequence of ARP request and Response to and from your neighbor.**

12. Stop your current capture and start a new one, dump the arp cache

13. Repeat the capture and ping- but this time ping Google's Public DNS server - 8.8.8.8

**14. What do you see in the ARP request and reply? Can you discern the MAC address for the google DNS server or not?  Can you explain what happened?**
