# Intro

This milestone will focus on VCenter AD Integration, PowerCLI and Linked Clones.

## General Steps

* General Steps:
  * Set up AD Certificate Authority via Powershell
    * 
  * Make sure you have “-adm” account in AD
  * Create “accounts” OU structure
  * Create vcenterldap service account
  * Create vcenter-admin AD group (add your -adm useer)
  * Join vcenter to Domain
  * Copy AD cert to xubuntu-wan
    * Add new SSO Provider on vcenter (Active Directory over LDAP)
    * Need the proper “DNs” for users and groups OU’s in AD
Add your vcenter-admin account to SSO Users and Groups - Administrators in vcenter


