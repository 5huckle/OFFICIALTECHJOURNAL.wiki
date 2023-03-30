# Intro

For this first lab,  plan to research Wireguard VPN and install it on peer systems. MThe goal is to secure and hide both ssh and http session traffic between between EC2 and a LAN host. This lab will illustrate how wireguard can be used to secure traffic across an untrusted network. 

## Part One: AWS Ubuntu Peer

Download your private key from [AWS Lab](https://github.com/5huckle/OFFICIALTECHJOURNAL/wiki/AWS-Lab)

Access the AWS Academy Learner Lab Console 

Launch a Ubuntu 22.04 Free-Tier Instance

Create a new instance with the default parameters

* security group: 
* vpc: vpc-0e6c4199ed8dbdbe2
* subnet: 
* ipv4 DNS: 