## **Explain and apply Confidentiality, Integrity and Availability**

The CIA triad is an information security model meant to guide an organizations security procedures and policies 

**Confidentiality:**

Deals with keeping an organization's data private. This often means that only authorized users and processes should be able to access or modify data.

_Ex. When you log in, you're asked for a password. If it's been a while since your last log-in, you may be asked to input a code that's been sent to you or some other for of two-factor authentication._ 

_Ex. Can be found in access control methods like two-factor authentication, password less sign-on. Its not just about letting authorized users in, its also about keeping certain files inaccessible._ 

_Ex. Encryption. It helps organizations secure information from accidental disclosure and malicious attacks._ 


**Integrity** 

Means that data can be trusted. It should be maintained in a correct state, kept so that it may not be tampered with, and should be correct, authentic, and reliable. 

_Ex. Can be maintained with access control and encryption. Can be setting a read-only file. Could be hashing or data checksums(which allow data to be audited to ensure the data hasn't been compromised)_ 

_Ex. Data might be protected physically from outside sources that might corrupt it._ 

_Ex. Data integrity is provided by making sure your purchases are reflected in your account and allowing you to contract a representative if there's a discrepancy._ 

**Availability** 

Data should be available to authorized users whenever they require it. This means keeping systems, networks, and devices up and running. 

_Ex. you can log into your account whenever you want, and you may even be able to contact customer support at any tie of the day or night._ 

_Ex. Creating a DDoS response plan and redundancy in your system is a way of ensuring availability. Also load balancing and fault tolerance._

https://securityscorecard.com/blog/what-is-the-cia-triad/

***

## Compare and contrast Symmetric and Asymmetric encryption

**Symmetric Key Encryption**

1. Only requires a single key for both encryption and decryption 
1. The size of cipher text is the same or smaller than the original plain text 
1. The encryption process is very fast 
1. It is used when a large amount of data is required to transfer
1. It only provides confidentiality 
1. The length of key used is 128 or 256 bits 
1. In symmetric key encryption, resource utilization is low as compared to asymmetric key encryption. 
1. It is efficient as it is used for handling large amounts of data 
1. security is less as only one key is used for both encryption and decryption 
1. Examples: 3DES, AES, DES, RC4 

**Asymmetric Key Encryption** 

1. Requires two keys, a public key and a private key, one to encrypt and the other one to decrypt. 
1. the size of cipher text us the same or larger than the original plain text. 
1. the encryption process is slow
1. it is used to transfer small amounts of data
1. it provides confidentiality, authenticity and non-repudiation
1. The length of key used is 2048 or higher 
1. in asymmetric key encryption resource utilization is high. 
1. it is comparatively less efficient as it can handle a small amount of data 
1. it is more secure as two keys are used here - one for encryption and the other for decryption. 
1. Examples: Diffie- Hellman, ECC, El Gamal, DSA and RSA


https://www.geeksforgeeks.org/difference-between-symmetric-and-asymmetric-key-encryption/

***

## Different kinds of encryption algorithms

* (DES) Data Encryption Standard

A symmetric block cipher which encrypts blocks of data consisting of 64 bits with a 56 bit key 

* (AES) Advanced Encryption Standard 

A symmetric block cipher which works by repeating the same action multiple times and has a block size of 128 bits 

* RC4

A variable stream cipher based on random permutation (symmetric) 

* RC5 

A block cipher with variable block size, key size, and # rounds. Default key size is 128 bits (symmetric) 

* RC6

A symmetric key block cipher derived from RC5 with two additional features, 1: Uses interger multiplication, 2: uses 4 bit working registers 

* (DSA) Digital Signature Algorithm 

An algorithm which is used to generate and authenticate digital signatures of sensitive or unclassified applications. Defined in the Federal Information Processing Standard. (asymmetric) 

* (RSA) Rivest Shamir Adleman 

A public key encryption system used for public key encryption and digital signatures. It uses mathematical computations using large prime numbers (asymmetric) 

* Ceasar Cipher 

![image](https://user-images.githubusercontent.com/113212665/222587857-83b9f8cf-2257-4636-a1d6-e1163cd164e7.png)\

* Atbash Cipher 

![image](https://user-images.githubusercontent.com/113212665/222587942-4ae9a5bd-4da6-43db-9807-27299a487026.png)


* Pigpen Cipher 

![image](https://user-images.githubusercontent.com/113212665/222588000-dd67754f-9c50-427a-83cc-44196c5461d2.png)


* Rail Fence Cipher 

![image](https://user-images.githubusercontent.com/113212665/222588132-233150f8-39a7-4b3d-a2d3-87a181f954a9.png)


* Vigenère Cipher 

![image](https://user-images.githubusercontent.com/113212665/222588173-06e7d814-2277-4bd2-b96f-16b43d050b00.png)


http://practicalcryptography.com/

https://www.keyfactor.com/resources/types-of-encryption-algorithmns/

https://www.arcserve.com/blog/5-common-encryption-algorithms-and-unbreakables-future

***

## Different kinds of malware

* Ransomware 

Uses encryption to disable a target's access to its data until a ransom is paid. The victim is rendered partially or totally unable to operate until it pays, but there is no guarantee that payment will result in the necessary decryption key or that files will function properly afterwards. 

* Fileless malware 

Doesn't install anything initially, instead it makes changes to files that are native to the OS, such as PowerShell or WMI. Because the OS recognizes the edited files as legitimate, a fileless attack is not caught by antivirus software, and because these attacks are stealthy, they are up to 10 times more successful then traditional malware attacks.

* Spyware 

Collects information about uses activities without their knowledge or consent. This can include passwords, pins, payment information, and unstructured messages. It can operate on a desktop browser, app or phone. 

* Adware 

Tracks a users surfing activity to determine which ads to serve them. It is similar to spyware, but it does not install any software on a user's computer not does it capture keystrokes. The danger is that it is an invasion of privacy. It can be used to create a whole profile about someone, such as family, friends, addresses which is all data that could be used for other malicious purposes. 


* Trojans 

Disguises itself as desirable code or software. Once downloaded, the trojan can take control of the victims systems for malicious purposes. They hide inside games, apps, software patches, or in attachments included in phishing emails. They require users to download them. 

* Worms 

spreads through a network by replicating itself. They target vulnerabilities in OS's to install themselves into networks. They can gain access in may ways: thorough backdoors built into software, through unintentional software vulnerabilities, or through flash drives. Once in place worms can be used to launch DDoS attacks, steal sensitive data, or conduct ransomware attacks. They do not use applications to execute. 

* Virus 

A pieces of code that inserts itself into an application and executes when the app is run. Once inside a network a virus may be used to steal sensitive data, launch DDoS attacks or conduct ransomware attacks. It cannot execute or reproduce unless the app it has infected is running. 

![image](https://user-images.githubusercontent.com/113212665/222592404-ef0513ed-e48f-4988-aad0-bcda330dcb06.png)

* Rootkits 

software that gives hackers remote control of a victim's device with full admin access. They can be injected into applications, kernels, hypervisors or firmware. They spread through phishing, malicious attachments, malicious downloads, and compromised shared drives. They can be used to conceal other malware like keyloggers. 

* keyloggers 

A type of spyware that monitors user activity through keystrokes. They have legitimate uses, such as businesses can use them to monitor employee activity and families may use them to keep track of children's online behaviors. 

* Bots 

A software application that performs automated tasks on command. They are used for legitimate purposes, such as indexing search engines, but when used for malicious purposes they take the form of self-propagating malware that can connect back to a central server. Normally bots are used in large numbers to create a botnet, which is a network of bots to launch broad remotely controlled floods of attacks such as DDos attacks. Botnets can become quite expansive. The botnet Mirai IoT botnet ranged from 800,000 to 2.5 million computers. 


* Wiper malware 

malware with the purpose of erasing user data beyond recoverability. They can be used to take down computer networks in public or private companies across various sectors. Threat actors also use wipers to cover up traces left after an intrusion, weakening their victim's ability to respond.  

**

* Access control methods

* Different website attack methods

* What are certificates and how are they used?

* AAA framework.

* Hashing 
