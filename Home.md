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
             -Check first to make sure that test.php.vuln is not down. If it is up and you are unable to open browser then follow these steps
             - If it is down then enter one the other options from above into the target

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

### Troubleshooting: Manual Browser Proxy Configuration (If "Launch Browser" Fails)

When using OWASP ZAP (especially the cross-platform launcher), the automated **Launch Browser** feature may throw a `The provided browser was not found` error due to missing or mismatched Selenium WebDrivers[cite: 1, 4]. 

You can bypass the automated launcher entirely by routing an independent browser session through ZAP's local proxy[cite: 1, 5].

---

#### 1. Verify ZAP Proxy Listener
Ensure ZAP is actively listening for incoming traffic:
* Navigate to **Tools** > **Options** > **Network** > **Local Servers/Proxies**.
* Confirm the listener address is set to `localhost` (or `127.0.0.1`) on port `8080`[cite: 5].

---

#### 2. Install the ZAP Root CA Certificate
To inspect HTTPS/TLS traffic without browser security warnings (`NET::ERR_CERT_AUTHORITY_INVALID`)[cite: 6]:
1. In ZAP, navigate to **Tools** > **Options** > **Network** > **Server Certificates**.
2. Under **Root CA Certificate**, click **Save...** and export the certificate (e.g., `zap_root_ca.cer`).
3. Press `Win + R`, enter `certmgr.msc`, and press **Enter** to open the Windows Certificate Manager.
4. Expand **Trusted Root Certification Authorities** > right-click **Certificates** > select **All Tasks** > **Import...**.
5. Browse to your exported `.cer` file, finish the wizard to place it in the *Trusted Root Certification Authorities* store, and accept the security prompt.

---

#### 3. Route Browser Traffic Through ZAP
Instead of altering system-wide network settings, launch an isolated browser session configured strictly for ZAP traffic:

* Open the **Run** dialog (`Win + R`) and execute:
  ```cmd
  "C:\Program Files\Google\Chrome\Application\chrome.exe" --proxy-server="[http://127.0.0.1:8080](http://127.0.0.1:8080)" --user-data-dir="%TEMP%\zap-chrome"


4. Confirm Manual InterceptionDismiss any automated browser launch errors inside ZAP.   Navigate to your target application (e.g., http://testphp.vulnweb.com) directly inside the proxy-configured browser window.   Return to ZAP to verify that target HTTP/HTTPS traffic is populating in the Sites tree and History tab with 200 OK status codes.   Proceed with manual exploration, spidering, or active scanning directly from the ZAP interface.   


Once you hace completed above you will see the hud menu.

<img width="2241" height="1325" alt="image" src="https://github.com/user-attachments/assets/99f47672-a38a-4683-8618-9d7b5dd8ee5d" />


Go through the site and click on links enter information if possible

You will begin a manual scan by following these steps

 Select the site in the left toolbar --> right click --> Attack --> Active Scan --> Start Scan (Make no changes)

<img width="1121" height="1305" alt="image" src="https://github.com/user-attachments/assets/e1372639-f979-4347-94ce-4e6a4e12b1d8" />


Once the Active Scan is complete, ZAP displays all identified vulnerabilities in the Alerts tab. This
section allows you to assess ZAP's findings, categorize risks, and prepare your report.
1. Understanding the Alerts
The Alerts panel groups findings by severity:
● High – Critical issues that allow full compromise
● Medium – Common web weaknesses
● Low – Minor configuration weaknesses
● Informational – Helpful insights, not exploitable alone
Each alert includes details such as:
● URL
● Risk Level
● Parameter
● Attack / Evidence
● Description & Solution


<img width="1147" height="1469" alt="image" src="https://github.com/user-attachments/assets/e7cf8af2-2cbb-4a85-83b6-3f799595b014" />


<img width="2275" height="1415" alt="image" src="https://github.com/user-attachments/assets/eb654e2f-8645-45ac-93a0-d9de47835fa5" />


I generated as a hub report and took the information there and formatted it into a table like the one beloww

| Severity | Vulnerability | Number of Alerts | Notes / Analyst Interpretation |
| :--- | :--- | :---: | :--- |
| 🟠 **Medium** | **Absence of Anti-CSRF Tokens** | 2 | Anti-CSRF tokens were missing on HTML submission forms (`/feedback.jsp` and `/login.jsp`), leaving state-changing requests vulnerable to Cross-Site Request Forgery (CSRF).[cite: 3] |
| 🟠 **Medium** | **Content Security Policy (CSP) Header Not Set** | Systemic | The server does not define a `Content-Security-Policy` HTTP header across tested endpoints, reducing baseline browser defense against XSS and data injection attacks.[cite: 3] |
| 🟠 **Medium** | **Missing Anti-clickjacking Header** | Systemic | Neither `X-Frame-Options` nor a CSP `frame-ancestors` directive is configured, leaving pages susceptible to UI redressing and clickjacking within framing contexts.[cite: 3] |
| 🟠 **Medium** | **Secure Pages Include Mixed Content (Including Scripts)** | 1 | HTTPS pages load active script resources over insecure HTTP (`http://demo-analytics.testfire.net/urchin.js`), which exposes users to man-in-the-middle script tampering.[cite: 3] |
| 🟠 **Medium** | **Sub Resource Integrity Attribute Missing** | 1 | Script elements fetched from external domains lack `integrity` attributes, preventing verification that third-party code has not been altered or compromised.[cite: 3] |
| 🟡 **Low** | **Cross-Domain JavaScript Source File Inclusion** | 1 | External script source inclusion was detected from a third-party domain without pinned origin controls.[cite: 3] |
| 🟡 **Low** | **HTTPS Content Available via HTTP** | 1 | Protected resources served over HTTPS remain accessible through unencrypted HTTP without an automatic forced redirect.[cite: 3] |
| 🟡 **Low** | **Secure Pages Include Mixed Content** | 1 | Passive content (such as embedded objects/Flash cab files) is loaded over plain HTTP inside HTTPS sessions.[cite: 3] |
| 🟡 **Low** | **Server Leaks Version Information via "Server" Header** | Systemic | The `Server` response header discloses detailed web container banner information (`Apache-Coyote/1.1`), simplifying reconnaissance for targeted version exploits.[cite: 3] |
| 🟡 **Low** | **Strict-Transport-Security Header Not Set** | Systemic | The application fails to serve `Strict-Transport-Security` (HSTS) headers, allowing potential downgrade attacks on user connections.[cite: 3] |
| 🟡 **Low** | **X-Content-Type-Options Header Missing** | Systemic | Missing `X-Content-Type-Options: nosniff` header permits legacy MIME-sniffing behavior that can cause browsers to misinterpret response content types.[cite: 3] |
| 🔵 **Informational** | **Information Disclosure - Suspicious Comments** | 1 | HTML source comments exposed internal administration contact details and phone numbers within `/login.jsp`.[cite: 3] |
| 🔵 **Informational** | **Modern Web Application** | 1 | Navigation structures utilize non-traditional anchor references, characteristic of single-page or dynamic JavaScript frontends.[cite: 3] |
| 🔵 **Informational** | **Re-examine Cache-control Directives** | Systemic | Cache-control directives are missing or permissive on dynamic pages, risking local or proxy caching of sensitive session data.[cite: 3] |

