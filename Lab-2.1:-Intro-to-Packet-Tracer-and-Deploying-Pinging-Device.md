## Summary: Our objective in this lab was to begin to understand the functionality and layout of Cisco Packet Tracer. We made an Cisco networking academy account, and  practiced deploying network devices. 

[Doc Link](https://docs.google.com/document/d/1rcspbwdEp84ZPKQ6y2Hkes8QlXukKXMGGBtJbjeCAnc/edit?usp=sharing)
***

## **Part 1: setup** 

**Step 0: Install Packet Tracer on your personal computer**
_It was already on my host workstation_ 

**1. Register for a Cisco Network Academy Account**

## Part 2: Lab

Use Packet Tracer and follow the instructions in the following lab manual

1. Open the "Deploying and Cabling Devices Packet Tracer File" 

![image](https://user-images.githubusercontent.com/113212665/215121848-a2691461-9263-4288-a105-3fad2df04a0c.png)

2. Learn how to deploy devices and cable them in Packet Tracer

![image](https://user-images.githubusercontent.com/113212665/215122241-8688b79a-1c51-4645-8c0f-65afa7235881.png)

The top row is categories of devices 


![image](https://user-images.githubusercontent.com/113212665/215122910-74e58a4b-db94-41be-8e9f-27f326a730c3.png)

The bottom category is subcategories

3.Deploy two 2960 switches 

![image](https://user-images.githubusercontent.com/113212665/215123431-7e1c68b0-4e12-4909-9e56-427b70f407f4.png)

4. Click on End Devices and deploy six PC's 

![image](https://user-images.githubusercontent.com/113212665/215123703-d291c2a6-5686-4f0e-a86e-6a7db04a90ff.png)

5. Connect the PCs to the Switches. Click on "connections" and use the "copper straight through" wire. 
 
![image](https://user-images.githubusercontent.com/113212665/215124261-4af9df96-dcb7-4815-9f0b-175bc87ba046.png)

6. Click on PC0 and click on FastEthernet0

![image](https://user-images.githubusercontent.com/113212665/215124400-4a02f065-df60-4481-bc5e-be5d16a5a7d5.png)

7. Now connect PC0 to Switch 0. When you click on the switch, choose FastEthernet 0/1

![image](https://user-images.githubusercontent.com/113212665/215124610-fc4d76b6-3fec-47d8-aa51-82c5d72d8d59.png)

![image](https://user-images.githubusercontent.com/113212665/215124870-ed24bfe6-72fe-40c5-ba15-cf8f277c8738.png)

The devices are now connected(at first the arrows are blinking and one is green and one is amber but then they both turn green) 

8. Now we are going to cable all the PCs

![image](https://user-images.githubusercontent.com/113212665/215125577-da901332-1503-4a99-8304-5ae742e44346.png)
![image](https://user-images.githubusercontent.com/113212665/215125619-1921c97f-bc3a-470a-b1f6-e7388728424a.png)

9. Now we are going to connect the switches with a "copper cross over cable"

Click on Gigabit 0/1 for both switches

![image](https://user-images.githubusercontent.com/113212665/215126087-fcd4e4f6-ae79-4bf9-be98-9969c04f1463.png)

![image](https://user-images.githubusercontent.com/113212665/215126131-49075d45-8020-4902-8dfb-c9a13973d92e.png)

The wire eventually turns green! 

10. Put your name in! 

![image](https://user-images.githubusercontent.com/113212665/215126498-bcbbc6fa-d8b4-4590-b84d-0d00d35c5e83.png)


## **Part 3: Pinging your packet tracer**

1. Click on PC0, go to the config tab, go to FastEthernet0 and enter the Ip and Subnetmask
 
![image](https://user-images.githubusercontent.com/113212665/215127207-6ee96465-98d1-4926-81b2-f50e5e5c7bcd.png)

2. Do the same thing for PC1(but enter a different IP) 

![image](https://user-images.githubusercontent.com/113212665/215127426-d493d0ee-b674-42ff-b459-50cc90a2130f.png)

3. Click on PC0 and go to the desktop tab 
![image](https://user-images.githubusercontent.com/113212665/215127634-d5d05b0b-6be1-497b-bffc-08a7fd2a628f.png)

4. Click on the command prompt option 

5. Ping PC1 by typing "ping 192.168.3.100"

![image](https://user-images.githubusercontent.com/113212665/215128028-3083275a-3d97-4f78-b193-75ab8392faed.png)

6. Show the successful ping between PC0 and PC1

![image](https://user-images.githubusercontent.com/113212665/215128154-46e7c77d-d6af-4e8e-9edc-208e0b329a5c.png)

