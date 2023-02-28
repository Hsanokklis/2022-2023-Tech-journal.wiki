### Summary 

[Doc Link](https://docs.google.com/document/d/1D0OyfH2c8ys6IZ3mHn24JDBJ8HyR0qVI7NTu-X2BVyc/edit?usp=sharing)

[Lab Link](https://docs.google.com/document/d/18bAihWD5j1DzUFBYyYoF3OKhvu6Yrixc/edit?usp=sharing&ouid=103915834794071318516&rtpof=true&sd=true)
*** 

### Ceasar Cipher 

Caesar Cipher uses a key called a Shift, which transposes cleartext ‘x’ amount of times to the right, 
which results in ciphertext. 

**Encrypt & decrypt the following without online resources, just like the Romans!**

* (ROT3) smegael = vphjdho  
* (ROT4) frodo = jvshs
* (ROT9) gandalf = pjwmjuo 
* (ROT13) caesar salad = pnrfne fnynq

**Brute force time ... There’s no shift provided, so try all possibilities to decode!**

 * Maxr tkx mtdbgz max ahuubml mh blxgztkw = They are taking the hobbits to isengard. (ROT19) 

### Vigenère
Vigenère technique switches the alphabet used on each letter (called polyalphabetic), based upon a 
secret keyword. We start with a table of shifted alphabets:

![image](https://user-images.githubusercontent.com/113212665/220430525-c88a2fa3-30ba-4287-b413-99c02df54f1b.png)

Now, let’s encode the message “cyber is life” using the keyword “cncs”. We start by repeating the key 

![image](https://user-images.githubusercontent.com/113212665/220430638-57db8c34-5048-45a2-be5d-303e822f7b20.png)

![image](https://user-images.githubusercontent.com/113212665/220431888-64b8a367-760b-4770-aeb0-afe3929c7a4e.png)

### Railfence 

When you rearrange plaintext in a "wave" pattern (down, down, up, up, down, down, etc.), it is called 
railfence encryption.

![image](https://user-images.githubusercontent.com/113212665/220432976-bc9946a9-20fd-4168-ac1a-7f7fa40eef8f.png)

![image](https://user-images.githubusercontent.com/113212665/220433007-b19abd59-5085-4af7-8bd7-848bf5a95275.png)

![image](https://user-images.githubusercontent.com/113212665/220433056-50f40f48-8c9e-4f98-8f3a-66edaba87e4f.png)

**Decrypt the following ciphertext “crsyectba” built using 3 rails**
* cybercats 

**Is Railfence a substitution or transposition cipher? Explain why.**

* It is a transposition cipher because the letters are rearranged but they are not changed(ie not substituted for other letters)

### Hashes

We learned how different hash functions produce a unique fixed string of data that should always match to verify data integrity, as long as the data doesn't change.

* open this link: https://defuse.ca/checksums.htm
* put in the plaintext "Cryptography is as much fun as a person can have!" 
![image](https://user-images.githubusercontent.com/113212665/220433810-722a8352-35c1-4f5f-8684-e5a19d7c3022.png)

**Are the checksums the same?**
* No

**How many characters long is each checksum?**

* MD5 - 32
* SHA1 - 40
* SHA512 - 128

![image](https://user-images.githubusercontent.com/113212665/220434429-37802748-8807-462c-802e-69d3c07692b5.png)

**Change the phrase you typed in by removing one character and click "Calculate.”**

![image](https://user-images.githubusercontent.com/113212665/220434633-492d9c9a-8cd2-4f30-8c23-64bee098fb38.png)

_Changed the capital C to a lowercase c_ 

Is the checksum different from the previous computation?

* yes 

### HMAC 

go to https://beautifytools.com/hmac-generator.php

Copy "Cryptography is as much fun as a person can have!" into the text box, then type a random string of text in the box "Key" that is 
displayed when you clicked on HMAC.  

**My HMAC**

![image](https://user-images.githubusercontent.com/113212665/220435623-a2d88750-dd7c-4c40-9ed4-ca501df417ae.png)


**Partner HMAC**

![image](https://user-images.githubusercontent.com/113212665/220435760-781442a5-5df3-4a8f-a721-ce3e0fbcfd86.png)

**Is the checksum the same for you and your partners?**
* No it is not because we both used different keys

**Both of you type in “SEC250” as the HMAC key**

**My HMAC**

![image](https://user-images.githubusercontent.com/113212665/220436143-d8861cd7-7740-43ff-a435-1cbde8b3affb.png)


**Partner HMAC**

![image](https://user-images.githubusercontent.com/113212665/220436155-c6104a83-312e-402f-a642-235c9aa14188.png)

**download & check an ISO’s integrity, something you’ll be doing in our program frequently**

* download the CentOS-7 Minimal 2009 ISO [here](http://ftp.linux.ncsu.edu/pub/CentOS/7/isos/x86_64/)(Or latest minimal build).

![image](https://user-images.githubusercontent.com/113212665/221731121-c8e3f917-762e-4c8d-9e13-42e8e96df90f.png)

* open the sha265.sum.txt file. This checksum is what we are going to check the download’s checksum against.

* go to https://md5file.com/calculator and select the ISO you just downloaded.

![image](https://user-images.githubusercontent.com/113212665/221731985-abf736c6-6650-40bc-9338-7cf17e5a9000.png)

* sha265.sum.txt file compared to the ISO file 

![image](https://user-images.githubusercontent.com/113212665/221733523-05bbd6b6-beeb-4002-ac04-60bf29e2e362.png)

* Do the both sets of checksums match? Yes 

### **Fun with Public-Private Keys!**



