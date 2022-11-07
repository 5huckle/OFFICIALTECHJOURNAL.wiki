## 3.1 DNS Enumeration

### Reflection

This lab took me longer than I would like to admit. Not because of difficulty, just because of small issues here and there. Overall, this lab was very useful. One of the most notable things we did in this lab was use nmap to find a DNS server on a target network, which has some insane implications for recon and lateral movement. This lab helped me a lot with bash scripting as I have had to work with a lot of bash lately. I am starting to enjoy it, despite me having already taken SYS-320 and not retaining any information from it. 

### Troubleshooting

I was unable to do nslookup on the specified servers for a long time. nslookup would just be unable to find the DNS server. The issue was I forgot to have wireguard running. Wireguard turns off every time Kali was reset and I reset kali a few times trying to figure out issues

***

## 4.1 Cupcake exploit

### Reflection 

This was one of the first labs where I was able to text actual exploits. I thoroughly enjoyed doing this lab and figuring out what was holding me up. I did not complete this lab on time either, but once I started working I was making decent time. I ran into some issues that I did not foresee like the /etc/passwd being relocated to /etc/passwd-. 

The process of doing research and discovery was really fun. Seeing the information I have worked with previously used in new ways to open new prospects is very exciting to me. 

***

## 5.1 Password Guessing 

### Reflection

This lab was very useful to me. I was able to further my knowledge of hacking, exploits, safe passwords, and the status of my own passwords.

### Troubleshooting

My biggest issue with this lab honestly was trying to use SSH brute force. It took an excessive amount of time and did not even give me the right password. I believe I have the syntax right, but I don't know if my password files are good enough to work. I may have chosen the wrong words for the list initially but I don't know what the right words are so I can't say for sure. 

I managed to fix this issue, the issue was my wordlists as I predicted. After tinkering around with the initial small wordlists, I Was able to mangle the proper words and guess the correct password. 

***

## 8.1 Weevely

### Reflection

This lab gave me a lot of difficulty because I did not complete the prior 7.1, which made the first two deliverables hard. However once I figured out what was going on with deliverables 1 and 2, I was able to breeze through the rest of the assignment relatively easily. The basis behind the webshells and exploitation is really cool. I feel that the struggling is helping me understand where I am going wrong and what is going write, as well as helping me to troubleshoot. 

### Troubleshooting

I wrote this section in the actual lab page this time, I will likely copy and paste it here eventually. 