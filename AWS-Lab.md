# Intro

For this prep lab, you will test access to your AWS Academy Console, create and test authentication keys, and spin up a test instance in EC2.

## Step 1: Create a key pair

AWS uses public-key cryptography to secure the login information for your instance. A Linux instance has no password; you use a key pair to log in to your instance securely. You specify the name of the key pair when you launch your instance, then provide the private key when you log in using SSH.

You can create new key pairs using the Amazon EC2 console. Key pairs are associated with regions - make sure that your region (upper right) is set to US-EAST-1)
***
### To create your key pair

1. Navigate to the Amazon EC2 Console from the AWS Console (select EC2 from the Services pane)

2. In the navigation pane, choose Key Pairs > Create key pair.

> ![image](https://user-images.githubusercontent.com/71235453/226648278-c2baa055-0dee-48d6-8a22-d4b8cd8c6b51.png)

> ![image](https://user-images.githubusercontent.com/71235453/226648451-1e3746d3-81db-4711-a4e0-a7247670ca2c.png)

3. For Name, enter a descriptive name for the key pair. Amazon EC2 associates the public key with the name that you specify as the key name. A key name can include up to 255 ASCII characters. It can’t include leading or trailing spaces.

4. For File format, choose the format in which to save the private key. To save the private key in a format that can be used with OpenSSH, choose pem. To save the private key in a format that can be used with PuTTY, choose ppk.

5. Choose Create key pair.

> The private key file is automatically downloaded by your browser. The base file name is the name you specified as the name of your key pair, and the file name extension is determined by the file format you chose.

> Save the private key file in a safe place.

> **Important: This is the only chance for you to save the private key file.**
Please - this is important!  Save your key to somewhere you can access it.  Having a copy on Google Drive is good for the labs (although not in a production setting)
If you will use an SSH client on a macOS or Linux computer to connect to your Linux instance, use the following command to set the permissions of your private key file so that only you can read it.

6. chmod 400 my-key-pair.pem
If you do not set these permissions, then you cannot connect to your instance using this key pair. For more information, see [Error: Unprotected private key file](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/TroubleshootingInstancesConnecting.html#troubleshoot-unprotected-key).

![image](https://user-images.githubusercontent.com/71235453/226653703-e3c42775-5f22-4ce4-8a24-25e7bc5d99e2.png)
