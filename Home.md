Welcome to the Web-Application-Scanning-with-OWASP-ZAP wiki!

Objective

 The objective of this project is to present how I have taken real-world appications such as OWASP ZAP and other AppSec tools. Which will show how DAST, SQL injection and XSS are discovered.

Required Tools

- OWASP ZAP 
   Download: https://www.zaproxy.org/download/


** IF SMARTAPP ON WINDOWS IS NOT ALLOWING YOU RUN THE .EXE FILE PLEASE FOLLOW THESE STEPS

RIGHT CLICK THE .EXE FILE AND SELECT ALLOW
IF THAT DOES NOT WORK YOU WILL OPEN ADMIN POWERSHELL AND TYPE IN THE FOLLOWING

-Unblock-File -Path "Paste file path here"

-If it is still not able to run due to smart app then we will use the winget cmd

    winget install --id=ZAP.ZAP -e

Follow the prompts by typing Y

If you are still getting errors like I did

<img width="1317" height="730" alt="image" src="https://github.com/user-attachments/assets/04fc0426-2729-4394-8510-c7451cca03f0" />

That means that the smart app is intverning in the install because the .exe is unsigned.

Download the cross platform package from https://www.zaproxy.org/download/

Extract the file that you downloaded and run

<img width="1323" height="655" alt="image" src="https://github.com/user-attachments/assets/332c0829-50ba-4900-a682-6ad957fe8e85" />

**

You will also need a sandbox vulerable site (Choose one)
         -testphp.vulnweb.com (Acunetix test site)
         -juice-shop.herokuapp.com (OWASP Juice Shop)
         -demo.testfire.net (Security Test /site)


*** NOTE: DO NOT ATTEMPT TO SCAN REAL WEBSITE OR COMPANY SYSTEMS UNLESS YOU ARE APPROVED TO DO SO.

INSTRUCTIONS

1. Open Zap and configure it so that it works with your browser

<img width="1493" height="788" alt="image" src="https://github.com/user-attachments/assets/8bc55d42-c53f-4b75-b9de-a508d2290db8" />

2. For this example I will be using testphp.vulnweb.com
     - Enable HUD and choose which browser you it to open in.

<img width="1518" height="728" alt="image" src="https://github.com/user-attachments/assets/619c43e1-834c-431f-a0a6-0ea03ed75b8a" />


** ISSUE the provided browser was not found

<img width="1176" height="883" alt="image" src="https://github.com/user-attachments/assets/70149618-2a33-4220-8691-0ce518a5a540" />

   - Select tools from the top bar ---> Options ----> Selenium
   - Select Chrome ---> Binary ---> Browse
      - You will need to the file path to your chrome.exe file. 
      - For me it was C:\Program Files\Google\Chrome\Application\chrome.exe


- Once you have it add and restart ZAP

<img width="1180" height="921" alt="image" src="https://github.com/user-attachments/assets/4f8bfaa6-09b3-41ca-a34f-8fc1edbba648" />

I was still getting the no browser found error.

I went to tools --> options --> Server Certs ---> Save

Then Windows + R ---> certmgr.msc ---> Trusted Root Certification Authority (Left hand side) --> right click on the sub folder certificates --> All Tasks --> Import ---> File path of where you saved the certificate

<img width="912" height="835" alt="image" src="https://github.com/user-attachments/assets/11ea54f7-2f7b-48fd-aa71-20c78ae41466" />
