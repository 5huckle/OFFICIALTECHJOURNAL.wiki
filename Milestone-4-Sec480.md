# Intro

This milestone will focus on VCenter AD Integration, PowerCLI and Linked Clones.

## General Steps

* General Steps:
  * Set up AD Certificate Authority via Powershell
  * Make sure you have “-adm” account in AD
    * check using: Get-ADUser -Filter 'Name -like "*jibreel*"'. Use the -adm account for your active directory
  * Create “accounts” OU structure
  * Create vcenterldap service account
  * Create vcenter-admin AD group (add your -adm useer)
  * Join vcenter to Domain
  * Copy AD cert to xubuntu-wan
    * Add new SSO Provider on vcenter (Active Directory over LDAP)
    * Need the proper “DNs” for users and groups OU’s in AD
Add your vcenter-admin account to SSO Users and Groups - Administrators in vcenter

### Setting up AD CA via Powershell

Use the following commands to install AD CA via Powershell:

Install-WindowsFeature ADCS-Cert-Authority -IncludeManagementTools

Install-AdcsCertificationAuthority -CAType EnterpriseRootCa -CryptoProviderName "RSA#Microsoft Software Key Storage Provider" -KeyLength 2048 -HashAlgorithmName SHA256 -ValidityPeriod Years -ValidityPeriodUnits 3 

![image](https://user-images.githubusercontent.com/71235453/223760395-db1256dc-feba-47ed-8ca9-2b8918c5408e.png)

Then you need to navigate you your vCenter via xubuntu-wan internet browser. It will not be accessible via the public internet.

Once you are there, click the three lines in the top left corner to open a drop down menu, click on the Administration tab and navigate down to Single Sign On > Configuration > Active Directory Domain. From there, Click Join Domain and enter the -adm account you identified earlier. 

![image](https://user-images.githubusercontent.com/71235453/223769130-67e75313-e871-45f3-9164-6c1558912162.png)

Then you have to reboot the node:

* On the vSphere Client main page, click Administration > Deployment > System Configuration.
* Under System Configuration, select a node from the list.
* Click Reboot Node.

https://docs.google.com/document/d/1jiWmOxLqRadDjHcPynXX9NxJjbporq95jzarDneUj20/edit

