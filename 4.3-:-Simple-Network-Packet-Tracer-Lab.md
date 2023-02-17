### Summary: 

**Objectives: Build and observe a Simple Network with 2 Networks**

Goals: 

* Observe the role of the router
* Identify the impact of each networks as it's own Broadcast Domain


[Doc Link](https://docs.google.com/document/d/1QMODtq8QE5FNyQbYCltliuHhuzQh6EPoiC746aSuOAM/edit?usp=sharing)
***


**1. Deploy and name your devices**

![image](https://user-images.githubusercontent.com/113212665/218635826-27ed9408-de3a-4993-8360-f638d8a55241.png)

**2. Connect your devices**

1. Foster Laptop(FastEthernet) --> Foster Switch(FastEthernet0/1)

1. Skiff Server(FastEthernet0) --> Skiff Switch(FastEthernet0/1)

1. Foster Switch(FastEthernet0/2) --> CNCS Router(FastEthernet0/0)

1. Skiff Switch(FastEthernet0/2) --> CNCS Router(FastEthernet0/1)

_I had to turn on the ports for the Ethernet connects in the CNCS router_ 

![image](https://user-images.githubusercontent.com/113212665/218636619-68c69f5f-1d12-4dde-832c-363ec7e061d4.png)


**3. Assign the IP 192.168.3.1 and subnet mask 255.255.255.0 to the Interface connected to the Foster Network**

![image](https://user-images.githubusercontent.com/113212665/218636978-7c076d35-e1c6-42e4-aa49-b79cf1d22dcf.png)

**4. Assign the IP 192.168.1.1 and subnet mask 255.255.255.0 to the Interface connected to the Skiff Network**

![image](https://user-images.githubusercontent.com/113212665/218637120-2980d0b2-227a-4fef-87de-c1a9d37ab628.png)

**5. Configure IP's subnet mask and Default Gateway on the Laptop and Server**

* On the Laptop assign 192.168.3.20, mask 255.255.255.0 and 192.168.3.1 as the Gateway
* On the Server assign 192.168.1.40 Mask 255.255.255.0 and 192.168.1.1 as the Gateway

**6. Ping the server from the laptop:**

![image](https://user-images.githubusercontent.com/113212665/218637868-51946d9e-ae6a-48b5-937e-dbda7ea2742a.png)

### Traffic Analysis in Packet Tracer

1. Go into "Simulation Mode" in Packet Tracer (stopwatch on lower right)

2. From Laptop - open up "Web Browser" on Laptop Desktop

3. Enter the IP address of server and hit "go"

5. Continue until you see HTTP Packets in the Simulation Panel

![image](https://user-images.githubusercontent.com/113212665/218780888-78880192-86d3-49db-9062-afc3c347061d.png)

6. Review Packet Details of a HTTP Packet in the Simulation Panel

![image](https://user-images.githubusercontent.com/113212665/218786533-b9149c7a-c63c-4113-bc2e-da1a2c9e1177.png)

Src: 0060.3ED3.8D78

Dest: 00E0.F9E0.7201

### Practice Saving Router config

1. Go back to Real-Time mode (clock)

2. From Router: Config Tab: Save NVRAM

![image](https://user-images.githubusercontent.com/113212665/218786967-498a6b68-70a5-4fef-b675-ffec8b65b8f0.png)

![image](https://user-images.githubusercontent.com/113212665/218788565-61ad1003-88ee-4743-98ea-c59cc54d23eb.png)

_this would be a command that is run in real time to save the config file of the router(this will save the IP addresses and the work you have done._ 

3. From Router: Got to "Physical Tab" and use power button to turn off router. 

![image](https://user-images.githubusercontent.com/113212665/218787137-92a9662e-527a-4100-9f53-de67a7cfe854.png)

4. Power back on by clicking the button again

![image](https://user-images.githubusercontent.com/113212665/218787220-735758b5-010a-42da-b36a-c497eb4a8018.png)

5. Check router to make sure Interface IP's are still there

* FastEthernet0/0

![image](https://user-images.githubusercontent.com/113212665/218787826-e42089ca-d640-4a7d-9afc-17d1cbf893d7.png)

* FastEthernet0/1

![image](https://user-images.githubusercontent.com/113212665/218788858-ddb0dd38-6940-40f2-add8-7d4e05c28f7a.png)
























