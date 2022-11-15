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

