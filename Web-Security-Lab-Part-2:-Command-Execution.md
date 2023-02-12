### Summary: Learn how attackers can execute arbitrary commands via a web application and, potentially, gain a shell.

Windows Commands for the lab: 

* **dir** - Directory listing for Windows 

* **Date** - displays the current date/lets you set a new date 

* **hostname** - displays hostname of the workstation 

* **more** - prints out contents of a file 

* **find** - finds a test string in files 

* **cd** - Change directory 

1. Select Command Injection 

![image](https://user-images.githubusercontent.com/113212665/218342133-8bc2c20b-05e9-481e-aa12-8ce0a5049a8e.png)

_This is an application that will ping an IP address. However, this application is super flawed and allows commands to be added after the address_

2. Enter your host machine address(This will demonstrate how the command is meant to be used) 

![image](https://user-images.githubusercontent.com/113212665/218342263-f3812769-2029-4ddb-97de-9ef4ab9b15c3.png)

* _Ping reply for my VM workstation_

![image](https://user-images.githubusercontent.com/113212665/218342287-f3b89401-a20b-42c0-829b-e56f33e68082.png)


3. Type in command **YOURIP && hostname**

_You should get the ping response and the hostname of the system 
running the application (&& lets us string commands together)_ 

![image](https://user-images.githubusercontent.com/113212665/218342395-0afef8ee-a1ac-4909-923e-84c45dce380a.png)

_The hostname is at the bottom on the ping reply, it is DESKTOP-OFF2MOM_ 

4. Type in command **YOURIP && dir**

_You should get the ping response, but also a directory listing from the server_

![image](https://user-images.githubusercontent.com/113212665/218342474-03b3487c-3531-426f-8a68-eefe243be93b.png)

5. Type in command **YOURIP && systeminfo** 

![image](https://user-images.githubusercontent.com/113212665/218342575-a951a7d5-2a66-4920-80ea-f773b4f02ef5.png)

**Using what you know so far and information from networking in general, try to find the following.**

* Find the MAC address of your playground.

_I typed in the command 192.168.7.85 && ipconfig /all and I was able to find the MAC address_

![image](https://user-images.githubusercontent.com/113212665/218342892-d328fbf5-75a6-4892-a802-fd926c188d6c.png)

![image](https://user-images.githubusercontent.com/113212665/218342823-855bb497-c21a-4753-bc24-b61237a067d7.png)

* Find the original install time & date.

![image](https://user-images.githubusercontent.com/113212665/218342702-291a86ab-dd59-475e-8df2-777081653808.png)

* Find BIOS version. 

![image](https://user-images.githubusercontent.com/113212665/218342691-05528f62-9856-4c04-b7d3-7540cdaecf75.png)





