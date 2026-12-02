# SOC/L1 - 5.6. Snapped Phish-ing Line

As a member of the IT department at SwiftSpend Financial, you are responsible for assisting employees with technical concerns. What initially appeared to be a routine day quickly escalated when multiple employees across different departments reported receiving a suspicious email. Several users noted unusual characteristics in the message, and unfortunately, some had already submitted their credentials and were no longer able to access their accounts. With the potential for a wider compromise, the incident has been escalated for investigation. Your task is to analyze the available evidence, determine the scope of the attack, and uncover how the adversary operated.

Once the environment has loaded in the split-screen view, navigate to the desktop and open the `phish-emails` folder to begin your investigation. 

**Answer the questions below**

> Begin reviewing the emails in the phish-emails folder on your desktop. Which individual received the email regarding a Quote for Services Rendered? William McClean
> 

![image.png](SOC%20L1%20-%205%206%20Snapped%20Phish-ing%20Line/image.png)

> What email address was used by the adversary to send the phishing emails?
> 

Accounts.Payable@groupmarketingonline.icu

> Investigate the attachment in the email addressed to Zoe Duncan. What is the root domain of the redirection URL found within the file?
> 

[kennaroads.buzz](http://kennaroads.buzz) (Examined the email headers and source information.)

> Open the attachment in your VM web browser. Which company is the login page impersonating?
> 

Microsoft

![image.png](SOC%20L1%20-%205%206%20Snapped%20Phish-ing%20Line/image%201.png)

> Let’s check if the attacker left any files exposed on the same website. Navigate to the /data directory. What is the name of the archive file?
> 

Update365.zip

![image.png](SOC%20L1%20-%205%206%20Snapped%20Phish-ing%20Line/image%202.png)

> Download the phishing kit archive to your virtual environment. Using the sha256sum command, what is the SHA256 hash of the file?
> 

ba3c15267393419eb08c7b2652b8b6b39b406ef300ae8a18fee4d16b19ac9686

```jsx
damianhall@ip-10-112-153-97:~$ sha256sum Downloads/Update365.zip
ba3c15267393419eb08c7b2652b8b6b39b406ef300ae8a18fee4d16b19ac9686  Downloads/Update365.zip
```

> Investigate the file hash from the previous question using VirusTotal (opens in new tab). Aside from phishing, what other threat category is assigned to the ZIP archive? Trojan
> 

![image.png](SOC%20L1%20-%205%206%20Snapped%20Phish-ing%20Line/image%203.png)

> Review the VirusTotal Details page for the phishing kit. How many files are contained within the archive? 49
> 

![image.png](SOC%20L1%20-%205%206%20Snapped%20Phish-ing%20Line/image%204.png)

> Let’s see if the attacker has exposed any captured credentials. Navigate to the /data/Update365/ directory and investigate the log file. What is the email address of the user who submitted their credentials more than once?
> 

michael.ascot@swiftspend.finance

![image.png](SOC%20L1%20-%205%206%20Snapped%20Phish-ing%20Line/image%205.png)

> Extract the phishing kit archive and locate the submit.php file. What email address is used by the adversary to collect compromised credentials?
> 

[m3npat@yandex.com](mailto:m3npat@yandex.com)

![image.png](SOC%20L1%20-%205%206%20Snapped%20Phish-ing%20Line/image%206.png)

> Return to the phishing URL and locate the flag.txt file.Using CyberChef (opens in new tab) to decode the flag, what is the secret value?
> 

THM{pL4y_w1Th_tH3_URL} 

![image.png](SOC%20L1%20-%205%206%20Snapped%20Phish-ing%20Line/image%207.png)