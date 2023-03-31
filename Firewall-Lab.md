### Summary: In this lab, you will combine some of the knowledge and skills from previous activities and the information from Chapter 10 on Firewalls.  You will have some services running and ports open, scan to make sure they are visible from the outside, then block with firewall rules, and rescan to observe the changes.

Doc Link

***

**1. All of the following are done on your Win 10 VM (not the host machine) & Kali VM. Make sure both VMs are on the same custom VMnets with DHCP enabled.**

_This is optional, if you do this you can't connect to the internet, so you are able to keep it on bridged as long as you don't scan the whole network_ 

* Edit/Virtual Network Editor to check which VMnet# is host-only with DHCP enabled

![image](https://user-images.githubusercontent.com/113212665/228318052-16e3d029-5bf0-4adb-ab1d-cccc2901e0c2.png)

![image](https://user-images.githubusercontent.com/113212665/228318482-171b142b-bc5f-4417-930f-d7f192f6d45c.png)

* VM/Settings to select that VMnet# for both VMs

![image](https://user-images.githubusercontent.com/113212665/228319087-27bfa7bd-b832-4322-beca-b02bed60b112.png)

**2. Start your WIN10 VM and services, & change hostname.**

* right-click Windows Start menu and select System 

* Click Change Settings, Change, then insert your 1st initial + last name for your computer name (i.e. alincoln), and then run the “whoami” command after reboot.

![image](https://user-images.githubusercontent.com/113212665/228320386-856e7080-db4f-4b86-a25e-a1f83050133a.png)

* Make sure your Windows IIS web server is running, and can be reached by your Kali VM.

![image](https://user-images.githubusercontent.com/113212665/228322096-2e94b1ef-63ff-48fd-a227-fdbecc6db20b.png)

![image](https://user-images.githubusercontent.com/113212665/228322250-53bb7d14-8aec-4059-b5b8-c1743ec6729a.png)

![image](https://user-images.githubusercontent.com/113212665/228323226-ded46a9c-9def-4f27-981a-8c10e5517f1f.png)

_Kali Access to webpage_ 

**3. Download & install nmap on the Win10 VM, then open a ncat listener.**

_https://nmap.org/download.html_

**4. Start ncat running on port 8082 via command line**

* ncat  -l 8082   -k -v

_The   -k option is the keep it running even after a scan hits it_

* You should see 2 new ncat inbound rules under Firewall/Advanced Settings

![image](https://user-images.githubusercontent.com/113212665/228995227-3d8b48d6-def2-4ad4-bd2a-4ecbcc88541f.png)

**5. Block/allow some rules and then ping your windows machine from your kali machine**

![image](https://user-images.githubusercontent.com/113212665/228996866-10cc1476-420b-489e-af61-8388d65218cc.png)

_I blocked the rule that allows for ping_ 

![image](https://user-images.githubusercontent.com/113212665/228997116-2b400cca-964a-459e-9836-df1bca6a1555.png)

_When I tried to ping my windows machine from my kali, all my packets were lost_ 

**6. Scan your Windows VM from your Kali VM using nmap to see what services are running.**

* nmap -p 1-8085 –T5 –A  Target_IP

_The –p option allows you to specify ports, -A enables OS/version detection, and –T5 is set for a speed of “insane”_

![image](https://user-images.githubusercontent.com/113212665/229191553-875bb228-259f-45ee-8d76-410325516414.png)

![image](https://user-images.githubusercontent.com/113212665/229191720-4a45d8a6-706b-487f-84ca-7e07de27ea6b.png)

_This is ncat listening to the nmap 

_TROUBLESHOOTING: I initially could not get port 8082 to work. I didn't have ncat running on my windows machine, which is hosted by port 8082 which is why it was not working._

**On the Win10 VM, create a new firewall rule to block web traffic to your Win10 VM.**
* Currently, your Win10VM allows incoming regular web requests via HTTP.
* Now we’re going to test to see if a new Block rule overrules an existing Allow rule.
* In Windows Firewall’s Advanced Settings, create a new rule which blocks all HTTP inbound traffic across all profiles (domain, public & private) named “Blocky” with a description including your first initial and last name.

![image](https://user-images.githubusercontent.com/113212665/229000100-60ef59fb-5e4a-47df-8ea0-7f6a7d27033d.png)

![image](https://user-images.githubusercontent.com/113212665/229000117-a9fd64fb-952c-491a-9c8a-0395bc23351d.png)

* Now on Kali, test it via its browser with the Win10 VM’s IP. It should not work, and should prove that a Block rule overrides an Allow rule.

![image](https://user-images.githubusercontent.com/113212665/229193855-9a8ef11e-785b-4fe1-9a2d-270405836278.png)

_without the rule_

![image](https://user-images.githubusercontent.com/113212665/229193973-0d3de70f-cfec-494e-91be-f3250d1d459e.png)

_With the rule_ 

**7. change the default HTTP port, & create a new inbound rule for incoming HTTP request.**

* On the Win10 VM, open the IIS Manager. In the Default Web Site Connection, Edit the Site Bindings from port 80 to 8888.

![image](https://user-images.githubusercontent.com/113212665/229194587-5c0a1424-580e-4f61-b170-94d93ea6420b.png)

![image](https://user-images.githubusercontent.com/113212665/229195653-1fe7b2d9-9fb6-41da-a175-4ebcea7dd4aa.png)

![image](https://user-images.githubusercontent.com/113212665/229195682-f5475cbd-e3e3-4f01-8861-50b880e5ffbd.png)

![image](https://user-images.githubusercontent.com/113212665/229195724-cba5ccf0-456c-46cf-a158-7ab1f584a81f.png)

![image](https://user-images.githubusercontent.com/113212665/229195781-15bdc258-df23-4a5b-a404-c8f46ff04ace.png)

_Change to port 8888_ 

![image](https://user-images.githubusercontent.com/113212665/229197066-4ab856a8-0a2b-45a5-92f7-25642d24e3d1.png)

![image](https://user-images.githubusercontent.com/113212665/229197215-aba05a61-1406-40cd-a7a4-455beb17c8ba.png)


![image](https://user-images.githubusercontent.com/113212665/229198150-a677208c-928a-4e6a-9277-883fe239210d.png)

_IIS working on port 8888_ 

![image](https://user-images.githubusercontent.com/113212665/229198223-3cc4dae2-6a5d-489e-96d8-9d332ea5271a.png)

_IIS not working on port 80_ 


**8. Snip the successful packet’s details via Wireshark with the IP & port displaying.**

![image](https://user-images.githubusercontent.com/113212665/229198825-288060ca-2e75-4ebd-86e6-784f4de87629.png)

![image](https://user-images.githubusercontent.com/113212665/229247996-82966509-de88-45ae-9971-b87fb5f80af5.png)
















