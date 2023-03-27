### Summary: 

Doc Link 

TIL(time to live) 
- How many pings it does before it stops 
- if it goes on forever it will mess with the network (length of our data + the headers itself) 

*** 

### Outcomes:

* Refresh Wireshark skills and knowledge of protocol communication, packet data/ transfer.
* Concepts behind packet spoofing
* Concepts behind SYN-SCAN and SYN FLOOD

**1. Install Wireshark and run Windows 10 VM** 

## Exploring Packets

* In the first packet, what is the source (browser, or web client) IP address?

* What is the destination (web server) IP address?
 
* What is the length? (value in length Column)?

![image](https://user-images.githubusercontent.com/113212665/226696420-07b2611b-0b72-4e0b-809e-5bd8b1219757.png)

* Notice the frame length matches the value you just recorded

![image](https://user-images.githubusercontent.com/113212665/226697333-ec1940c2-9fb1-469a-809b-ef041f2b2d14.png)


**In the top Packet List section, right-click on the first packet.  Choose the option for Conversation filter (TCP).  There are actually 2 TCP conversations in this stream.  We want to concentrate on the first one**  	

![image](https://user-images.githubusercontent.com/113212665/226697549-786946a3-f16b-41cc-8eff-d953efbbc1f6.png)

**Can you find the TCP 3-way handshake?**

_SYN, SYN-ACK, ACK_ 

* What packet numbers does it use? 

Packets 1, 2 and 3 

![image](https://user-images.githubusercontent.com/113212665/226698566-4553016b-be4e-4937-9f93-de790fffa908.png)

* What packet does the HTTP protocol show up in?

Packet 4 

![image](https://user-images.githubusercontent.com/113212665/226698707-a3ba4cdf-18b4-4602-8500-0dd009aa8b2b.png)

_This is the start of the http conversation_

* Packet 38 is the end of the http conversation (HTTP 200 OK)

![image](https://user-images.githubusercontent.com/113212665/226699016-f68cdbc1-3e64-4a21-8c86-7b274bc67a3f.png)

* Packets 40-43 are the TCP FIN sequence to end the connection

![image](https://user-images.githubusercontent.com/113212665/226699125-e80099c2-6030-4ec1-aa44-3b6149382eab.png)

* What Web Server application is in use here?

Apache 

![image](https://user-images.githubusercontent.com/113212665/226700492-96b3a66b-8a4b-4760-b16c-7422dfff575e.png)


* In the first packet, click on the Ethernet II header
* What is the source MAC address? 

00:00:01:00:00:00

* What is the destination Mac address? 

fe:ff:20:00:01:00

![image](https://user-images.githubusercontent.com/113212665/227593974-63f73598-1df6-49dd-a9ce-159ea7a10d82.png)


![image](https://user-images.githubusercontent.com/113212665/227816677-6c296866-8dc8-4908-9db7-190d173433db.png)

## 1d. Statistics:  Now let’s explore some statistics of the conversation.

![image](https://user-images.githubusercontent.com/113212665/227816709-ef2e664c-e92b-41fb-ac1e-45dc7fa7dd58.png)

## 1e. Get a baseline of normal traffic.

![image](https://user-images.githubusercontent.com/113212665/227817212-a63a91ce-6dc1-49c1-bb53-2846bc3ea825.png)


## IP address spoof:  

* Use Wireshark to capture a ping communication between your VM and your host 

VM: 192.168.7.82 
Host: 192.162.7.103

* Open up Wireshark with Ethernet0

* Ping Host with VM 

![image](https://user-images.githubusercontent.com/113212665/227602518-55f680c4-2d02-4c66-bbdf-080702bf1598.png)

![image](https://user-images.githubusercontent.com/113212665/227596405-6571524e-6252-4a38-9465-98beaad29994.png)

* Capture ping of VM to Host in Wireshark 

![image](https://user-images.githubusercontent.com/113212665/227596533-a824e63f-ecba-4ef6-bceb-fd7d2e29eb6c.png)

## Spoof

**1. Go to the Nmap directory**

![image](https://user-images.githubusercontent.com/113212665/227597486-cbbc0725-585d-4a27-a269-ae5294106766.png)

_if you want to get to CMD from a folder you can click on the nav bar and type in CMD_ 

![image](https://user-images.githubusercontent.com/113212665/227598483-e5bca9a5-1465-4fac-9d34-025834f10b9e.png)

![image](https://user-images.githubusercontent.com/113212665/227598503-8de82a5a-2683-4ccb-9750-36244613e7c9.png)

2. Run nping -h 

![image](https://user-images.githubusercontent.com/113212665/227598585-cdabdc5c-69e4-4639-b971-cbb95c9092b4.png)

3. Wireshark capture of nping of WinClone23 (192.168.7.70) 

![image](https://user-images.githubusercontent.com/113212665/227818939-3d76e792-daa0-4680-a4a9-b5615ca8cac2.png)

4. Professor used my VM Ip address to initiate and I saw the icmp traffic of my professors IP(192.168.7.100) to my IP(192.168.7.82) 

![image](https://user-images.githubusercontent.com/113212665/227599602-e296a01d-24b9-45ea-b5d3-b8a4adff2c7e.png)

_Now, you are going to use another live “spoofed” station’s IP address as the source IP in a ping to your neighbor.  Your neighbor will be running Wireshark to capture the ping requests and responses._

5. Impersonating James(192.168.7.131) and sending it to Mike (192.168.7.75) 

![image](https://user-images.githubusercontent.com/113212665/227819677-0c4318d5-0c98-4bd4-a880-ff623c837fa8.png)

_(there are 5 packets lost because the attacker never receives the ping replies)_


James spoofing Mikes IP, and using me as a target:

![image](https://user-images.githubusercontent.com/113212665/227604686-8338ae37-28e2-4264-a0f1-441360ac8f21.png)
nping

## SYN SCAN/Flood 

1. Open Zenmap 

(can get you in a lot of trouble legally) 

![image](https://user-images.githubusercontent.com/113212665/227600238-7f46232c-6515-4f81-aadd-44f58dc5365e.png)

2. Type in the custom Zenmap command 

Me being targeted by Mike 

![image](https://user-images.githubusercontent.com/113212665/227608499-f5a3e401-1c70-47ba-a1ad-e6c7868fc391.png)


Links used: 
https://www.hackingarticles.in/understanding-nmap-scan-wireshark/


