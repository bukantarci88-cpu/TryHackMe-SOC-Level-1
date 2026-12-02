# SOC/L1 - 5.5. The Greenholt Phish

### Task: Message That Doesn’t Add Up

A sales executive at Greenholt PLC has reported a suspicious email received from a known customer. The message raised several red flags: a generic greeting, an unexpected request for a money transfer, and an unsolicited attachment. According to the employee, this behavior does not align with the customer’s usual communication style. Concerned that the email may be malicious, the message has been escalated to the SOC (Security Operations Center) for further investigation. Your goal is to analyze the provided email sample and determine whether it is legitimate or part of a phishing attempt.

**Answer the questions below**

> What is the Transfer Reference Number listed in the email's Subject line? 09674321
> 

> What is the display name of the sender? Mr. James Jackson
> 

> Continue investigating the email headers. What is the sender's email address? [info@mutawamarine.com](mailto:info@mutawamarine.com)
> 

> What email address will receive a reply to this email? [info.mutawamarine@mail.com](mailto:info.mutawamarine@mail.com)
> 

![image.png](SOC%20L1%20-%205%205%20The%20Greenholt%20Phish/image.png)

> Begin analyzing the message source. What is the originating IP address of this email? 192.119.71.157
> 

![image.png](SOC%20L1%20-%205%205%20The%20Greenholt%20Phish/image%201.png)

> Investigate the IP address from the previous question. Who is the owner of the originating IP? HostPapa (Check the IP address owner in [WHOIS.com](http://whois.com/))
> 

![image.png](SOC%20L1%20-%205%205%20The%20Greenholt%20Phish/image%202.png)

> Run an SPF record check on the Return-Path domain identified in the email headers.
What is the full SPF record for this domain? v=spf1 include:spf.protection.outlook.com -all
> 

![image.png](SOC%20L1%20-%205%205%20The%20Greenholt%20Phish/image%203.png)

> Perform a DMARC lookup for the Return-Path domain found in the email headers.
What is the complete DMARC record for this domain? v=DMARC1; p=quarantine; fo=1
> 

![image.png](SOC%20L1%20-%205%205%20The%20Greenholt%20Phish/image%204.png)

> What is the file name of the attachment found in the email? SWT_#09674321____PDF__.CAB
> 

![image.png](SOC%20L1%20-%205%205%20The%20Greenholt%20Phish/image%205.png)

> Download the attachment to your virtual environment. Using the sha256sum command, what is the SHA256 hash of the file?
> 

2e91c533615a9bb8929ac4bb76707b2444597ce063d84a4b33525e25074fff3f

```jsx
ubuntu@tryhackme:~/Desktop$ sha256sum challenge.eml
```

> Investigate the file hash from the previous question using VirusTotal (opens in new tab). What is the attachment's file size in KB (e.g., 122.31 KB)? 400.26 KB
> 

![image.png](SOC%20L1%20-%205%205%20The%20Greenholt%20Phish/image%206.png)

> Continue your research on the file. What is the actual file type of the attachment? RAR
>