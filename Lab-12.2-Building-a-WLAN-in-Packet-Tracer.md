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
 
![image](https://user-images.githubusercontent.com/113212665/232079360-be292b97-e1ef-4531-8f71-6930af7c32a9.png)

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

* Enter your passphrase

![image](https://user-images.githubusercontent.com/113212665/232075313-9f3c8715-b73a-4427-a7b5-7f495baf3412.png)

* New Settings 

![image](https://user-images.githubusercontent.com/113212665/232075371-2624719e-11aa-4a5c-8e30-4846717960e8.png)

![image](https://user-images.githubusercontent.com/113212665/232075444-e328878e-a538-4916-ab91-6bde60c29886.png)

**Step 2: Verify Laptop1 wireless connectivity and IP addressing configuration.**

![image](https://user-images.githubusercontent.com/113212665/232075727-b0d271ab-f9c6-49d3-894c-2dda7db0bc59.png)

* click more information 

![image](https://user-images.githubusercontent.com/113212665/232075813-996573f7-05df-46bb-8ba8-afbd7785f4c5.png)

* connected laptop1! 

![image](https://user-images.githubusercontent.com/113212665/232076168-5f21804b-eb13-4fcc-bfe7-d219d5382e73.png)

### Part 3: Connect to Wired Router and Web Server

**Step 1: Configure the Wired Router with the correct IP addresses per the Table**

* WirelessRouter0(Internet) ---> Router0(FastEthernet0/0)

![image](https://user-images.githubusercontent.com/113212665/232076857-d89481b5-e6b1-4881-9aff-80a4389ddb42.png)

* Router0(FastEthernet0/1) ---> WebServer(FastEthernet0)

![image](https://user-images.githubusercontent.com/113212665/232077102-dd07210a-8229-4922-8df7-e34400b6e834.png)

* FastEthernet0/0 

![image](https://user-images.githubusercontent.com/113212665/232077711-f8c8a65e-354c-45fa-b3a7-4b81494f0023.png)

* FastEthernet0/1

![image](https://user-images.githubusercontent.com/113212665/232077748-7201c2c2-e7bd-4941-b056-1dbe2e51a7d2.png)

* WebServer(FastEthernet0)

![image](https://user-images.githubusercontent.com/113212665/232077973-bf4c955f-5bf7-48b6-8d4e-351b3e128f03.png)

**Step 2: Access Web server from the Laptops**


_TROUBLESHOOTING! Once I finsihed all the steps I was not able to reach the Web server on my Laptop1 web browser. There were a few things I did wrong. First I put the wrong IP address in the network setup of the wireless router. I put 192.168.0.1 instead of 192.168.0.100. Then I forgot to put the default gateway in the web server. I also connected the wireless router to router0 on the wrong port and then the router0 to webserver on the wrong port, I mixed them up. To find out these issues, I went into the command prompt in laptop1 did an IP config. The Ip address for the laptop was not a 192.168 address so I knew I must have configured it wrong._ 

![image](https://user-images.githubusercontent.com/113212665/232079423-d781f3f1-3445-447f-b0b2-72b412bb121f.png)

_The I did the command ipconfig /renew and was able to see my newly configured IP address_ 

![image](https://user-images.githubusercontent.com/113212665/232079393-b477adb0-5691-469a-b1be-a5db49a88180.png)

_I tried pinging both the addresses on the Router0 and they didn't work, this was because they were connected on the wrong ports, so once I was switched the ports to be the correct IP addresses, the pings were successful._ 

_The I then pinged both the address on Router0 and I got successful ping from both, which meant that the issue was most likely with the webserver itself._

![image](https://user-images.githubusercontent.com/113212665/232080609-f0e3550b-c56e-47db-a932-717e9a0dd83a.png)

_After fixing all this I was able to access my webserver from the web browser on laptop1!_ 

* Connect to webserver on laptop1 

![image](https://user-images.githubusercontent.com/113212665/232084942-4f5d6baa-ebfe-44d5-83a7-a16e540eb5d2.png)


* Configure internet on Laptop2 and connect to network 

![image](https://user-images.githubusercontent.com/113212665/232084567-546e53ef-6ad3-4c88-8019-a3ba56f7f625.png)

![image](https://user-images.githubusercontent.com/113212665/232086205-c969bf6e-1cb4-4bf7-b055-40b8499e12b7.png)


_TROUBLESHOOTING! I did not set the maximum amount of users on the wireless router to be more then 1 so it was only allowing one connection_ 

![image](https://user-images.githubusercontent.com/113212665/232085778-8d78b0eb-bcb8-405c-a71d-cca59f99c66d.png)


* Configure internet on Laptop3 and connect to network 

![image](https://user-images.githubusercontent.com/113212665/232086747-451b5bf3-4767-4f03-a65b-c41864cdf583.png)

![image](https://user-images.githubusercontent.com/113212665/232086832-00de3188-4686-4acd-b386-44febc11cb27.png)






















