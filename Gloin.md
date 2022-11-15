## Recon Stage

### Information about target

- IP: 10.0.5.31

>![image](https://user-images.githubusercontent.com/71235453/201802484-b0ef87e3-8688-44e1-a793-85ce970b6d61.png)

- Website: https://10.0.5.31. Uses https instead of https
  - I discovered this using a simple nmap scan of open ports and service info
    - nmap -A -sV -oG openportsgloin.txt --open 10.0.5.31
- Some hidden directories

>
![image](https://user-images.githubusercontent.com/71235453/201803314-01de391e-24ce-48b2-8bfa-85f40f998bb3.png)

- Operating System: Win64? Apache server however it says win64

>![image](https://user-images.githubusercontent.com/71235453/201803501-8724aa4a-26e3-4576-8fff-91f3dfd3ea3d.png)

- A juicy page

>![image](https://user-images.githubusercontent.com/71235453/201805403-dd1d61b5-b94f-4990-a849-59879584739b.png)

### Gaining a foothold

- Attempting to use SQLi on the entrance page gave me access to the login successful page

>![image](https://user-images.githubusercontent.com/71235453/201955594-66f51a25-9ab8-453d-b333-5c0cddefe767.png)
>![image](https://user-images.githubusercontent.com/71235453/201955763-86c05e24-12ea-42c7-93fd-9aaa3df98180.png)

- Hash of password

>![image](https://user-images.githubusercontent.com/71235453/201963563-13388f9b-e7c6-4db8-81dc-4083f9a7fd48.png)

- SSH to login using the credentials

### Traversing the System

Luckily, I did not need to elevate to root. 




 

