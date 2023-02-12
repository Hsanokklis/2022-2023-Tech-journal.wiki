### Into: Cross-site scripting attacks (XSS) can lead to malicious attacks where the user is redirected to a malicious site, download exploits in the background with malicious iframes, annoy users with endless pop-up messages, etc.  These attacks are difficult to detect so programs like NoScript have been designed to disable scripting on websites.However, many sites require scripting for a good ‘user-experience’ so these tools can annoy some people so they just disable it.  XSS attacks should be taken seriously because they can pose high-risk vulnerabilities to an organization or users visiting the organization’s site.  Even more problematic is that a large site like CNN may not be compromised, but one of their ad providers could be compromised and that has the appearance of CNN carrying a malicious payload, when it is a third-party.

### Objective: : Demonstrate how XSS works by testing to determine if an application is vulnerable and then performing the attack.

1. Go to XSS(reflected) 

![image](https://user-images.githubusercontent.com/113212665/218344239-ca70200b-c69c-42b8-8138-974b393d4ded.png)

2. Test for basic XSS vulnerability by entering the string:**<b>hi</b>** 

![image](https://user-images.githubusercontent.com/113212665/218344273-4e6c12c6-8c76-43c0-a084-7222636cd893.png)

3. Try a pop-up message by entering: **<script>alert('attack');</script>**

_you may have to enable popups in advanced settings of the site_ 

_The lab documentation was wrong and had double quotes inside of the attack code, it should be single quotes_ 

![image](https://user-images.githubusercontent.com/113212665/218344418-c021e50b-5845-4dda-9fd0-8dc77f7f2b3e.png)


