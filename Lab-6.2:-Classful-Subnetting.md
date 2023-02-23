### Summary: configuring a network in packet tracer with the address configurations we created in lab 6.1. 

Doc Link

*** 

**1. Grab 3 routers to represent 3 subnets (use 4331)**

![image](https://user-images.githubusercontent.com/113212665/220822647-33fb8ceb-ed8a-4f5b-82f4-731cf489f698.png)

**2. Grab 3 switches and 2 PCs for each network**

![image](https://user-images.githubusercontent.com/113212665/220822685-88b89558-0906-4120-b844-bed9511c3040.png)

**3. Wire up the networks**

![image](https://user-images.githubusercontent.com/113212665/220823485-ea581999-9939-4891-8c54-c04bd254b8fa.png)

**4. Add the serial interface to the hardware of the Routers**

![image](https://user-images.githubusercontent.com/113212665/220823251-faef12ca-6cd6-4430-8132-07658dd95741.png)

**5. Assign the IP addresses to the devices**

* The start IP is the default gateway and we are going to install it on the router
* The last IP is the broadcast for the router

**JoyceRouter**

![image](https://user-images.githubusercontent.com/113212665/220824137-14e6a7f9-77da-4937-b1d4-94fa4b9d8298.png)

**FosterRouter** 

![image](https://user-images.githubusercontent.com/113212665/220824396-a414b1e8-ba28-45bb-bf6e-e1342c7163ab.png)

**SkiffRouter** 

![image](https://user-images.githubusercontent.com/113212665/220824455-9948689a-198e-4205-9f77-496f926b6a64.png)

**6. Assign IPs on the First PCs**

_First PC will have IP 1 more then the gateway_

**JoyceFirst**

![image](https://user-images.githubusercontent.com/113212665/220824866-ebf8a52f-73eb-4807-9c91-8d327d78695c.png)

**FosterFirst**

![image](https://user-images.githubusercontent.com/113212665/220825193-868f37cd-2707-4c10-a6f5-8414ffe2680d.png)

**SkiffFirst**

![image](https://user-images.githubusercontent.com/113212665/220825277-511e8343-ddf9-46b6-9e76-c3ce0234588a.png)

**6. Set up IPs for the Last PCs**

**JoyceLast** 

![image](https://user-images.githubusercontent.com/113212665/220825666-32c7234c-b082-4114-9bc7-5ba4d26b383c.png)

**FosterLast**

![image](https://user-images.githubusercontent.com/113212665/220825760-35fe8878-a987-4edc-a97a-7f2970d1d17e.png)

**SkiffLast**

![image](https://user-images.githubusercontent.com/113212665/220825870-aee661d5-b994-424e-bd60-d5a31843a8ee.png)


**7. Test ping!**

_Ping between first and last PCs were all successful_ 

* To ping quicker then doing it in the command line you can use the tool in the tool section that looks like an envelope and click on the 2 devices you want to test. ![image](https://user-images.githubusercontent.com/113212665/220826032-fa604703-ad41-47e4-816a-f7f2a888fe8b.png)

![image](https://user-images.githubusercontent.com/113212665/220825928-f2aaf446-75b9-4126-b631-4bdbe7d80c25.png)


