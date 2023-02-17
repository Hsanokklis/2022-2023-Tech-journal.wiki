## Objectives: Test simple network connectivity using common command-line tools like ping, tracert, and nslookup. Introduce concepts of IP addresses and hostnames. 

[Doc Link](https://docs.google.com/document/d/1CRCUAZDhrH57I15PtiZoxsTkqkGgIX6uXyRbVwPGV5Y/edit?usp=sharing)

***

## **Network Discovery Lab Part 1**

**Search "windows defender firewall", click on turn on/off firewall, Turn off public and private network firewall**

![image](https://user-images.githubusercontent.com/113212665/213735391-bdef9033-9c19-4050-bb16-58d7efb61783.png)

run command **ipconfig**

![image](https://user-images.githubusercontent.com/113212665/213735635-5d40eb60-60d8-43f4-9369-58976fc2273c.png)

run command **ipconfig /all**

![image](https://user-images.githubusercontent.com/113212665/213737174-ec0ae696-0b26-438c-8362-f23deb27e898.png)

**Ping the default gateway**

_default gateway: The router that connects the VM to the greater Champlain college network._

![image](https://user-images.githubusercontent.com/113212665/213738607-41132558-1049-4965-88bc-69527cbbad11.png)

**Ping www.google.com**

![image](https://user-images.githubusercontent.com/113212665/213739969-6a719077-81d3-4da7-af4c-ad5d1e54557f.png)

**Ping someone else**

![image](https://user-images.githubusercontent.com/113212665/213741397-d5fc5e25-e687-471f-8fa2-a65860637014.png)

**How are the results different then pinging Google?**

It took more time to get the successful ping from Google then pinging someone on the same network. 

## **Network Discovery Lab Part 2**

In computer networks a diagnostic tool for displaying the route (path) and measuring transit delays of packets across an Internet Protocol (IP) network is traceroute. This is an effective, easy and simple command tool Network Administrators have at their disposal for quick and easy initial diagnosis of their networks.

**Run tracert www.google.com**

There are 14 hops between me and www.google.com 

The router names are in the rightmost column(there are 14 of them, an example would be champlain.edu )

![image](https://user-images.githubusercontent.com/113212665/213742589-d1596c66-11d5-4106-97cf-400dad20e560.png)

Run the command **nslookup**

_This command line tool is used to querying the Domain Name System (DNS) to obtain domain name or IP address mapping or for any other specific DNS record_


**Run command nslookup and type bing.com**
There are 3 addresses assigned to bing.com

![image](https://user-images.githubusercontent.com/113212665/213743629-b287f454-d212-4be8-9ef8-b74a676583c7.png)

**Run command nslookup and type [www.champlain.edu](http://www.champlain.edu/)**

There is 1 address assigned to www.champlain.edu

![image](https://user-images.githubusercontent.com/113212665/213744028-4a5824d2-3d58-4bcc-8cef-048eed5afd6f.png)
