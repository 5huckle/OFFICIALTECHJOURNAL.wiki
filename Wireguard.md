# Intro

For this first lab,  plan to research Wireguard VPN and install it on peer systems. MThe goal is to secure and hide both ssh and http session traffic between between EC2 and a LAN host. This lab will illustrate how wireguard can be used to secure traffic across an untrusted network. 

## Part One: AWS Ubuntu Peer

Download your private key from [AWS Lab](https://github.com/5huckle/OFFICIALTECHJOURNAL/wiki/AWS-Lab)

> chmod 400 privatekey.txt # Yes it can be a .txt file

![image](https://user-images.githubusercontent.com/71235453/228705069-1f8d5f16-7eb8-41b5-b0d9-b3b0fb3a298d.png)


***

Access the AWS Academy Learner Lab Console 

Launch a Ubuntu 22.04 Free-Tier Instance

![image](https://user-images.githubusercontent.com/71235453/228709130-fb6da480-bb88-4e78-bb3e-cde4f831d0e1.png)

Create a new instance with the default parameters

Record the Parameters:
* security group: launch-wizard-1
* vpc: vpc-0e6c4199ed8dbdbe2
* subnet: [subnet-053df813ec9eaeaff](https://us-east-1.console.aws.amazon.com/vpc/home?region=us-east-1#subnets:subnetId=subnet-053df813ec9eaeaff)
* ipv4 DNS: ec2-3-83-89-84.compute-1.amazonaws.com

![image](https://user-images.githubusercontent.com/71235453/228713525-d2dbf72d-8652-496b-8aae-4182caaaa1ca.png)

I changed the name of the file from notakey.pem to nothing.txt as the previous name was giving me errors. 

***

## Part Two: Wireguard VPN Installation and Configuration

Install wireguard on **both** aws ubuntu-peer and xubunutu-lan

> sudo apt-get update
> sudo apt-get install wireguard

I used (this)[https://www.digitalocean.com/community/tutorials/how-to-set-up-wireguard-on-ubuntu-20-04] guide to set up wireguard on ubuntu and AWS

Tips:
* Do as sudo user
* Create everything in /etc/wireguard for convenience 

On AWS Ubuntu
* Add wg0 interface using ip link with type “wireguard”
* Set the wg0 ip address to 10.0.101.1/24 (ip addr command)
* Use “wg set” to specify the private key file
* Use “wg set” to specify the listening port as 51900
* “Ip link” can be used to bring up wg0 

On Xubuntu-LAN
* Almost identical config except set ip to 10.0.101.2/24

```
sudo -i
cd /etc/wireguard
wg genkey | tee private.key
sudo chmod go= private.key
sudo cat private.key | wg pubkey | tee public.key
```

```
ip link add dev wg0 type wireguard
ip address add dev wg0 10.0.101.1/24
wg set wg0 private-key private.key
wg set wg0 listen-port 51900
ip link set wg0 up
wg
ip a
```


