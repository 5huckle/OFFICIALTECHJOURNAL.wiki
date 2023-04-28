# Intro

This lab is focused on Windows Admin Center. We will be setting it up and using it to manage systems. 

Domain User: jibreel.diaz

**Pre Reqs**

* AD01
  * Make sure system is on your LAN Network
  * _**Before configuring Networking**_, use sconfig to turn updates to Manual* * Set Timezone to be EST
  * Set the Hostname to be AD01
  * IP is 10.0.5.5/24
    * Note: For this lab in particular, we experienced widespread issues trying to configure the network using sconfig. The solution to this is to use the gui to manually set the IP address instead of doing it from the command line
  * Install AD/DS, providing a domain of yourname.local
     * Use Server Manager
     * 
  * DHCP is a good idea (On your LAN only), you can either integrate that within AD or on one of your linux lan systems
  * Create a named Domain Admin and a named Domain User
* FS01
  * Make sure system is on your LAN Network
  * Before configuring Networking, use sconfig to turn updates to Manual
  * Set Timezone to be EST
  * Set the Hostname to be FS01
  * IP Address is 10.0.5.7
  * Joined to yourname.local
* WKS1
  * Make sure system is on your LAN Network
  * Joined to your domain
  * DHCP is a nice touch but not required
  * Turn on network discovery
    * Control Panel > Network and Internet > Network and Sharing Center > Advanced Sharing Settings

![image](https://user-images.githubusercontent.com/71235453/234447820-e8b84523-7fb0-4140-baa0-d2e3317a9a92.png)


***

## Windows Admin Center

On FS01, open Server Manager. This time, do not close the pop up that appears and instead read it, it should be telling you about Windows Admin Center. The pop up should contain a link that takes you to 'aka.ms/WindowsAdminCenter'. Follow the pages and links to find the download for Windows Admin Center, then download it. Once it is downloaded, run the program and run through the setup wizard selecting all the defaults. When it is done, it will give you a link to your new Admin Center page.

You will be prompted to log in. You can use any credentials that you can use to log in to FS01. Then, just let the page sit for a minute or two while it installs updates, it will then tell you it has to restart. 

![image](https://user-images.githubusercontent.com/71235453/234443614-444b2c85-890a-47ee-afb4-179078ba01f7.png)

Now we can start using Windows Admin Center!

### Adding Functionality

Go to Settings > Extensions and look up Active Directory and DNS (separately)

![image](https://user-images.githubusercontent.com/71235453/234463219-c143d993-203f-46ef-83b5-76c50df40aa9.png)

After these are done installing, go back to the home screen by clicking on Windows Admin center in the top right corner. Click on AD01, it will bring up a screen called 'Tools' that has a bunch of management control tools on the left hand sidebar. The top one should be Active Directory, it may take a minute to register. Click on Active Directory > Browse > Computers and you will find this

![image](https://user-images.githubusercontent.com/71235453/234465696-ccc80c28-2875-4aee-ac29-24b774fe61c5.png)

![image](https://user-images.githubusercontent.com/71235453/234466573-20f2893e-f1c0-49d8-9366-c93b3f176fb3.png)

***

## Deliverables

Deliverable 1:

Computers and Servers in Windows Admin Center

![image](https://user-images.githubusercontent.com/71235453/234614691-ae1d29d8-8d42-45df-9130-5be9ab8ecf0c.png)

Deliverable 2:

Installing DNS and AD DS on FS01 Windows Admin Center

![image](https://user-images.githubusercontent.com/71235453/234465696-ccc80c28-2875-4aee-ac29-24b774fe61c5.png)

![image](https://user-images.githubusercontent.com/71235453/234466573-20f2893e-f1c0-49d8-9366-c93b3f176fb3.png)

Deliverable 3:

For deliverable 3, I needed to change the logon user from jibreel-adm@jibreel.local to JIBREEL\jibreel-adm. I made the mistake of using / instead of \ which really delayed me in finding the solution. You change your logon user by selecting the check box next to the server you want to change the logon name of, then hit 'Manage As', then type in JIBREEL\jibreel-adm. 

![image](https://user-images.githubusercontent.com/71235453/235050125-dc490871-1433-49ea-aa57-23c81321dc08.png)




