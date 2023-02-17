### Summary: Setting up A Windows and Kali Linux VM to be used for future labs

[Doc Link](https://docs.google.com/document/d/1HuHXWaYnPVMYQQmMmwn1LmLgConssJ8Br6ivZTkJgV4/edit?usp=sharing)

***

**Install Windows 10 VM:**

1. Open VMWare Workstation Pro.
1. Click on Home and then Open a Virtual Machine. 
1. Open VM: X:\VMs\S23\misc\windows.10.ltsc.f22  (See: [importWindowsVM01.PNG](https://champlain.instructure.com/courses/2027978/files/257438005?wrap=1)) 
1. Name it: username.Win10
1. Save to default location
1. When it is done importing, open it (power on). 
1. login using the user "champuser" and the password "Ch@mpl@1n!22
1. Change your password in the VM to something safe and appropriate (Settings->Accounts->Sign in Options->Password). (See: [importWindowsVM02.PNG](https://champlain.instructure.com/courses/2027978/files/257438007?wrap=1) )
1. Do all labs that require Window 10 Admin privileges on this VM.

![image](https://user-images.githubusercontent.com/113212665/219781027-02d782e2-3777-4465-b55f-978e701eb5cc.png)

**Install Kali Linux VM:**

_Part 1_ 

1. Start VMWare Workstation Pro
1. We don’t have admin access to the lab computers, so click Skip this Version.
1. Click Home tab and then Create a New Virtual Machine
1. Select typical
1. Browse to X:\ISOs\S23\sec250 and select kali-linux-2022.3-installer-amd64.iso and then next
1. Select Linux
1. Set the Virtual machine name to your username.kali. For me, that would be dginter.kali
1. Specify a maximum disk size of 20.0 GB (default) and split virtual disk into multiple files (default)
1. Choose to customize the hardware
1. Change the Network Adapter from NAT to Bridged and click close
1. Verify Network Adapter is Bridged and click Finish

_Part 2_ 

1. Click Power on this virtual machine.
1. Select Graphical install 
1. Select English (language)
1. Select United States (location )
1. Select American English (keyboard)
1. Wait for installation setup. Give your system a hostname of username.kali
1. Provide a Full name
1. Provide a username 
1. Provide a reasonably good password and enter it into your password manager.
1. Set timezone to Eastern
1. Use Guided - use entire disk
1. Partition disks: use selected.
1. Select All files in one partition
1. Finish Partitioning and write changes to disk.
1. Select Yes to write the partition to the virtual disk.
1. Wait for installation
1. Select software. I use the defaults
1. Select yes to install grub
1. Click the device (/dev/sda) as the location for the boot loader
1. Click Continue to reboot and then in the yellow box select I finished installing

_Wireshark running on the Kali VM_
![image](https://user-images.githubusercontent.com/113212665/219782110-01a772c1-576f-45d1-878f-9888db95291a.png)

