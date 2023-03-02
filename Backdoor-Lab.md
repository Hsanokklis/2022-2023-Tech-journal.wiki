Summary: 

[Lab Link](https://champlain.instructure.com/courses/2028042/files/256580723?wrap=1)

[Doc Link](https://docs.google.com/document/d/1ymTef08pPp6nw50p8MG57mewXRM0nH-ui-N61zgTj9M/edit?usp=sharing)


*** 

### Part 1: Getting a command (CMD) shell

**Objective: Understand how APT allows access into a corporate network.**

**Discussion:**  It is important to understand how attackers are able to obtain a shell on a remote system since it is common method of maintaining access and stealing data (exfiltration or exfil).  netcat is a simple but powerful program for establishing connections.    netcat derives it’s name from the linux command for typing the contents of files:  cat  (short for concatenate – join)

**1. Change your Kali hostname**

* type sudo nano /etc/hostname into terminal  

* Change kali to hsanokklis

![image](https://user-images.githubusercontent.com/113212665/219747736-969b3a8a-85c3-43b4-91bc-1e751a345ec7.png)

![image](https://user-images.githubusercontent.com/113212665/219747939-a2cd3e3c-a5ca-46a5-a013-1871612ae7cd.png)

* save the file with command x and then restart your VM 

![image](https://user-images.githubusercontent.com/113212665/219749503-5f4aea2e-2c4e-4a6d-aefa-8a3b1473590b.png)

**2. Connect to someone's computer on port 8001**

On Bob’s computer, a listener (-l) (lower case L) is started on port 8001 and anyone that 
connects to it will get a command prompt on Bob's computer.  The -v is for verbose mode.  It is 
always a good option so you know what is going on as the shell is being setup.

* have partner type command nc -lvp 8001 (to open port) 

![image](https://user-images.githubusercontent.com/113212665/219754038-b9698b1c-9060-432e-8b5a-ac6ef2c71ea0.png)

Me connected to Lily: 

![image](https://user-images.githubusercontent.com/113212665/219755153-9eac821b-469b-46a8-a7d7-1130ccf42527.png)

Lily connected to mine: 

![image](https://user-images.githubusercontent.com/113212665/219754819-fdd473fa-f0ff-4bb6-889b-a7c32243111e.png)

3. Connecting to Antonios part 2 

On Bob’s computer, a listener (-l) (lower case L) is started on port 8001 and anyone that 
connects to it will get a command prompt on Bob's computer.  The -v is for verbose mode.  It is 
always a good option so you know what is going on as the shell is being setup.

![image](https://user-images.githubusercontent.com/113212665/219757144-8731aa63-0fbd-4d66-a504-b2adb21c76b6.png)

![image](https://user-images.githubusercontent.com/113212665/219757393-28c96b7a-01af-423a-94b2-60b88f945923.png)

![image](https://user-images.githubusercontent.com/113212665/219758404-9af91bc2-245b-4007-95b5-ad3d51f566bc.png)

Antonios 

![image](https://user-images.githubusercontent.com/113212665/219758767-623e3693-20f8-421e-88cc-8c4a982b6956.png)

![image](https://user-images.githubusercontent.com/113212665/219758841-c352ed19-3a85-4b1f-9979-ed9d995a038a.png)

![image](https://user-images.githubusercontent.com/113212665/219758905-1a0f38a2-9f99-4223-9990-9b0e439df571.png)

![image](https://user-images.githubusercontent.com/113212665/219759067-e1b8d2f9-7f49-4adf-88e8-89ccb95574ee.png)

![image](https://user-images.githubusercontent.com/113212665/219759138-fd42a189-4e95-4e65-b7b3-92b16b78aa63.png)




