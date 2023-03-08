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

![image](https://user-images.githubusercontent.com/71235453/223760395-db1256dc-feba-47ed-8ca9-2b8918c5408e.png)


