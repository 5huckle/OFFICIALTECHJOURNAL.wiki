# Intro


💡Many systems administrator's only experience with SELinux involves the quickest way to disable it.  This lab will highlight some of the major features of SELinux.  Even though many of you have been victimized by SELinux in the past, disabling SELinux is not encouraged unless there is compelling reason.Note, this lab makes use of the "old school" raw audit log to debug SELinux.  You may use the techniques shown in the video (journalctl) if you'd like.

***

## Pre Requisites

* Ensure that httpd is running on one of your rocky servers (web01/02)
* Ensure that server has access to the Internet for updates etc.
* Create a custom index page with your name and SEC-440 lab info
* NOTE: you will need to use SSH later in lab and web01 and/or web02 may have google 2fa auth configured.  May need to disable temporarily (see /etc/pam.d/sshd and comment out line)

***

## SELinux

First, lets install packages

```
sudo yum install policycoreutils policycoreutils-python-utils selinux-policy selinux-policy-targeted libselinux-utils setroubleshoot-server setools setools-console mcstrans
```

Add the following users to your Rocky VM:
* regularuser
* switcheduser
* guestuser
* restrictedduser

***

augmenting ls -l with a Z shows selinux information.
sos.conf has a 
* selinux user of system_u
* a role of object_r and 
* a type of etc_t.  
* The remaining :s0 has to do with security levels when implementing a multi level secure system (MLS) which is beyond the scope of this lab.

home directories have a selinux 
* user of unconfined_u, 
* a role of object_r and
* a type of user_home_dir_t.

***
## Process Contexts

Process contexts are a bit different. 
* user and role SELinux attributes are the same.  
* httpd_t and ftpd_t are considered process domains and not types.  

Try ps -efZ to show the process contexts.

***

## Deliverables

### Deliverable 1

![image](https://user-images.githubusercontent.com/71235453/235723781-b7766b63-9758-4de4-9a4f-68991487c084.png)

