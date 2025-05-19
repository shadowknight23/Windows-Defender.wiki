**Microsoft Defender and Microsoft Firewall**

**Lab 1: Microsoft Windows Defender and Antivirus**

For this lab, I will go through using Microsoft Windows Defender and Antivirus.

Firstly, navigate to the Settings on Windows:

![image](https://github.com/shadowknight23/Windows-Defender/assets/148028174/fc665f3a-b7d1-4ee5-9664-f7c58a04ff7b)


Scroll down and click on Update & Security:

![image](https://github.com/shadowknight23/Windows-Defender/assets/148028174/687ad4b2-5c51-4624-94e6-c358b113c217)
![image](https://github.com/shadowknight23/Windows-Defender/assets/148028174/faa2069b-e381-4d0f-95d8-448e3561b9e3)


Click on Virus & threat protection:

![image](https://github.com/shadowknight23/Windows-Defender/assets/148028174/823bee72-6048-4166-b29f-98f8e504349a)

When you open this screen, you will see the following features:

    • Current Threats: This feature shows if there are any threats on the device itself, and also show when the last scan occurred. You can also run different scans as well, e.g: Quick scan, full scan or custom scan.

    • Virus & threat protection settings: This feature provides options for managing your virus and threat protection settings. You can customise your protection level, opt to send sample files to Microsoft, exclude files or folders from scans, or temporarily stop your protection.

    • Virus & threat protection updates: This feature will allow you to view the last time your virus definitions were updated. You can also manually check for updates.

    • Ransomware protection: Here, you can choose to enable controlled folder access. This protects memory, files, and folders from unauthorised changes.

Now to run a quick scan on the device and check for any threats:

![image](https://github.com/shadowknight23/Windows-Defender/assets/148028174/1ad1744d-5803-4f8c-8483-2d637be49600)
![image](https://github.com/shadowknight23/Windows-Defender/assets/148028174/61312efa-8f69-42cd-a5e3-f91728c37be1)

No threats were found from the quick scan as seen in the threat history below:

![image](https://github.com/shadowknight23/Windows-Defender/assets/148028174/b7bf9e39-16b0-4f63-b43f-757bb3b1e6e2)
![image](https://github.com/shadowknight23/Windows-Defender/assets/148028174/648ef655-e3b3-4093-b9bd-0b5dd0260d05)

Now I will run a custom scan on the Downloads folder on Windows. To do this, I will need to use the custom scan option:

![image](https://github.com/shadowknight23/Windows-Defender/assets/148028174/ab1c9fd7-0465-4ee6-ad17-b459376522ca)
![image](https://github.com/shadowknight23/Windows-Defender/assets/148028174/5fe2ca3e-8d15-4b91-bd75-48843ce62378)

After clicking on Custom scan, click Scan now, click Downloads and click Select Folder:

![image](https://github.com/shadowknight23/Windows-Defender/assets/148028174/5093ed56-aaf4-41f9-b109-26278060445e)

In this case, the scan was quickly done since there aren’t many files in the Downloads folder:

![image](https://github.com/shadowknight23/Windows-Defender/assets/148028174/bbb9f5ad-382a-44c8-97d0-1f71bcae1a51)

![image](https://github.com/shadowknight23/Windows-Defender/assets/148028174/8ee047cf-8797-49fd-8917-fabbb1c51daa)

This completes the lab for Microsoft Windows Defender and Antivirus. I will now move onto the lab for Microsoft Windows Defender Firewall.






**Lab 2:  Microsoft Windows Defender Firewall**

For this lab, I will go through using Microsoft Windows Defender Firewall.

First, click on Windows Security:

![image](https://github.com/shadowknight23/Windows-Defender/assets/148028174/b39847b0-b411-4751-b664-1f94d162b7ca)

Click on Firewall & network protection:

![image](https://github.com/shadowknight23/Windows-Defender/assets/148028174/0c898a33-d0b4-4e47-84c8-9f0243cd758e)

These are the features available on the firewall:

![image](https://github.com/shadowknight23/Windows-Defender/assets/148028174/2af38ee8-07f0-4ecd-bbcb-5ffaf95285a7)

    • Domain network: Domain networks are workplace networks. A computer must be a part of the domain in order to communicate with other computers on that network. 
    • Private network: Private networks are discoverable networks, meaning that only devices on that network can see or discover other devices on that same network. Home networks are a good example of a private network. 
    • Public network: Public networks are non-discoverable networks. A non-discoverable network is a network where your device cannot be discovered by other devices on your network. A coffee shop or a library would be a good example of a public network. You do not want other individuals to be able to discover your device

To check that the Windows Firewall is enable, click on Domain network:

![image](https://github.com/shadowknight23/Windows-Defender/assets/148028174/b2700f5c-5f35-4ce4-8a17-b3158c626fd0)
![image](https://github.com/shadowknight23/Windows-Defender/assets/148028174/e54baff5-0545-4c47-ae09-2dcdf4a05d6d)

I will also click on the checkbox under Incoming Traffic. This will block incoming domain network traffic even if is allowed into the network:

![image](https://github.com/shadowknight23/Windows-Defender/assets/148028174/2da10aae-a5ad-4016-af18-aa204a2dac83)

Now to go over the Private network settings:

![image](https://github.com/shadowknight23/Windows-Defender/assets/148028174/67f83cae-6ec5-4bd6-b131-beb3b49da802)

Now to do the exact same thing as I did in the Domain network settings for the Private and Public network:

![image](https://github.com/shadowknight23/Windows-Defender/assets/148028174/57bdc688-c237-4129-9285-21b60b0a71b8)
![image](https://github.com/shadowknight23/Windows-Defender/assets/148028174/1bf6ba48-96e0-460e-90bf-4f91d63742da)

You can also allow apps through the firewall as well. For this lab, I will use Firefox as the app of choice. To do this, click on Allow an app through firewall:

![image](https://github.com/shadowknight23/Windows-Defender/assets/148028174/450aacef-874a-46f9-8270-57af35ddebac)

![image](https://github.com/shadowknight23/Windows-Defender/assets/148028174/1b68b428-689f-4625-aa7c-39f647f2d0de)

To allow you to change the settings, click on Change settings. In some cases, you won’t need to click on it if you are already an administrator.
This is what you should see:

![image](https://github.com/shadowknight23/Windows-Defender/assets/148028174/86b1d9c3-1b82-4255-ac5a-0c29fffb341f)

Firefox is allowed to communicate through the firewall on a private connection, but not a public one. Click on the checkbox for Public and then OK to apply the change:

![image](https://github.com/shadowknight23/Windows-Defender/assets/148028174/3aafda8a-22ab-49be-b92d-16e6bb11fe08)

Here, you can configure firewall rules for the firewall on the device side of Windows. To get to this part, click on Advanced settings:

![image](https://github.com/shadowknight23/Windows-Defender/assets/148028174/eebbe5a6-a708-40a4-b2dc-e2ef72fc505d)

These are some features on the Advanced settings:

    • Inbound rules: Inbound rules determine what traffic is allowed to the computer. 
    • Outbound rules: Outbound rules determine what traffic is allowed to leave the computer. 

![image](https://github.com/shadowknight23/Windows-Defender/assets/148028174/67b4daf6-c1e0-4e76-98d0-3f4eb1ebd064)

As seen above, there are a lot of inbound rules for various apps and agents on the device. Anything without a green tick means that the rule is not allowed.

By clicking on an inbound rule, you can check the properties of the rule:

![image](https://github.com/shadowknight23/Windows-Defender/assets/148028174/8d8221aa-a15a-45d6-9f28-e589fc339d4a)

By clicking on the Advanced tab, you can view which profiles to enable for the inbound rule:

![image](https://github.com/shadowknight23/Windows-Defender/assets/148028174/b611e3c6-5218-4f48-ad68-51b14b115552)

To modify which profile the rule can use, tick or un-tick the profile, click on Apply and/or click on OK to apply the changes. In this case, I will disable the Public profile for the HP Smart service on the device:

![image](https://github.com/shadowknight23/Windows-Defender/assets/148028174/051eaf64-de90-4db6-ba7d-ab33790ff363)

