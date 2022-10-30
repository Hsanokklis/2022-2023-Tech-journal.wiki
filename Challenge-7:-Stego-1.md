## _Cyber Command: The hackers have hidden a message in this image. Find out what it is._

***

**Image:**
 
<img src="https://user-images.githubusercontent.com/113212665/198701604-4490c4b6-97d2-4a99-b46d-74a347a44a5a.png" height="400" width="300">



**Answer: SKY-TVJI-2063**

***

## Methods used: 

I first started by looking at the [meta data](https://www.metadata2go.com/) in the image to see if anything stood out that I could decode as a flag. Nothing stood out to me so I used a website that gave me tips for finding flags in images. I ended up using my Kali Linux VM to run commands in the terminal because it was just easier to install things and some of the commands didn't work in the windows command line. Using the website I found as a guide, I typed these commands into the command line: 

_Before I typed in the commands I needed to be in the directory that the image was in. To do this I just typed in **ls** to list the directories and then typed **cd Desktop** to go to the directory._ 

_file hello.jpg_

* This command didn't come up with anything that I could tell 

_exiftool hello.jpg_ 

<img src="https://user-images.githubusercontent.com/113212665/198861611-1b0b13f4-22c0-4343-b472-d517bf57bd4d.png" height="500" width="400">

* I needed to install this in my Kali with the command **sudo apt install libimage-exitool-perl -y** I tried this a few times and it just coming up with an error message when I tried to execute the command so I gave up on this one. The command was suppose to display a lot of the metadata of the image, and within this meta data there would be a **comment** section that would most likely have contained the flag. 

_xxd_ 

* I ran this, but really didn't understand what I was looking at when I ran it. The xxd command allows you to take a file and dump it in a hexadecimal format. Sometimes there will be comprehensible words when this is done, but a lot of times challenges are not as straight forward. 

<img src="https://user-images.githubusercontent.com/113212665/198861635-0fd40493-eb18-4450-9b4a-a7da1328a59d.png" height="600" width="500">


_strings_ 

* this command prints out strings of 4 characters contained in the file. This seemed like the most promising method. I actually was not able to find the flag and had to click on the solution. They used this strings method. They typed in **strings hello.jpg | grep SKY**. I am not sure what the **| grep SKY** means, but when I typed it in, the out was the only string that contained SKY, so I assume the command outputs the specific thing you want it to. I didn't know what the flag was suppose to be and I wasn't sure how I was suppose to know that SKY was going to be in the flag. I was overall a little confused by this challenge, but I am glad I found a good website that has commands for flags in images. 


***
## Links used: 

[Beginners CTF Guide](https://infosecwriteups.com/beginners-ctf-guide-finding-hidden-data-in-images-e3be9e34ae0d)