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