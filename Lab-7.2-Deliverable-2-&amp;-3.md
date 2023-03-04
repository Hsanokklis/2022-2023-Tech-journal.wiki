_Reflect on the Packet Tracer portion of your lab:_

_The setup of this lab was somewhat tedious. I had to be very careful I was inputting the correct values for all my device configuration. The general setup of device was the easier part, and once I had all my addresses it just took me a little bit of time to put them all in the correct devices. I ended up forgetting to configure the router addresses so it took me a while to figure out why my North America and Mumbai couldn't ping each other, and that was the reason. With labs like these I just need to go slow and pay close attention to device configuration and connections. Besides some small troubleshooting, the packet tracer portion of this lab was not to bad. _


### Deploy and name devices

![image](https://user-images.githubusercontent.com/113212665/222872140-53230043-b7f6-4d0c-a4e7-556e2358dc1a.png)

### Connect devices to their respective switches**

**Sales**

Sales Switch(FastEthernet0/2) ---> SalesFirst(FastEthernet0) 

Sales Switch(FastEthernet0/1) ---> SalesLast(FastEthernet0) 

**Accounting**

Accounting Switch(FastEthernet0/2) ---> AccFirst(FastEtherent0) 

Accounting Switch(FastEthernet0/1) ---> AccLast(FastEthernet0)

**HR** 

HR Switch(FastEthernet0/1) ---> HR First(FastEthernet0) 

HR Switch(FastEthernet0/2) ---> HR Last(FastEthernet0) 

**Engineering**

Engineering Switch(FastEthernet0/1) ---> EngFirst(FastEthernet0)
 
Engineering Switch(FastEthernet0/2) ---> EngLast(FastEthernet0) 

**Manufacturing**

Manufacturing Switch(FastEthernet0/1) ---> ManFirst(FastEthernet0) 

Manufacturing Switch(FastEthernet0/2) ---> ManLast(FastEthernet0) 

![image](https://user-images.githubusercontent.com/113212665/222872700-32f00f3d-6624-4177-b7af-da206883a44e.png)

### Connect Routers together 

_TROUBLESHOOTING: I initially didn't configure the router IP addresses so when I went to test pings from north America to Mumbai it didn't work, but that because the routers didn't have IP's or subnet masks_ 

* North America Router: 

![image](https://user-images.githubusercontent.com/113212665/222876566-088828c4-ae09-4f28-a640-ca1f6ba739a3.png)

* Mumbai router

![image](https://user-images.githubusercontent.com/113212665/222876596-3e688ff3-7a40-499a-a668-cc85fecf2518.png)

![image](https://user-images.githubusercontent.com/113212665/222874311-4e46b43f-224d-4794-b973-3244e7b93a18.png)

### Default Gateways/IP Addresses/Sub Net Masks

_The default gateway will be the first available IP address_

**Sales**

* SalesFirst

![image](https://user-images.githubusercontent.com/113212665/222874476-a6ab8c6c-4bef-4581-bf36-5e785daa8bb4.png)

* SalesLast

![image](https://user-images.githubusercontent.com/113212665/222874529-af924d9a-1cd9-4571-8d21-0f5123e6b8f8.png)

**Accounting**

* AccFirst 

![image](https://user-images.githubusercontent.com/113212665/222874588-5da7916a-695e-41c7-8794-a2407d766344.png)

* AccLast

![image](https://user-images.githubusercontent.com/113212665/222874642-d1b66b27-d2e3-49b7-b3c0-1550fa68ec62.png)


**HR** 

* HR First 

![image](https://user-images.githubusercontent.com/113212665/222874698-27c20ac1-d1f2-4a7d-9d5f-59acfaf4462d.png)

* HR Last 

![image](https://user-images.githubusercontent.com/113212665/222874733-4ec136c6-ed94-43c6-a3d0-336d13b5ca16.png)

**Engineering**

* EngFirst 

![image](https://user-images.githubusercontent.com/113212665/222874789-2e25cf9a-7ca8-474c-b138-0eb7145ad909.png)

![image](https://user-images.githubusercontent.com/113212665/222874786-6fb72548-f848-4228-a545-0eb125428b5f.png)

* EngLast

![image](https://user-images.githubusercontent.com/113212665/222874985-bf747a1e-09ac-414c-bce2-231da97f7b60.png)

**Manufacturing**

* ManFirst

![image](https://user-images.githubusercontent.com/113212665/222875038-aa03cbcc-93d3-42c3-b7f4-708568ea46db.png)
 
* ManLast 

![image](https://user-images.githubusercontent.com/113212665/222875065-13d88050-4db5-4970-bb73-201c41d9be22.png)


### Connect North America(Switches to Routers) 

_TROUBLESHOOTING: When I was trying to connect my 3 switches to the router, there were only 2 ports available for Gigabit connection, when I needed 3. To solve this I shut of the router and added a GLC-T module to the upper left corner of the device and it added another port._ 

_The IPv4 will be the default gateway of each of the routers_

* Sales ---> GB02

![image](https://user-images.githubusercontent.com/113212665/222875648-fd446b25-a131-4c42-b9c7-1725688b7a17.png)

* Accounting ---> GB01

![image](https://user-images.githubusercontent.com/113212665/222875630-06b13e0d-a8c7-4ef2-a332-b7f293c7b413.png)

* HR ---> GB0

![image](https://user-images.githubusercontent.com/113212665/222875594-18ff9744-7876-4634-ac9a-ea0255bb826e.png)

North America Connected

![image](https://user-images.githubusercontent.com/113212665/222875755-ac8b16ff-cb08-4c3d-ad62-a2ca579b51e7.png)

### Connect Mumbai(Switches to Routers)

* Manufacturing ---> GB0

![image](https://user-images.githubusercontent.com/113212665/222875831-588d01d3-1543-4260-b771-87285469f114.png)

* Engineering ---> GB1

![image](https://user-images.githubusercontent.com/113212665/222875849-e423fa7f-c496-48b1-9dcc-37afe498964d.png)

Mumbai Connected

![image](https://user-images.githubusercontent.com/113212665/222876646-68c3d78f-5fbe-436d-b436-401d6409e30b.png)


### Configure RIP

**Router Version commands:**

![image](https://user-images.githubusercontent.com/113212665/222873240-50ccfbb3-59f2-44ac-a9f1-4f636fcbd953.png)

![image](https://user-images.githubusercontent.com/113212665/222876078-2cb6f088-fd3f-4e91-86f7-95d2f4f22b8c.png)

### Test Connectivity with Ping! 

* Accounting First to Sales First

![image](https://user-images.githubusercontent.com/113212665/222876988-6c709e83-30ee-453a-bcca-15f249773e12.png)

* Sales Last to Manufacturing Last

![image](https://user-images.githubusercontent.com/113212665/222877014-a86236ec-5904-462f-bf97-5f64b408adce.png)

* HR First to Engineering First

![image](https://user-images.githubusercontent.com/113212665/222877023-d194a4be-7a4c-4407-b6c4-8e75b4d9d8b4.png)

* Engineering Last to Sales Last 

![image](https://user-images.githubusercontent.com/113212665/222877039-43cc2423-7163-42c6-b6ee-24a66facacc0.png)

* HR Last to Accounting Last

![image](https://user-images.githubusercontent.com/113212665/222877052-1bfec429-74d4-42fa-93b8-7579cfb32321.png)

### The Final Product! 

![image](https://user-images.githubusercontent.com/113212665/222877067-efc564c3-0c71-41a6-aa7c-03d43abe487f.png)

![image](https://user-images.githubusercontent.com/113212665/222877151-481fb868-0f41-4c8e-b0f5-33867f558483.png)




