# Certificate Authority 

A certificate authority is a trusted server that signs web certificates to pass on that trust to web servers for limited periods of time. CA can be automated (and should be). 

## Configuring a Certificate Authority

### Requirements

* Make sure SSHD is running (we will need it to scp files)
* Update firewall (local and interface based) to always allow port 22 (SSH/SCP)

### Configuration

1. My personal favorite program to use is OpenSSL

sudo yum install openssl (possibly already installed on linux systems)

