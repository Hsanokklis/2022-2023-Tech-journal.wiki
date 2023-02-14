## Summary: Using a tool called Damn Vulnerable Web Application(DVWA) to get experience with software vulnerabilities including: command execution, SQL Injection, and Cross-Site Scripting. 

[Lab Link](https://champlain.instructure.com/courses/2028042/files/259649811/download?download_frd=1)

Doc Link

***

### Part 1: setup 

1. Take a snapshot of your windows VM as a backup 

![image](https://user-images.githubusercontent.com/113212665/218165060-898a7edc-8100-4cbf-94f3-59613e09be20.png)  
 
![image](https://user-images.githubusercontent.com/113212665/218165540-f150f9a9-b720-4561-aa24-f228dcd4468d.png)

2. Disable Internet Information Services(IIS) from last week's lab 

_Go to "turn windows features on or off"_

![image](https://user-images.githubusercontent.com/113212665/218166295-d4b6657f-7123-49b8-a848-2d06964f931f.png)

### **3. Download save and install XAMPP**

* _using version 8.2.0 since its the latest one_ 

<img src= "https://user-images.githubusercontent.com/113212665/218338692-9e1f448f-5a02-44b0-80eb-18f0fe2f3a41.png" width="700" height="600">


* _Doing setup with all default options_

![image](https://user-images.githubusercontent.com/113212665/218338813-ab08ae34-3672-4d0a-bb70-3c4e73f17aa6.png)


* _save to the C drive on the xampp folder_

![image](https://user-images.githubusercontent.com/113212665/218338852-eb9939ec-b863-4e0a-bf74-029c073eaa0c.png)


* _Allow access(this screen means that the IIS has been disable and the program will actually work)_

![image](https://user-images.githubusercontent.com/113212665/218339064-3aced723-2dc5-4e53-8678-5f9400134aad.png)


* _Start Apache and MySQL(these are the 2 programs we are interested in for DVWA, we know they are running because they are both showing green_  

![image](https://user-images.githubusercontent.com/113212665/218339142-1fc6dbc2-42b3-4a2c-9eb4-3b1006f966f9.png)


* _We can test apache by going to our browser and then typing in localhost. This is the webpage that should come up_ 

![image](https://user-images.githubusercontent.com/113212665/218339260-c6b5dc67-5e64-4def-93af-d8ad90ee4543.png)


4. Download a copy of DVWA from https://github.com/digininja/DVWA (as a zip file) 

_code ---> zipfile_

![image](https://user-images.githubusercontent.com/113212665/218339456-827e8fc8-aa2a-4872-bd8a-4afae82da026.png)

* _extract all files from the DVWA-master zip file_ 

![image](https://user-images.githubusercontent.com/113212665/218339592-502974c3-e59b-4fc9-9d0b-96c3f6b83968.png)

* _rename the folder to just DWVA_ 

![image](https://user-images.githubusercontent.com/113212665/218339697-a16c49d9-288e-4d67-9a66-5e190736f531.png)

5. Copy the DVWA folder into htdocs in the xampp folder 

Local Disk(C) --> xampp --> htdocs 

![image](https://user-images.githubusercontent.com/113212665/218339858-44d01dd7-124f-45e0-a7a3-c2e2fa03a0ea.png)

* _to test that you have done this right go to your browser and type in localhost/DVWA and you should get an error(which means its correct_

![image](https://user-images.githubusercontent.com/113212665/218339972-39f8fd19-1dbe-46e6-b1a9-a7e5ed7d4c7a.png)

6. Go to DVWA --> config --> rename config.inc.php.dist to config.inc

![image](https://user-images.githubusercontent.com/113212665/218340032-8c149924-6c3e-4ab9-b49c-046d8412c4ce.png)

* _file should look like this_ 

![image](https://user-images.githubusercontent.com/113212665/218340077-7bc9b979-1cb6-4611-a0e2-563d6c0570a5.png)

7. Go to admin for MySQL 

![image](https://user-images.githubusercontent.com/113212665/218340173-95922a70-053d-4e59-bcdd-44767c9602c7.png)

* _should open this site_ 

![image](https://user-images.githubusercontent.com/113212665/218340187-c8d2f44c-bcbb-49dc-ae2a-328604b81229.png)


8. create a dvwa database 

_This is the list of databases_

![image](https://user-images.githubusercontent.com/113212665/218340224-435b75cb-ec58-4793-83b1-bfee02432fc0.png)

* _creating the database_

![image](https://user-images.githubusercontent.com/113212665/218340251-3e21c5cf-07e3-4a3a-b78e-0e9dab78c739.png)

9. Add the user 

* _go to privileges ---> add user account_ 

![image](https://user-images.githubusercontent.com/113212665/218340318-9bdfc0a4-8ef3-4e26-9888-05d9c2a14958.png)

10. Add in user specifications 

* _They have to match what it says in the config.inc.php file(which you can open with notepad)_

![image](https://user-images.githubusercontent.com/113212665/218340499-fd0b95ed-c142-451a-8d89-ef4357989e36.png)

![image](https://user-images.githubusercontent.com/113212665/218340521-12b295fe-2490-400c-811b-856fc39a9b73.png)


11. Grant all privileges on database dvwa 

![image](https://user-images.githubusercontent.com/113212665/218340578-d47a78ea-eb6c-4ebc-bc68-26bab4caeed0.png)

12. Click go to make your new user and make sure you get the popup 

![image](https://user-images.githubusercontent.com/113212665/218340622-21bd7e26-9aad-46f0-b563-a2a7caafd16c.png)


13. Go to the DVWA setup page 

![image](https://user-images.githubusercontent.com/113212665/218340709-ef466b19-51e2-42e1-840a-ef55bce1193b.png)

14. Click the create database button 

![image](https://user-images.githubusercontent.com/113212665/218340735-ee804ebb-d887-47e7-8db4-75320bb4fcf6.png)

* _ if things go right you should get these popups_ 

![image](https://user-images.githubusercontent.com/113212665/218340752-14756483-b959-4550-99fb-c6ac9a234e19.png)

15. Fix allow_url_include, missing gd and reCAPTCHA key 

![image](https://user-images.githubusercontent.com/113212665/218340845-ee0127e3-1277-41d8-8b4d-bc83b999f2ec.png)

![image](https://user-images.githubusercontent.com/113212665/218340868-e69f6e8a-65ca-4763-8b82-223b12fbb158.png)

16. Edit the php.ini file 

* _Go back to the control panel --> Apache --> config --> php.ini_

![image](https://user-images.githubusercontent.com/113212665/218340928-1421eac0-47bc-442a-9d3c-20306fd33364.png)

17. turn on allow_url_include 

![image](https://user-images.githubusercontent.com/113212665/218340996-546d02f9-88fd-4e50-9e10-162a420dea93.png)

* _edit the file to turn it on_ 

![image](https://user-images.githubusercontent.com/113212665/218341024-19abc7d6-63c0-4d0e-bfa9-e8a91ed95d49.png)


18. enable gd 

![image](https://user-images.githubusercontent.com/113212665/218341068-61e4581a-9902-44b2-bdcb-270811ed7ecc.png)

* _to enable it remove the semi colon so that it is no longer a comment_ 

![image](https://user-images.githubusercontent.com/113212665/218341089-843c1d61-017b-4b95-b607-f4177ec6e441.png)

19. Save the file and stop/start apache 

![image](https://user-images.githubusercontent.com/113212665/218341155-869602e4-c926-4933-88ac-d755c5daaa23.png)

20. Input the reCAPTCHA key(in the lab instructions) 

![image](https://user-images.githubusercontent.com/113212665/218341328-cd285267-3330-49e4-b370-59e2eadfcdf1.png)

21. Change default secuirty level to low 

![image](https://user-images.githubusercontent.com/113212665/218341376-c29bf5f7-abf3-4adf-9f4b-0c09c75f2b42.png)

![image](https://user-images.githubusercontent.com/113212665/218341455-75272bc1-f73d-4815-af19-bf7318057fe8.png)

### Fully setup DVWA 

![image](https://user-images.githubusercontent.com/113212665/218822537-adf66682-061d-4c20-a20e-7b7eecff7d27.png)
























