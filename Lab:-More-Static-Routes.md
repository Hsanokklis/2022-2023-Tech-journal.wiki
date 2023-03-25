### Summary: Creating a network with Static routing to understand how it works

[Doc Link](https://docs.google.com/document/d/1S3HhZeuMFrlE5IRpIK-F7Imyc-SMOa7oYJeucaK8VQM/edit?usp=sharing)

*** 
## Set up the network

![image](https://user-images.githubusercontent.com/113212665/227560846-43dd6e1d-42e6-4edf-bec9-0cdb3763f916.png)

_Make sure you put in all the default gateways within each router in each network so that the PCs on the network can communicate with the router(the default gateway is the first useable IP address)_

* Put the HWIC-2T serial port into the routers (this gives you serial ports to connect the routers)

![image](https://user-images.githubusercontent.com/113212665/227559963-80eb8e03-d88a-41db-9e6b-b4ff4fc89bdb.png)

## Label all networks with netID

![image](https://user-images.githubusercontent.com/113212665/227562559-07dfb99e-210b-4497-8d42-0b3cc23dac4a.png)

## Label router ports with IP addresses 

_The default gateway is the first available IP address_

## Add static routes to all routers 

_You essentially need to manually input the RIP for each router. If a router is connected to a network it can communicate with it, but if it is not, then you need to tell it how to access the other networks through the other routers._

![image](https://user-images.githubusercontent.com/113212665/227681820-03398e4e-ec2b-4d09-afc0-a0f0b6359fdd.png)

* Network 

This is the network ID of the network 

* Mask

This is the subnet mask of the networks  

* Next Hop

This is the IP address of the device you need to get to to get to another network, so in this case it would be the IP address of the router that would let you access another network

_Router1 and Router3 will need to have 3 Static addresses because there are 3 other networks they are trying to reach_

![image](https://user-images.githubusercontent.com/113212665/227689517-a4a31bea-7605-4fc8-b919-dfe547d9658d.png)

![image](https://user-images.githubusercontent.com/113212665/227689524-11d11a23-0baf-4e97-8087-4f1b53d13bf1.png)

![image](https://user-images.githubusercontent.com/113212665/227689546-3e3ef8e0-d97d-4643-a834-d35710c9f06e.png)

![image](https://user-images.githubusercontent.com/113212665/227689554-2e9f3bc7-4f3d-4f5b-84b1-afb9668cff3e.png)

## All PCs need correct IP addresses 

![image](https://user-images.githubusercontent.com/113212665/227689603-e01f6a73-af75-4063-8014-173c5d5cda9e.png)

![image](https://user-images.githubusercontent.com/113212665/227689610-8b1dacf6-6c96-457a-97c2-c6d2587a006f.png)

![image](https://user-images.githubusercontent.com/113212665/227689617-8dd823e3-c4e5-4813-b266-ae891eb72668.png)

![image](https://user-images.githubusercontent.com/113212665/227689627-325510e9-c32a-43ea-8b30-0d3ca2df3460.png)

## Test Machine needs to be able to ping all PCs in each network 

**Network 3 to Network 2**

![image](https://user-images.githubusercontent.com/113212665/227689979-4b4891a4-20a8-4efa-9ebb-269febc44a09.png)

**Network 3 to Network 1** 

![image](https://user-images.githubusercontent.com/113212665/227690036-b2bfd539-acc2-44ab-adc4-501a4e6f645a.png)

**Network 3 to Network 0** 

![image](https://user-images.githubusercontent.com/113212665/227690060-3d9fc757-49c5-4bd5-93dc-c338da1e0ffa.png)


## Complete the below IP Table

![image](https://user-images.githubusercontent.com/113212665/227550284-664804d0-f2b1-4602-8432-6b5a671320e0.png)

## Final Network setup

<img width="900" height="600" src="https://user-images.githubusercontent.com/113212665/227690320-9b8baee8-b864-41f8-b53d-113d0fce74ec.png">



