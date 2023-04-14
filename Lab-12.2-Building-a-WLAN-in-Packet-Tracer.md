### Objectives 

* Part 1: Configure a Wireless Router
* Part 2: Configure a Wireless Client
* Part 3: Verify Connectivity

In this activity, you will configure an access point, allowing for remote access from PCs as well as wireless connectivity with WPA2 security. You will manually configure PC wireless connectivity by entering the router SSID and password.

In this lab we will be using the Dynamic Host Configuration Protocol (DHCP) to use a special group of IP addresses which have been assigned for LAN use only and can never be routed on the Internet. When properly configured, DHCP automatically assigns IP addresses to connecting hosts. The addresses you will be using are on the 192.168.0.0/24 network.

*** 

### Part 1: Configure a Wireless Router

**Step 1: Configure the Internet connection type on the wireless router**

* Wireless Router GUI, set Internet connection type to static IP

![image](https://user-images.githubusercontent.com/113212665/232069654-10f94536-3592-4698-a89f-ee72a9160fb0.png)

* Configured IP address/subnet mask/default gateway 

![image](https://user-images.githubusercontent.com/113212665/232070173-a5ed5a06-1b2a-4eca-888e-ad484daeac50.png)


**Step 2: Configure the network setup.**

* Set router IP as the LAN address for the router
 
![image](https://user-images.githubusercontent.com/113212665/232070695-258bd3dc-4072-498b-8e7c-d3b25ea3efef.png)

* Enable DHCP 

![image](https://user-images.githubusercontent.com/113212665/232070809-aa1e436d-6992-441c-b817-e3e0559402bf.png)

**Step 3: Configure wireless access and security.**

* Set the network mode to Wireless-N Only 
* Name the network(SSID) what you want your network to be called 
* Disable SSID broadcast 

![image](https://user-images.githubusercontent.com/113212665/232071619-598abc14-6ca0-4844-8a67-d423fc3c8b61.png)

* go to wireless security(still under the wireless tab
* Set security mode to WPA2 Personal 
* set a passphrase 

![image](https://user-images.githubusercontent.com/113212665/232072129-0164039f-3234-49ba-82f1-d7fd4eed1f5d.png)


### Part 2: Configure a Wireless Client

**Step 1: Configure Laptop1  for wireless connectivity.**

Because SSID broadcast is disabled, you must manually configure Laptop1 with the correct SSID and passphrase to establish a connection with the router.


* Create a new profile called Wireless Access

![image](https://user-images.githubusercontent.com/113212665/232074295-0182aff7-80ed-42f4-8ed5-38e03dc121eb.png)

* Leave on Infrastructure Mode, and enter the name of your SSID 

![image](https://user-images.githubusercontent.com/113212665/232074623-800af8d7-fd85-42c7-9ada-74429531ccee.png)

* choose obtain network settings automatically 

![image](https://user-images.githubusercontent.com/113212665/232074896-94546910-218c-4150-8b4d-e13c2610451c.png)

* change the security to WPA2-Personal  

![image](https://user-images.githubusercontent.com/113212665/232074982-eb27f7fb-2179-4b03-a07f-6e89933e4ce1.png)













