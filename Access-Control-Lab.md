### Summary: 

Lab link: https://champlain.instructure.com/courses/2028042/files/256580715/download?wrap=1

Go to Programs--> Programs and features --> Turn Windows features on or off

![image](https://user-images.githubusercontent.com/113212665/216788305-671a4c9e-e5bf-413a-9d0b-8e5be0ec026d.png)

Go to Internet Information Services --> World Wide Web Services 

![image](https://user-images.githubusercontent.com/113212665/216788439-8e05b920-17b1-4156-9c0c-129f728e03de.png)

**Network Access Control**

1. Enter localhost into chrome

![image](https://user-images.githubusercontent.com/113212665/216788632-f7dd563e-92ec-489c-8215-e5e05e4f2409.png)


2. Copy the following into notepad: 

<html>
<body bgcolor="33bb77">
This is Hannelore Sanokklis’s web page ... sweet!
</body>
</html>

Put it in this folder C:\inetpub\wwwroot as web1.html”

![image](https://user-images.githubusercontent.com/113212665/216788788-cde40911-fccb-4d6d-a1d8-ef97df2c0094.png)

_we had to run notepad as an admin or we could not save it to the wwwroot folder._ 

**enter localhost/web1.html**

![image](https://user-images.githubusercontent.com/113212665/216789005-dbb3716a-b653-4b8b-b537-b24b62ff7ad7.png)

Enter http://192.168.7.75/web1.html (James IP address) 
_testing connectivity to neighbor’s page_

![image](https://user-images.githubusercontent.com/113212665/216789095-8a5d7e49-7098-43c5-86bb-e2ff7a9c2bf2.png)

**Open windows firewall and go to advanced settings**

![image](https://user-images.githubusercontent.com/113212665/216789224-7d2d253b-2c5f-4671-8349-22474d4140dd.png)

Set the firewall rules so that one neighbor cannot access your web server: go to inbound rules --> World Wide Web Services(HTTP Traffic-In) 

![image](https://user-images.githubusercontent.com/113212665/216789481-32e22e23-c7e0-4a77-b6db-34737d6eddae.png)

**Add a new rule so that no one can ping(icmp) your system)**

![image](https://user-images.githubusercontent.com/113212665/216789559-095aaf69-e303-4c29-9f65-3bde525ff601.png)

![image](https://user-images.githubusercontent.com/113212665/216789623-14775b43-a52f-4c63-b19e-b5a6cc0f9eb8.png)

![image](https://user-images.githubusercontent.com/113212665/216789629-759ed3af-5d27-44a1-8def-2305e5a69db5.png)

![image](https://user-images.githubusercontent.com/113212665/216789694-a8fdf0b5-3994-4d7c-a550-2645688df9f2.png)

Blocking James 

Not being able to connect to James website anymore 

![image](https://user-images.githubusercontent.com/113212665/216789676-cbc77b31-7f50-4d41-8701-c8bf7a5527d6.png)

next, disable the firewall rule(enable connection on the Web rule) 

**File level Access Control**

on the Windows 10 virtual machine in the middle, create users: 
i. Create a user for yourself - soup
ii. Create a user for both of your neighbors
iii. Create an account called instructor

![image](https://user-images.githubusercontent.com/113212665/216789996-b568ee3b-bba9-4c5c-8f60-5b96b2a35f56.png)

Make a folder in the C drive, CyberTestMonkey

![image](https://user-images.githubusercontent.com/113212665/216790037-6775de89-2e28-4eb9-a2b3-2076118b6b79.png)

Go to sharing: 

![image](https://user-images.githubusercontent.com/113212665/216790172-26f4bacf-69ef-4025-af51-34085b854c7b.png)

Go to Permissions: 

![image](https://user-images.githubusercontent.com/113212665/216790196-0a45fa82-aac0-4426-bdef-7ad8889be319.png)


![image](https://user-images.githubusercontent.com/113212665/216790113-0faccb31-2173-4103-9a79-93de69b82d05.png)

![image](https://user-images.githubusercontent.com/113212665/216790139-ed68a1d6-7d79-4b31-98c8-b07238a5fa96.png)


Make a txt file in TestMonkey 

![image](https://user-images.githubusercontent.com/113212665/216790221-662d9426-6b72-4d0a-9fe3-ee4b3a9804ea.png)


Enable remote desktop in settings 

![image](https://user-images.githubusercontent.com/113212665/216790374-f40cf14e-4969-46fc-b40e-9c0fab281ba9.png)

James connecting to VM 

![image](https://user-images.githubusercontent.com/113212665/216790455-e3228f51-bb61-494f-a281-8a5b8cf1d209.png)

I had to share the folder

![image](https://user-images.githubusercontent.com/113212665/217330593-2f628ac1-f145-4659-956d-001336b89772.png)

I gave permissions to James and Mike with the sharing part 

![image](https://user-images.githubusercontent.com/113212665/217330650-3566b45f-a6e8-4813-b3a1-1ca7c8cf433a.png)


To add users that were able to remote desktop into the VM we went to control panel --> System and Security --> System ---> Allow remote access --> select users

![image](https://user-images.githubusercontent.com/113212665/217333445-6e41387b-03f7-4cb7-af9f-5aef44390609.png)

![image](https://user-images.githubusercontent.com/113212665/217333479-a75f1988-24d1-43e6-8124-00e0f3929f74.png)

This is when the user Mike remoted into my desktop

![image](https://user-images.githubusercontent.com/113212665/217333733-fdf4f0bd-b68f-4828-81c7-8fbbcf654ba1.png)


Denied access for the Mike user! 
![image](https://user-images.githubusercontent.com/113212665/217336677-acb846a2-7665-477a-8e97-3a7c08290111.png)

Me connecting to mikes computer: 
![image](https://user-images.githubusercontent.com/113212665/217339123-74356913-a9ad-4155-a572-79295dba3a01.png)



