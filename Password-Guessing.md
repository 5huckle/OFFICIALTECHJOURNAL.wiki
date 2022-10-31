# Password Guessing Lab

## Recon Stage

* nslookup gave us a hostname bios.shire.org

* nmap shows us that port 22/tcp and 80/tcp are open and what they are running, and that port 9090 is closed but exists and it has the service name zeus-admin

* 



## Cewl



## Dirb

### What is dirb?

dirb is a tool used to uncover hidden directories on web pages. 

### Examples

> dirb http://10.0.5.21/ -r

-r turns off recursion

## grep


### Examples

> grep -E '\bS' file.txt > file2.txt

This command looks through file.txt for all words that begin with the letter 'S', case sensitive, and outputs it into file2.txt. '\b' is a regex anchor that looks at the first letter of each word. 'S\b' is how you search for letters at the end of a word


## Hydra

<img width="807" alt="Screen Shot 2022-10-31 at 11 09 06 AM" src="https://user-images.githubusercontent.com/71235453/199041863-7b3cf359-8985-4813-9735-14edbece53c3.png"> 

Getting bilbo.baggins password


<img width="820" alt="Screen Shot 2022-10-31 at 11 30 56 AM" src="https://user-images.githubusercontent.com/71235453/199047882-1ee1bd64-0024-428f-be55-191b4c2bbb8e.png">

Getting samwise.gamgee password


<img width="828" alt="Screen Shot 2022-10-31 at 11 46 56 AM" src="https://user-images.githubusercontent.com/71235453/199060602-c615ed23-f9f5-4a8c-94ef-33b64b8aa4fa.png">

Getting frodo.baggins password


<img width="826" alt="Screen Shot 2022-10-31 at 12 09 47 PM" src="https://user-images.githubusercontent.com/71235453/199060745-8d0ed936-cf0b-40d3-b6e2-f59bd15c2489.png">

Getting peregin.took password

