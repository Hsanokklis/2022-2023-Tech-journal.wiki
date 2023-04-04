### Summary

Doc Link 

* Network IDs are already assigned. 
* Some configuration have been done. You need to complete the rest in order to turn in Steps 5 and 6. 
* Show all work in Packet Tracer. Create a text doc inside Packet Tracer, add to is as you work.

***

### **Step 1: Assigned IP addresses and gateway addresses on Each PC.**

**Test Machine:**

![image](https://user-images.githubusercontent.com/113212665/229306584-37b40aa0-695c-47f8-bd6f-9bd1fce796aa.png)

**PC1**

![image](https://user-images.githubusercontent.com/113212665/229306601-74452d80-20a8-44ef-a394-35387f900a32.png)

**PC2**

![image](https://user-images.githubusercontent.com/113212665/229306617-e9e20589-3fa4-46c4-b903-e87f6408ce03.png)

**PC3**

![image](https://user-images.githubusercontent.com/113212665/229306626-c491e677-515b-4cf8-a36c-043372ec482d.png)

**Laptop0**

![image](https://user-images.githubusercontent.com/113212665/229306641-a454f1ac-2939-468e-b685-a8d83a62b4c8.png)

**Laptop1** 

![image](https://user-images.githubusercontent.com/113212665/229306648-ddc7ae89-b24f-4cbd-a1c9-f760f9fd93f1.png)


### **Step 2: Assign IP Addresses on each Router port**

**Router0** 

![image](https://user-images.githubusercontent.com/113212665/229307228-ddb350ab-8424-439e-b084-8ab72f3ff83b.png)

**Router1**

![image](https://user-images.githubusercontent.com/113212665/229307241-a5932aca-743c-4f1b-a6b4-256dd513bc88.png)

**Router2**

![image](https://user-images.githubusercontent.com/113212665/229307252-116a7a4c-e588-4421-8183-ba3d9ec55404.png)

**Router3**

![image](https://user-images.githubusercontent.com/113212665/229307268-314ea969-7b2a-4fe6-abd5-dc8b1ab35c4a.png)

**Router4** 

![image](https://user-images.githubusercontent.com/113212665/229307278-d41218d3-8455-4f39-9741-14b4fb0be63c.png)


### **Step 3: Configure Static Routes on routers 0, and 1, and RIP Routes to routers 2 and 3.**

_The static devices cannot ping the rip devices, so we are only configuring the static and rip to ping the other routers that are rip and static._

_to get this lab to work Ginter told up we could do all RIP on the device or all static_ 

**Static Router0**

![image](https://user-images.githubusercontent.com/113212665/229829178-8ac615ff-d45c-42ba-9729-34a99c6e92d7.png)

**Static Router1**

![image](https://user-images.githubusercontent.com/113212665/229829093-3061bee9-7afc-412b-9971-578bd433840b.png)


**RIP v2 Router2**

![image](https://user-images.githubusercontent.com/113212665/229827756-4b3868b5-0be1-4e3f-b480-e025d1d16fc2.png)

**RIP v2 Router3**

![image](https://user-images.githubusercontent.com/113212665/229827852-15de2e1c-b7af-4186-adc0-94c8a6c3d2c5.png)

### **Step 4: Create to VLANS on Switch0, name them "Your First Name" and "Your Last Name". Assign port Fa0/1 to "Your First Name" and port Fa1/1 to "Your Last Name"**

![image](https://user-images.githubusercontent.com/113212665/229308034-ba2c96b8-1d09-4b0f-97f8-99863d2536ae.png)

* Fa0/1 - Hannelore(10) 

![image](https://user-images.githubusercontent.com/113212665/229831671-5fec904a-72fe-4b1c-8fc4-40855aa259dc.png)
* Fa1/1 - Sanokklis(20)

![image](https://user-images.githubusercontent.com/113212665/229831617-f7a35486-66dc-4b47-82ae-8f1fb06678aa.png)

_IOS commands_ 

![image](https://user-images.githubusercontent.com/113212665/229831455-d9673aa6-3eac-4da6-ba8b-17f9c000f2e4.png)

### **Step 5: At the end "Test Machine" should be able to ping PCs 1, 2 and 3. Screen capture command line ping (not PDUs) of "Test Machine" pinging PCs 1, 2, and 3.**

**Static network** 

_Test Machine can ping PC1 and vice versa_ 

![image](https://user-images.githubusercontent.com/113212665/229830474-92ad234c-b6bc-417f-914e-fb7e7262eeed.png)

**RIP network** 

_PC2 can ping PC3 and vice versa_ 

![image](https://user-images.githubusercontent.com/113212665/229830778-417ed857-9a17-42cd-8728-47975ee1ded8.png)


### **Step 6: Screen Capture the VLAN database from Switch0**

_VLAN database_

![image](https://user-images.githubusercontent.com/113212665/229831904-ded2b3d3-1caf-4d72-94d4-d48fad8cde25.png)

_IOS command_ 

![image](https://user-images.githubusercontent.com/113212665/229832113-264326e3-f5fa-438a-8cb0-44ab1d394aa5.png)

_no vlan deletes the vlan_


_All devices connected_ 
![image](https://user-images.githubusercontent.com/113212665/229826026-ec8298d2-55c4-4bb6-b760-0d8a3d6e5344.png)

