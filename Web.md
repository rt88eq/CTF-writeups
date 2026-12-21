# THM Easy: Hidden Deep Into My Heart

We are presented with a static webpage and nothing else. (No buttons, login fields etc.) 
Checking /robots.txt, we find: 
![alt text](Images/image-1.png)

Disallow: /cupids_secret_vault/*
* the asterisk (*) tells us that there is likely more directories under /cupids_secret_vault/. 
* the # cupid_arrow_2026!!! seems like a password which might be useful later. 

Visting /cupids_secret_vault/, it is yet another static webpage. Trying /robots.txt, /index.html, /flag.txt are not valid directories here, so it's time to use Gobuster: 
![alt text](Images/image.png)

Notes:
* -w means the path to the wordlist to use 
* -x means the file extensions to append to each word in the wordlist during the scan 

We see a match: /administrator 

Visiting /administrator, we finally land in a login page, which accepts a Username and Password. 
Trying the username 'admin' with the password from robots.txt earlier, logs us into the admin account and obtains the flag. 

