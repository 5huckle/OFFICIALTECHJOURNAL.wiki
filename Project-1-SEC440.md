# Deliverables
---
## Week 1

* During class on week 1 attempt to get xubuntu-wan, vyos1, web01, and xubuntu-lan routing through vyos and the internet.
* Make sure to grab and commit copies of your vyos configuration as you go
* Build out the structure of you tech journal this week and reflect on week 1
* During week 1 get port forwarding to work and get 2fa installed on web01

## Week 2

* During week 2 get your redundant vrrp working (clients should likely have all three inside router ips listed in DNS) (10.0.5.1,10.0.5.2,10.0.5.3)
* Produce a professional demo that touches all bases
* Commit any changes to your vyos configs to git and reflect on your project

***

# SETUP

## VYOS 1

### Routing and DNS forwarding

For these tasks, I went with my old notes from my [Sec350 Vyos Page](https://github.com/5huckle/OFFICIALTECHJOURNAL/wiki/Vyos). I followed the instructions there, substituting the IP addresses on the page for my own correct IP addresses.

I repeated once more to set up the LAN network.

## WEB01

For web01, I needed to break into the root account using single user boot mode. It was a very simple process actually, I just followed [this guide](https://www.tecmint.com/reset-forgotten-root-password-in-centos-7-rhel-7/)
