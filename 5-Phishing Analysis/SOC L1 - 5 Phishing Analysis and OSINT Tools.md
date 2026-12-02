# SOC/L1 - 5. Phishing Analysis and OSINT Tools

# **1. Phishing Analysis Fundamentals**

### Task 1 - Introduction

Spam and phishing are the most common social engineering threats, with phishing posing a higher risk by tricking users into revealing sensitive data or installing malware. A single careless action, like clicking a malicious link, can compromise an entire network. Defenders must analyze email content to determine if messages are malicious and use that information to improve security and prevent future attacks.

**A phishing campaign** is a coordinated series of fraudulent messages, usually emails, designed to trick people into revealing sensitive information or installing malware. It often uses fake websites, spoofed senders, and social engineering to make the message look trustworthy.

### Task 2 - The Email Address

where an email is composed of the following elements:

1. Username: User mailbox that identifies the specific recipient’s mailbox on the email server
2. `@` symbol: Separates the username from the domain and tells the system where to route the email
3. Domain name: Specifies the mail server responsible for receiving the message

**Answer the questions below**

> Identify the domain used in the following email address: [hatsalesman@tryhatme.com](mailto:hatsalesman@tryhatme.com). [tryhatme.com](http://tryhatme.com/)
> 

### Task 3 - Email Delivery

Each protocol has a specific role:

- **Simple Mail Transfer Protocol** (SMTP): Sends emails
- **Post Office Protocol** (POP3): Downloads emails to a device
- **Internet Message Access Protocol** (IMAP): Syncs emails across devices

When receiving emails, your email service will use either POP3 or IMAP, depending on how your mailbox is configured. Let's take a look at both of these protocols below:

**POP3**

- Emails are downloaded and stored on a single device
- Sent messages are stored on the single device from which the email was sent
- Emails can only be accessed from the single device to which the emails were sent
- Emails are typically removed from the server after download

**IMAP**

- Emails are stored on the server and can be downloaded to multiple devices
- Sent messages are stored on the server
- Syncs messages across multiple devices
- Emails remain on the server unless explicitly deleted

**An Email's Journey:** An email is sent from a user’s client to their mail server using SMTP. The server queries DNS to find the recipient’s mail server, then delivers the message over the internet. The recipient’s email client connects to their server and retrieves the email using POP3 or syncs it via IMAP.

**Answer the questions below**

> Which protocol is responsible for sending an email from a client to a mail server? SMTP
> 

> Which service is used to look up the recipient domain’s mail server? DNS
> 

> Bob wants to access his email from multiple devices, including his phone and laptop.
Which protocol should he use? IMAP
> 

### **Task 4 - Email Headers**

An email consists of two main parts:

- **Email header**: Contains metadata about the message, such as sender and the servers involved in delivery
- **Email body**: Contains the actual message content, which may be plain text or HTML

**Email Headers:** In your VM, open up the `email1.eml` file in the `Email Samples` folder on your desktop.

1. **From**: The sender's email address
2. **To**: The receiver's email address
3. **Reply to**: Address where replies are sent (not required)
4. **Subject**: The email's subject line
5. **Date**: The time and date that the email was sent

**Viewing the Message Source:**  Viewing the email source displays the full raw message, including all header fields and the email body, which may contain plain text or HTML. 

1. Navigate to the View menu
2. Choose Message Source

**Answer the questions below**

> What is the full subject line of email1.eml? Return-Path
> 

![image.png](SOC%20L1%20-%205%20Phishing%20Analysis%20and%20OSINT%20Tools/image.png)

> View the message source of email1.eml using Thunderbird in your VM. What the IP address listed as the X-Originating-Ip? 43.255.56.161
> 

### **Task 5 - Email Body**

Emails are sent as text only or formatted in HTML. HTML supports elements such as images, links, and styling. Most email clients show you the rendered content. 

**Viewing HTML Source Code:** By viewing the raw source, we can clearly see how these HTML elements are structured behind the scenes, giving us a closer look at links, images, and other embedded content that may not be immediately visible in the rendered view.

**Reconstructing Attachments:** When we inspect the source, we can identify several important headers associated with the attachment:

- **Content-Type** indicates the file type `application/pdf`
- **Content-Disposition** specifies that the file is an attachment and includes its filename
- **Content-Transfer-Encoding** shows that the file is `base64` encoded

**Answer the questions below**

> Open up the email2.txt file to view the source of an attachment. What is the Content-Type of the attachment? application/pdf
> 

![image.png](SOC%20L1%20-%205%20Phishing%20Analysis%20and%20OSINT%20Tools/image%201.png)

> What is the name of the attachment from the previous question? mzmqpalgh.pdf
> 

> Decode the base64 string using either a PDF converter (opens in new tab) or CyberChef (opens in new tab). What is the hidden flag value? THM{BENIGN_PDF_ATTACHMENT}
> 

### Task 6 - Types of Phishing

- [Spam(opens in new tab)](https://www.proofpoint.com/us/threat-reference/spam): Unsolicited bulk emails sent to a large number of recipients. A more malicious form of spam is often called malspam.
- [Phishing(opens in new tab)](https://www.proofpoint.com/us/threat-reference/phishing): Emails that impersonate a trusted entity to trick recipients into revealing sensitive information.
- [Spear Phishing(opens in new tab)](https://www.proofpoint.com/us/threat-reference/spear-phishing): A targeted form of phishing aimed at a specific individual or organization, often using personalized information.
- [Whaling(opens in new tab)](https://www.rapid7.com/fundamentals/whaling-phishing-attacks/): A type of spear phishing that specifically targets high-level executives (CEO, CFO) to obtain sensitive data or financial access.
- [Smishing(opens in new tab)](https://www.proofpoint.com/us/threat-reference/smishing): Phishing attacks conducted via SMS or text messages, targeting users on mobile devices.
- [Vishing(opens in new tab)](https://www.proofpoint.com/us/threat-reference/vishing): Phishing attacks carried out through voice calls, where attackers use social engineering over the phone.

**Anatomy of a Phishing Email**

- **Spoofed From Address**: The sender’s email is spoofed to appear as a trusted entity (`noreply@microsof.com`)
- **Urgent Subject or Message**: The email creates a sense of urgency (“Your account will be locked in 24 hours”)
- **Brand Impersonation**: The email is designed to mimic a legitimate organization (logos or colors matching a real company)
- **Grammar & Spelling Issues**: The message may contain errors, though with AI these are now less common (awkward phrasing or unnatural wording)
- **Generic Content**: The message lacks personalization (“Dear Customer” instead of your name)
- **Hidden or Shortened Links**: Hyperlinks may disguise their true destination (`bit.ly/secure-login`)
- **Malicious Attachments**: Attachments are included and disguised as legitimate files (`invoice.pdf.exe`)

**Safe Analysis:**  [Hyperlinks(opens in new tab)](https://gchq.github.io/CyberChef/#recipe=Defang_URL(true,true,true,'Valid%20domains%20and%20full%20URLs')) and [IP addresses(opens in new tab)](https://gchq.github.io/CyberChef/#recipe=Defang_IP_Addresses()) should be **defanged**. Defanging makes URLs, domains, or email addresses unclickable to prevent accidental clicks that could lead to a security breach. 

- Original URL: `http://www.suspiciousdomain.com`
- Defanged URL: `hxxp[://]www[.]suspiciousdomain[.]com`

**Investigation:** Let's put all of this knowledge to the test and analyze the email titled `email3.eml` within the virtual machine to answer the questions below.

**Answer the questions below**

> Which reputable organization is being spoofed in this phishing attempt? Home Depot
> 

![image.png](SOC%20L1%20-%205%20Phishing%20Analysis%20and%20OSINT%20Tools/image%202.png)

> What is the sender's email address? [support@teckbe.com](mailto:support@teckbe.com)
> 

> Inspect the email message source. What is the defanged (opens in new tab) X-Originating-IP? 103[.]234[.]236[.]83
> 

> Continue analyzing the email message source. Which mail server generated the Authentication-Results header? [atlas102.free.mail.gq1.yahoo.com](http://atlas102.free.mail.gq1.yahoo.com/)
> 

### Task 7 - Conclusion

Examined common phishing techniques and applied your knowledge to analyze real-world examples, identifying attacker intent. 

It’s also important to understand Business Email Compromise (BEC), a type of attack where an adversary gains access to a legitimate internal email account and uses it to trick others into performing unauthorized or fraudulent actions.

Business Email Compromise (BEC) is an attack where an adversary gains access to a legitimate email account and uses that trusted identity to manipulate others into taking unauthorized actions, often involving money or sensitive data. Unlike noisy spam, BEC typically relies on trust and convincing business-like communication to evade suspicion.

# **2. Phishing Emails in Action**

### Task 1 - Introduction

This room focuses on the tactics attackers use to mirror legitimate communications. By analyzing real samples, you will learn to identify the subtle nuances that distinguish a routine notification from a sophisticated credential harvesting attempt. 

### Task 2 - Cancel Your Order

**Phishing Techniques Used**

- **Spoofed email address:** Mimicking a trusted service to gain immediate credibility
- **URL shortening:** Using redirection services to hide the true destination of a link
- **Branded HTML:** Impersonating legitimate corporate imagery to create a sense of authenticity

**First Observations:** Let's first look at the sample email header and take a few notes on our immediate observations.

1. **Attention-grabbing subject line:** The subject line uses a fake transaction to create a sense of urgency, prompting you to react in haste
2. **From address:** This is an immediate red flag as the sender details `service@paypal.com` do not match the actual address `gibberish@sultanbogor.com`
3. **To address:** This is an unusual email recipient address and not a normal Yahoo domain

**Email Body Analysis:** The email is designed to appear as a legitimate email from PayPal. There aren't any attachments associated with this email, and the only interactive element in this email is the `Cancel the order` button. Let's take a closer look.

**Button Investigation:** The `Cancel the order` button leads to the shortened URL. Because the attacker is using a URL shortening service, the final destination is obfuscated, making it impossible to verify the landing page at a glance. 

Great online tools, such as [WhereGoes(opens in new tab)](https://wheregoes.com/), that can be used to investigate shortened URLs without having to actually visit the destination.

**Answer the questions below**

> Who is listed as the Merchant in the email body? Amazing Stuff
> 

![image.png](SOC%20L1%20-%205%20Phishing%20Analysis%20and%20OSINT%20Tools/image%203.png)

### Task 3 - Track Your Package

**Phishing Techniques Used**

- **Spoofed email address:** Mimicking a trusted distribution center to gain immediate credibility
- **Pixel tracking:**  invisible images to notify the sender when the email is opened Embedding
- **Link manipulation:** Masking a malicious destination with a fraudulent tracking number

**First Observations**

1. **Subject line:** The subject line uses a fake tracking number to create a sense of urgency, prompting the recipient to click to see their package status
2. **From address:** This is an immediate red flag, as the display name **Distribution Center** does not match the actual sender address `contact@beginpro.club`
3. **Hyperlink:** The link in the email body matches the subject line, although we do not know where it directs to just yet

**Hyperlink Tracking:** Let's check out the source of the email message to get a closer look at the tracking number hyperlink from above. Here is an image file named `Tracking.png`. These trackers send information back to the spammer's server. There are several reasons spammers embed [tracking pixels(opens in new tab)](https://www.theverge.com/22288190/email-pixel-trackers-how-to-stop-images-automatic-download) (very small images) into their emails, and now we can understand why Yahoo automatically blocked the images in this email. 

**Answer the questions below**

> What root domain does the hyperlink in the above example point to? Be sure to defang the URL. devret[.]xyz
> 

### Task 4 - Download Document Here

In this task, we will analyze a [phishing campaign(opens in new tab)](https://app.any.run/tasks/12dcbc54-be0f-4250-b6c1-94d548816e5c/) that utilizes a multi-stage redirection chain to harvest user credentials. This sample demonstrates how attackers leverage the reputations of professional document-sharing services, such as OneDrive, Adobe, and Microsoft, to create a deceptive path that leads the victim to a fraudulent login portal.

**Phishing Techniques Used**

- **Artificial urgency:** Creating a narrow window for action to create a sense of urgency
- **Brand impersonation:** Layering trusted brands, like Microsoft and Adobe, to build a false sense of security
- **Link redirection:** Using a chain of URLs to hide the final malicious destination from basic email filters
- **Credential harvesting:** Deploying a fake login portal to capture and exfiltrate usernames and passwords

**First Observations**

1. **Send date:** The email was sent on Thursday, July 15th, 2021
2. **Expiration date:** A sense of urgency is introduced in this email. Notice that the link to download the fax document expires on the same day
3. **Download Document Here button:** There is an action to perform. In this case, a button to download the fax

**Download Document Here:** After clicking the `Download Document Here` button, the user is redirected to a landing page that mimics a legitimate OneDrive share. Interacting with the buttons on this page triggers a second redirection to a site impersonating Adobe, though several critical red flags are apparent.  

**Logging In:** In this example, the victim attempts to log in using Outlook. Even if they had entered valid credentials, the result would be the same: a generic error message. This happens because the page isn't actually authenticating the user to their mail service; it's simply a front used to send the credentials directly to the attacker's server.  

**Answer the questions below**

> The attacker deployed a fake portal to capture and exfiltrate user credentials. What is this type of attack called? Credential Harvesting
> 

### Task 5 - Your Account Is on Hold

In this example, we will again examine an email claiming to be from a trusted, household brand that demands immediate action from the recipient. While previous cases may have relied on malicious links, this variant introduces a shady attachment. By masquerading as an official billing notification, the attacker attempts to bypass standard email filters and leverage the victim's sense of urgency.

**Phishing Techniques Used**

- **Spoofed email address:** The sender's display name is set to **Netllx billing** to appear legitimate
- **Sense of urgency:** Using a suspended account notification to pressure the victim into acting quickly
- **Brand impersonation:** Utilizing HTML templates and logos to mimic Netflix billing
- **Poor grammar and typos:** Noticeable misspellings of Netflix
- **Attachments:** Using a file attachment rather than a direct link to hide the malicious URL

**First Observations**

1. **Email subject:** The receiver's ID was suspended and must act quickly
2. **From address:** The display name does not match the user and domain
3. **Brand impersonation:** The email utilizes rendered HTML to impersonate Netflix

**Email Body and Attachment Analysis**

Taking a look at the email body, we can see that the user is informed that there is an issue with their billing information. In order to update their account, they must open the attached PDF file. The attachment contains an embedded link titled `Update Payment Account` which directs to a URL not associated with a legitimate Netflix domain. We will investigate this email in detail in the next room of this module, [Phishing Analysis Tools](https://tryhackme.com/room/phishingemails3tryoe). There are a couple other of points of interest worth noting.

1. The use of an atypical phone number format is a red flag
2. Using a legitimate Netflix help center domain to build a false sense of trust

**Answer the questions below**

> What is the actual sender email address hidden behind the `Netllx billing` display name? z99@musacombi.online
> 

### Task 6 - Your Recent Purchase

In this example, we will analyze a phishing attempt that masquerades as a billing notification from a major service provider. Unlike previous tasks that relied on body text to lure the victim, this sample utilizes a completely blank email body, and relies solely on a suspicious attachment. We will examine how attackers use BCC fields and spoofed domains to hide the true recipient list while leveraging a sense of urgency to trick the user into opening a malicious file. 

**Phishing Techniques Used**

- **Spoofed email address:** The sender's display name is set to **Apple Support**
- **Recipient is BCCed:** The victim is not directly sent the email
- **Urgency:** Relies on the use of **Action Required** and a fake purchase notification
- **Poor grammar and typos:** Noticeable spelling errors within the email header
- **Attachments:** The email contains a [.dot(opens in new tab)](https://www.reviversoft.com/en/file-extensions/dot) file (Microsoft Word Template), which is an unusual format for a receipt

**First Observations**

1. **Email subject:** The recipient is told they must act quickly to resolve an unauthorized purchase, creating a false sense of urgency
2. **From address:** The display name, **Apple Support**, does not match the user and domain. There are also typos in the From and To addresses
3. **Blind Carbon Copy:** The recipient was not directly emailed, instead [Blind Carbon Copied(opens in new tab)](https://services.pitt.edu/TDClient/33/Portal/KB/ArticleDet?ID=2057) (BCC)

**Analyzing the Attachment:** The body of the email is completely blank, which is suspicious on its own. The only content present is an attachment in the form of a `.dot` file, so let’s investigate further. When the user interacts with the large image embedded in the document, they are redirected to a phishing site. Although the URL includes familiar terms like **apps** and **ios** to appear legitimate, its excessive length and complexity are strong indicators of a malicious redirection attempt.

**Answer the questions below**

> What does the acronym BCC stand for? Blind Carbon Copy
> 

> What is the file extension of the attachment? .dot
> 

### Task 7 - Scheduled Shipment

In this example, we analyze a phishing attempt that masquerades as a global shipping notification using spoofed addresses and branded HTML to appear legitimate. We will examine how the attacker funnels the victim toward a malicious Excel attachment designed to execute a hidden payload.

**Phishing Techniques Used**

- **Spoofed email address:** The sender's display name is set to `DHL Express`
- **Brand impersonation:** Utilizing HTML templates and logos to mimic DHL
- **Attachments:** An Excel document that triggers executable code upon opening

**First Observations**

1. **Email subject:** Gives the impression that DHL will be shipping a package
2. **From address:** The display name, **DHL Express**, does not match the user and domain
3. **Brand impersonation:** The HTML in the email body is designed to look like it is sent from DHL

**Email Body and Attachment:** While there isn't much depth to the email body, the meat of this phishing attempt lies in the attached `.xlsx` file. Opening the document reveals several glaring inconsistencies. First, the sender uses a German domain, the invoice is addressed to a city in India, yet the document content itself contains Mandarin. These conflicting geographical markers are classic red flags that should make us question their legitimacy. The document contains a single clickable link designed to move the attack to the next stage.

**The Executable:** When the link within the Excel document is clicked, it attempts to download and execute a malicious payload named `regasms.exe`. As seen in the screenshot, this execution results in a system error. While the error prevents the payload from running in this environment, it indicates the attacker’s intent to execute code directly on the victim’s machine. If successfully executed, the attacker could:

- **Establish Persistence:** Create a backdoor or scheduled task to maintain access after a reboot
- **Exfiltrate Data:** Steal sensitive files, credentials, or browser-stored passwords
- **Deploy Ransomware:** Encrypt the system and demand payment for recovery

**Answer the questions below**

> What is the name of the executable that the Excel attachment attempts to run? egasms.exe
> 

**Task 8 - Conclusion**

In this room, you analyzed a series of phishing attempts and developed the skills needed to distinguish legitimate communications from malicious ones. By examining email headers, body content, links, and attachments, you learned how to identify common red flags such as spoofed senders, suspicious domains, and deceptive social engineering techniques.

# **3. Phishing Analysis Tools**

### Task 1 - Introduction

In this room, you will build on that foundation by learning about the tools that enable deeper analysis, then apply your skills by investigating three real-world phishing cases.

### Task 2 - Identifying Artifacts

When analyzing a suspicious or malicious email, your first goal is to collect key artifacts that can help determine its legitimacy and intent. These artifacts provide the foundation for deeper investigation, such as reputation checks, threat intelligence lookups, and behavioral analysis.

**Header Artifacts:** When you begin your analysis with the email header, you should take note of the following points:

- **Sender email address:** Where did the email originate from?
- **Sender IP address:** What is the source IP, and what does a reverse lookup reveal?
- **Email subject line:** Does it contain urgency or a call to action?
- **Recipient email address:** Who is the intended recipient (To/CC/BCC)?
- **Reply-To email address:** Where are responses being directed?
- **Date and time:** When was the email sent?

**Body Analysis:** Next comes the email body, which has its own set of artifacts to be aware of:

- **URLs and hyperlinks:** Identify all links and expand shortened URLs to reveal their true destination
- **Attachment name(s):** What files are included, and do their names or extensions appear suspicious
- **Attachment hash:** Generate a hash value for threat intelligence lookups

### Task 3 - Email Header Analysis

**Mail Header Analysis:** [Messageheader(opens in new tab)](https://toolbox.googleapps.com/apps/messageheader/analyzeheader), part of the Google Admin Toolbox, helps analyze email headers. By simply pasting the full header into the tool, you can quickly extract key details such as the sender’s IP address, routing path, and potential misconfigurations.

Another great tool, [Message Header Analyzer(opens in new tab)](https://mha.azurewebsites.net/), can perform the same type of analysis. Check it out in the screenshot below.

**IP and URL Reputation Analysis:** [IPinfo(opens in new tab)](https://ipinfo.io/) is a simple and effective tool for gathering information about an IP address. By entering an IP, you can quickly view details such as its geographic location and associated organization. This helps analysts determine whether an IP is potentially malicious.

[URLScan.io(opens in new tab)](https://urlscan.io/) is a tool that enables analysts to safely investigate websites without visiting them directly. By submitting a URL, the service simulates a real user browsing session and records all activity generated by the page. It also captures a screenshot of the site and provides insight into its behavior, helping analysts quickly identify suspicious or potentially malicious content.

Talos [IP & Domain Reputation Center (opens in new tab)](https://talosintelligence.com/reputation_center/)is a threat intelligence tool from Cisco that enables analysts to assess the reputation of IP addresses, domains, and networks. By submitting an indicator, you can quickly assess whether it has been associated with malicious activity and view its classification.

**Answer the questions below**

> According to the Messageheader analysis shown in this task, what is the SPF result for the email?  pass
> 

![image.png](SOC%20L1%20-%205%20Phishing%20Analysis%20and%20OSINT%20Tools/image%204.png)

### Task 4 - Email Body Analysis

**Mail Body Analysis:** Determining the destination of a link within an email can be as easy as right-clicking the link and selecting `Copy link address` (the option's name may vary depending on your browser or email provider). From here, you can safely assess the URL without actually following it to the destination page.

Another effective way to identify URLs in an email is to use a [URL extraction tool(opens in new tab)](https://www.convertcsv.com/url-extractor.htm). These tools let you paste raw email content and automatically parse all embedded links, saving time and reducing the risk of missing hidden or obfuscated URLs. Tools like [CyberChef(opens in new tab)](https://gchq.github.io/CyberChef/#recipe=Extract_URLs(false,false,false)) can also perform this function, making them a versatile option for email analysis.

**Email Attachments:** If the email you are investigating contains an attachment, it may be tempting to download it directly using your email client. However, attachments should only be downloaded in a controlled environment, such as a lab machine or sandbox, to reduce the risk of accidental execution. Once safely obtained, you can use tools like the `sha256sum` command in a Linux environment to generate a hash value for further analysis and reputation checks.

```bash
user@tryhackme$ sha256sum shady_attachment.pdf
025ba9ce4a2118a9ca7b115c8869ff73bc16bad3732ba359cef1e60ad8f961f9 shady_attachment.pdf
```

Once you've obtained the hash value, several sites can safely assist with analyzing the attached file. Let's return to Talos [IP & Domain Reputation Center(opens in new tab)](https://talosintelligence.com/reputation_center/) from the previous task and analyze the hash value from above. In this case, the file is labeled as *Phishing*, *Malicious*, and *Spam*, indicating that this file is likely harmful.

[VirusTotal(opens in new tab)](https://www.virustotal.com/gui/) is a widely used tool that allows analysts to check the reputation of files, URLs, IP addresses, and domains using data from dozens of security vendors. By submitting a file or indicator, you can quickly determine whether it has been flagged as malicious and review detailed detection results. VirusTotal also allows users to upload files and submit URLs for analysis, making it a powerful resource for investigating suspicious artifacts.

**Answer the questions below**

> What command can you use in a Linux environment to obtain the SHA256 hash value of an attachment? sha256sum
> 

### Task 5 - Malware Sandboxes

**ANYRUN:** [ANY.RUN(opens in new tab)](https://app.any.run/) is an interactive malware sandbox that allows analysts to safely execute and observe suspicious files and URLs in real time. Unlike traditional sandboxes, it provides a hands-on experience in which you can interact with the environment, monitor processes, view network activity, and analyze system changes as they happen. This makes it a powerful tool for understanding how malware behaves and identifying key indicators of compromise in a controlled setting.

**Hybrid Analysis:** Similar to the tool above, [Hybrid Analysis(opens in new tab)](https://hybrid-analysis.com/) is a free malware analysis sandbox that allows analysts to upload and examine suspicious files in a controlled environment. It provides detailed insights into file behavior, including system changes, network activity, and indicators of compromise, helping analysts better understand the potential impact of a malicious file.

**JOESandbox:** JOESecurity created the [JOESandbox(opens in new tab)](https://www.joesandbox.com/) for advanced malware analysis. It performs both static and dynamic analysis on suspicious files and URLs. It generates comprehensive reports that highlight behavior, indicators of compromise, and threat classifications.

### Task 6 - Using PhishTool

A powerful platform that streamlines phishing investigations is [PhishTool(opens in new tab)](https://www.phishtool.com/). It is designed for security professionals across multiple disciplines. PhishTool automates much of the manual work involved in analyzing suspicious emails. Whether you are a SOC analyst triaging user-reported messages, a threat intelligence analyst collecting indicators, or a researcher investigating phishing kits, PhishTool brings everything together in one place. By combining threat intelligence, OSINT, email metadata, and automated analysis workflows, PhishTool provides a centralized view of phishing activity, helping you quickly identify malicious intent and extract valuable indicators of compromise.

**Identifying Artifacts:** Upon uploading an email to PhishTool, you are presented with many of the valuable artifacts that we discussed in the second task. On the right-hand side, the tool provides the rendered HTML view, similar to what you'd see in your inbox, the raw HTML, and also the message source. Pretty useful!

**Further Analysis:** By navigating the tabs across the top of PhishTool, you can analyze key components of the email, including authentication results, transmission paths, and any embedded URLs. If the email contains attachments, they can also be reviewed and analyzed directly within the platform, giving you a comprehensive view of the message in one place.

One of PhishTool’s standout features is its integration with VirusTotal, allowing you to view reputation and detection results without leaving the tool. This seamless integration helps speed up investigations by bringing external intelligence directly into your workflow.

**Resolving the Case:** Once your analysis is complete, PhishTool allows you to formally document your findings. As shown below, the email can be marked as malicious, with key artifacts, such as sender addresses, originating IP, and embedded URLs, to be flagged. You can then add investigation notes and click **Resolve**, mirroring the documentation and case closure process used in a real SOC environment.

**Answer the questions below**

> According to the VirusTotal analysis from above, which vendor categorized the URLs as phishing? SafeToOpen
> 

### Task 7 - Your Account Is on Hold

In this scenario, you are a level 1 SOC analyst. As the first line of defense, you have to identify phishing and spam emails reported by end users. In the following tasks, you will step into that role and analyze multiple suspicious emails that have been escalated by coworkers. Your objective is to carefully review each email, extract key indicators, and identify any signs of malicious activity. The findings you uncover will help your team develop detection rules to prevent similar threats from reaching other users in the future. Once the environment has loaded in the split-screen view, navigate to the desktop and open the file `Phish3Case1.eml`. From there, begin your investigation by reviewing the email header and body, and apply the analysis techniques covered throughout this room.

**Note**: The domains, URLs, and IP addresses referenced in this task have hosted real malicious content and may still pose a risk. Do not access or interact with them outside of a controlled lab environment.

![image.png](SOC%20L1%20-%205%20Phishing%20Analysis%20and%20OSINT%20Tools/image%205.png)

**Answer the questions below**

> What reputable brand is this email tailored to impersonate? Netflix
> 

> Based on the email headers, who is the intended recipient of this message? [redacted@yahoo.com](mailto:redacted@yahoo.com)
> 

> In Thunderbird mail use View → Message Source. What is the Received: from IP address? 10.197.37.234
> 

> Check out the Return-Path field in the message source. What would you consider a domain of interest based on this field? etekno.xyz
> 

> Investigate the UPDATE ACCOUNT NOW button. What is the shortened URL? [https://t.co/yuxfZm8KPg?amp=1](https://t.co/yuxfZm8KPg?amp=1)
> 

![image.png](SOC%20L1%20-%205%20Phishing%20Analysis%20and%20OSINT%20Tools/image%206.png)

### Task 8 - Update Payment Details

In this task, you will investigate a malicious attachment using **ANYRUN**. This is a suspected phishing email masquerading as a Netflix payment update notification. Using the [provided sandbox(opens in new tab)](https://app.any.run/tasks/8bfd4c58-ec0d-4371-bfeb-52a334b69f59), review the file’s behavior, network activity, and any indicators of compromise. Pay close attention to how the attachment executes and interacts with the system.

**Note**: The domains, URLs, and IP addresses referenced in this task have hosted real malicious content and may still pose a risk. Do not access or interact with them outside of a controlled lab environment.

![image.png](SOC%20L1%20-%205%20Phishing%20Analysis%20and%20OSINT%20Tools/image%207.png)

**Answer the questions below**

> How does ANYRUN classify this suspected phishing email? Suspicious activity
> 

> What is the name of the PDF attachment? Payment-updateid.pdf
> 

> Investigate the email attachment. What is the SHA256 hash of the PDF file? cc6f1a04b10bcb168aeec8d870b97bd7c20fc161e8310b5bce1af8ed420e2c24
> 

> Check out the ANYRUN text report on the phishing email. Which IP address associated with the process AcroRd32.exe is flagged as malicious? 2.16.107.24
> 

> Continue investigating the text report. Which Windows process is classed as Potentially Bad Traffic? svchost.exe
> 

### Task 9 - Excel Executable

In this task, you will continue your investigation using **ANYRUN**, focusing on a different [sandbox analysis(opens in new tab)](https://app.any.run/tasks/82d8adc9-38a0-4f0e-a160-48a5e09a6e83) of a suspected phishing attachment. Review the execution results to identify notable behaviors, including process activity, network connections, and any indicators of compromise. Use these insights to better understand how the file operates and what makes it malicious.

**Note**: The domains, URLs, and IP addresses referenced in this task have hosted real malicious content and may still pose a risk. Do not access or interact with them outside of a controlled lab environment.

![image.png](SOC%20L1%20-%205%20Phishing%20Analysis%20and%20OSINT%20Tools/image%208.png)

**Answer the questions below**

> How does ANYRUN classify the .xlsx attachment? Malicious activity
> 

> What is the file name of the Excel attachment? CBJ200620039539.xlsx
> 

> Investigate the Excel attachment. What is the SHA256 hash value? 5f94a66e0ce78d17afc2dd27fc17b44b3ffc13ac5f42d3ad6a5dcfb36715f3eb
> 

> Check out the ANYRUN text report. What IP address is associated with the malicious domain [biz9holdings.com](http://biz9holdings.com/)? 204.11.56.48
> 

> Which other domain is classified as malicious? findresults.site
> 

> What vulnerability does this malicious attachment attempt to exploit? CVE-2017-11882
> 

### Task 10 - Conclusion

In this room, you developed a structured approach to phishing analysis by learning what information should be collected during an investigation and how to effectively examine suspicious emails. 

# **4. Phishing Prevention**

### Task 1 - Introduction

Phishing remains one of the most common and effective ways for attackers to gain initial access to target systems. To counter this, defenders can deploy a variety of tools and controls designed to protect users from malicious emails.

### Task 2 - Sender Policy Framework (SPF)

Dmarcian, a platform dedicated to helping organizations protect email domains from phishing, defines the **Sender Policy Framework** ([**SPF**(opens in new tab)](https://dmarcian.com/what-is-spf/)) as follows:

“Sender Policy Framework (SPF) is used to authenticate the sender of an email. With an SPF record in place, Internet Service Providers can verify that a mail server is authorized to send email for a specific domain. An SPF record is a DNS TXT record containing a list of the IP addresses that are allowed to send email on behalf of your domain.”

![A visual workflow diagram for the Sender Policy Framework (SPF) showing an email being sent, the recipient email server looking up the SPF record from the DNS server, and either authenticating it or rejecting it.](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1759814016781.svg)

So, in essence, when an email is sent, the receiving mail server checks the domain's SPF record to verify whether the sending server is authorized to send messages on behalf of that domain. The delivery of the email (intended action) is based on the result of the SPF record verification.

| **Verification Result** | **Intended Action** |
| --- | --- |
| Pass, Neutral, None | Accept (Allow and process the email) |
| SoftFail, PermError | Flag (Mark as suspicious but allow) |
| Fail, TempError | Reject (Immediately discard the email) |

**SPF Records:** Let's take a look at a sample SPF record and break down its format. Further information on SPF Record Syntax can be found [here(opens in new tab)](https://dmarcian.com/spf-syntax-table/).

`v=spf1 ip4:127.0.0.1 include:_spf.google.com -all`

- `v=spf1` Signifies the start of the SPF record
- `ip4:127.0.0.1` Specifies which IP can send mail (IPv4 in this case)
- `include:_spf.google.com` Specifies which domain can send mail
- `all` Non-authorized emails will be rejected

**Tools:** The [**SPF Surveyor(opens in new tab)**](https://dmarcian.com/spf-survey/) tool from dmarcian enables us to gain a visual look at DNS records. It also helps ensure the record uses the correct syntax.

You may notice that no IP addresses are visibly present in the main record, but three domains are listed. In this case, all IP addresses authorized by the domains will be recognized as legitimate senders.

- `_spf.google.com`
- `email.chargebee.com`
- `7168674.spf05.hubspotemail.net`

**Google Admin Toolbox [Messageheader**(opens in new tab)](https://toolbox.googleapps.com/apps/messageheader/) allows you to analyze delivery details using an email's full header. It shows various record results, including SPF. Check out the example below, which shows the SPF record as `softfail with IP Unknown!`. A `SoftFail` means the sending mail server is not listed as an authorized sender, but the receiving server will still accept the email and flag it as suspicious. In this case, the sending IP address could not be verified.

![The results of analyzing a mock email header using Google Admin Toolbox Messageheader in which the SPF record comes back as a softfail.](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1759814814606.svg)

**Answer the questions below**

> Based on TryHackMe's SPF record above, how many domains are authorized to send email on its behalf? 3
> 

> What is the intended action of an email that returns a SoftFail verification result? Flag
> 

### **Task 3 - DomainKeys Identified Mail (DKIM)**

**DomainKeys Identified Mail** ([**DKIM(opens in new tab)**](https://dmarcian.com/what-is-dkim/)) is defined as follows:

“DKIM stands for DomainKeys Identified Mail and is used for the authentication of an email that’s being sent. Like SPF, DKIM is an open standard for email authentication that is used for DMARC alignment. A DKIM record exists in the DNS, but it is more complex than SPF. DKIM’s advantage is that it can survive forwarding, which makes it superior to SPF and a foundation for securing your email.”

![A visual workflow diagram for the DomainKeys Identified Mail (DKIM) showing a private key signing an email message, the email server retrieving the public key from the DNS server, a key match, and delivery to the recipient's inbox.](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1759815078151.svg)

Let's break it down. When an email is sent, the sending mail server uses a private key to add a digital signature to the email. The receiving server retrieves the public key from the domain's DKIM record to verify that the message truly came from the domain. If the signature matches, the email is authentic; otherwise, it may be flagged or rejected.

Here is a sample DKIM record, along with its components.

`v=DKIM1; k=rsa; p=<public_key>`

- `v=DKIM1` Specifies the version of DKIM being used (optional)
- `k=rsa` The key type. The RSA encryption algorithm is standard
- `p=` This is the public key that will be matched to the private key to verify the DKIM signature

Note: *DKIM record formats vary and may include other tags depending on the mail provider or implementation.*

Dmarcian has some great [resources(opens in new tab)](https://dmarcian.com/dkim-selectors/) if you wish to learn further about DKIM. You can also check out their [DKIM Record Checker(opens in new tab)](https://dmarcian.com/dkim-inspector/) and [Validator(opens in new tab)](https://dmarcian.com/dkim-validator/).

**Sample Spam Email Header:** The image below is a snippet of an email header that was marked as spam with a DKIM result of `permerror`, indicating a permanent failure in DKIM verification. This could be the result of an invalid signature, a missing or incorrect DNS record, a forwarding server making a modification, or a misconfiguration in DKIM setup.

![A sample email header showing a dkim=permerror (no key for signature) to indicate that the DKIM check failed.](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1759815967486.svg)

**Answer the questions below**

> Based on the sample header above, what is the reason for the permerror? no key for signature
> 

### Task 4 - Domain-Based Message Authentication, Reporting, and Conformance (DMARC)

**Domain-Based Message Authentication, Reporting, and Conformance** ([**DMARC**(opens in new tab)](https://dmarcian.com/getting-started-with-dmarc/)) is defined as follows:

“DMARC, an open source standard, uses a concept called alignment to tie the result of two other open source standards,  SPF (a published list of servers that are authorized to send email on behalf of a domain) and DKIM (a tamper-evident domain seal associated with a piece of email), to the content of an email.”

This means that DMARC ensures the sender's domain matches the domains verified by SPF and DKIM. If the alignment fails, DMARC instructs the recipient server on how to handle the email based on a policy specified in the record.

**DMARC Records:** Here is a breakdown of a DMARC record and its components.

`v=DMARC1; p=quarantine; rua=mailto:postmaster@website.com`

- `v=DMARC1`: The version of DMARC (required)
- `p=quarantine` The DMARC policy (quarantine = move to the spam folder)
- `rua=mailto:postmaster@website.com` An optional tag. In this case, aggregate reports will be sent to the email specified

**Domain Checker:** Another great [tool(opens in new tab)](https://dmarcian.com/domain-checker/) by dmarcian that inspects DMARC, SPF, and DKIM records to identify any issues. Let's try it out on `microsoft.com`.

In the screenshot below, you can see that `microsoft.com` passed all the checks. Clicking the details will allow you to examine each record and policy more closely. As shown in the record below, all emails that fail the DMARC check will be rejected based on the `p=reject` policy tag.

![The result of running microsoft.com against demarcian's domain checker. Microsoft.com passed the DMARC, DKIM, and SPF checks. The DMARC record details are expanded, showing the DMARC record.](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1759817024989.svg)

**Answer the questions below**

> Which DMARC policy provides the greatest amount of protection by blocking emails that fail the DMARC check? p=reject
> 

### Task 5 - Secure/Multipurpose Internet Mail Extensions (S/MIME)

**Secure/Multipurpose Internet Mail Extensions** ([**S/MIME**(opens in new tab)](https://learn.microsoft.com/en-us/exchange/security-and-compliance/smime-exo/smime-exo)) is a standard protocol for sending digitally signed and encrypted messages. It is based on public key cryptography, where the private key is never shared and the public key can be distributed openly. The two main components and security features of S/MIME are:

**Digital Signature:** The sender signs the message with their private key, the recepient verifies the sender's identity using the sender's public key. This security feature provides:

- **Authentication**: Confirms the sender's identity through their digital certificate
- **Non-repudiation**: Ensures the sender cannot deny sending the message
- **Data Integrity**: Detects any changes to the message after it's signed

**Encryption:** The sender encrypts the message using the recipient's public key, allowing only the recipient to decrypt it with their private key. This security feature provides:

- **Confidentiality**: Keeps the content private and readable only by the intended recipient

**S/MIME Example**

- Bob wishes to securely send the email with S/MIME to Mary
- Bob creates a digital certificate to generate the **Digital Signature**
- Bob "signs" the email message with his private key (**Digital Signature**)
- Bob openly shares his public key with Mary (**Digital Signature**)
- Bob also asks the public key of Mary to encrypt the email (**Encryption**)
- Mary verifies Bob's message with Bob's public key (**Digital Signature**)
- Mary decrypts the received message with her private key (**Encryption**)
- To send a reply email, Mary performs the same procedure from the start
- Both Bob and Mary will now have each other's certificates for future correspondence

Check out the graphic below for a visual representation of how public key cryptography works.

![A visual flow of how encryption in public key cryptography works.](https://cdn-images.tryhackme.com/user-uploads/678ecc92c80aa206339f0f23/room-content/678ecc92c80aa206339f0f23-1766401669103.png)

**Answer the questions below**

> Which S/MIME component ensures that only the intended recipient can read the contents of an email message? Encryption
> 

### Task 6 - Analyzing SMTP Responses

In this task, you will analyze a PCAP file with SMTP traffic. Some familiarity with traffic analysis using [Wireshark](https://tryhackme.com/room/wireshark) will be helpful, as well as knowledge of [SMTP Wireshark filters(opens in new tab)](https://www.wireshark.org/docs/dfref/s/smtp.html) and [status codes(opens in new tab)](https://www.mailersend.com/blog/smtp-codes). Go ahead and deploy the machine attached to this task. It will appear in the split-screen view when it’s ready. Then, open the `traffic.pcap` file on the Desktop to begin your examination.

**Answer the questions below**

> Which Wireshark filter can you use to narrow down your results based on SMTP response codes? smtp.response.code
> 

![image.png](SOC%20L1%20-%205%20Phishing%20Analysis%20and%20OSINT%20Tools/image%209.png)

> How many packets in the capture contain the SMTP response code 220 Service ready? 19
> 

![image.png](SOC%20L1%20-%205%20Phishing%20Analysis%20and%20OSINT%20Tools/image%2010.png)

> One SMTP response indicates that an email was blocked by [spamhaus.org](http://spamhaus.org/). What response code did the server return? 553
> 

![image.png](SOC%20L1%20-%205%20Phishing%20Analysis%20and%20OSINT%20Tools/image%2011.png)

> Based on the packet from the previous question, what is the full Response code: message? Requested action not taken: mailbox name not allowed (553)
> 

> Search for response code 552. How many messages were blocked for presenting potential security issues? 6
> 

![image.png](SOC%20L1%20-%205%20Phishing%20Analysis%20and%20OSINT%20Tools/image%2012.png)

### Task 7 - Inspecting Emails and Attachments

In this task, you'll move beyond SMTP status codes and responses and begin analyzing SMTP traffic using the same traffic capture from the task above. You will utilize the **Internet Message Format** ([**IMF**(opens in new tab)](https://www.wireshark.org/docs/dfref/i/imf.html)) to examine the inner details of emails, such as sender and recipient fields, content type, and attachments.

**Answer the questions below**

> How many SMTP packets are available for analysis? 512
> 

![image.png](SOC%20L1%20-%205%20Phishing%20Analysis%20and%20OSINT%20Tools/image%2013.png)

> What is the name of the attachment in packet 270? document.zip
> 

![image.png](SOC%20L1%20-%205%20Phishing%20Analysis%20and%20OSINT%20Tools/image%2014.png)

> According to the message in packet 270, which Host IP address is not responding, making the message undeliverable? 212.253.25.152
> 

![image.png](SOC%20L1%20-%205%20Phishing%20Analysis%20and%20OSINT%20Tools/image%2015.png)

> By filtering for imf, which email client was used to send the message containing the attachment attachment.scr? Microsoft Outlook Express 6.00.2600.0000
> 

> Which type of encoding is used for this potentially malicious attachment?  base64
> 

### Task 8 - How Organizations Stop Phishing

Now that you've explored how emails are authenticated through mechanisms like SPF, DKIM, and DMARC, and analyzed real SMTP traffic and message contents, let's explore some modern solutions that enhance email security and reduce phishing risks.

**Technical Defenses:** Modern email systems employ various technical controls to help detect and block phishing messages before they reach users.

- [**Email Filtering**(opens in new tab)](https://www.spamhaus.org/resource-hub/ip-domain-reputation/): ****Provides filtering based on IP and domain reputation, allowing for blocking or quarantining of suspicious messages.
- [**Secure Email Gateways**(opens in new tab)](https://www.cloudflare.com/learning/email-security/secure-email-gateway-seg/) (SEGs): Scan messages to detect impersonation attempts, spoofing, and other phishing techniques that other filters might miss.
- [**Link Rewriting**(opens in new tab)](https://learn.microsoft.com/en-us/defender-office-365/safe-links-about): Replaces suspicious or unknown URLs with safe, redirected ones, giving the system time to scan and verify the link.
- [**Sandboxing**(opens in new tab)](https://learn.microsoft.com/en-us/defender-office-365/safe-attachments-about): Isolates and tests suspicious links or attachments in a secure, virtual environment to check for malicious behavior.

**User-Facing Tools & Training:** Even with strong technical defenses in place, some phishing emails will inevitably reach users. Giving users clear visual cues and education is essential.

- **Trust & Warning Indicators**: Modern email platforms display visual cues to help users understand if a message is safe. A banner may read “External Sender,” “Suspicious Link,” or signify that a message is from a trusted organization or sender.
- **Phishing Reporting**: Easy, in-email reporting options that let users quickly report suspicious messages.
- **User Awareness Training**: Train employees on identifying phishing attempts, social engineering tactics, and safe email practices.
- **Phishing Simulation Exercises**: Run controlled phishing campaigns to test and reinforce employee training.
    
    

![A composition of two images signifying user-facing tools to prevent phishing. The left is a KnowBe4 pop-up that occurs when clicking a simulated phishing email link. The second is a mock email displaying warnings for the sender's domain being active for a short period and originating outside the user's organization.](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1760010317952.svg)

**Answer the questions below**

A security team wants to implement a control to detect hidden malware inside email attachments.
They need a way to analyze suspicious files without risking infection on real systems.

> Which protective technique would allow them to observe a file's behavior safely?
> 

Sandboxing

### Task 9 - Conclusion

In this room, you explored how technologies like SPF, DKIM, DMARC, and S/MIME work together to authenticate email and protect users against phishing. You then learned how to interpret SMTP response codes and analyze SMTP traffic to understand how email servers handle messages. Finally, you examined the tools and technologies organizations use to detect and prevent phishing attempts, combined with user-focused awareness and reporting mechanisms.

### **Essential SOC Analyst OSINT Toolkit (Most Used)**

VirusTotal
AbuseIPDB
[URLScan.io](http://urlscan.io/)
Shodan
Whois
IPinfo
Talos Intelligence
AlienVault OTX
MalwareBazaar
URLhaus
ThreatFox
ANY.RUN
Hybrid Analysis
GreyNoise
Censys
[crt.sh](http://crt.sh/)
MXToolbox
CyberChef
MITRE ATT&CK
Google/Microsoft Header Analyzer

**SOC Investigation Flow:**
📧 Phishing Email → Header Analysis → URL Extraction → Domain/IP Reputation → Sandbox Analysis → IOC Enrichment → MITRE ATT&CK Mapping → SIEM Detection Rule Creation.

**Cybersecurity OSINT Tools**

**🌐 IP Address Intelligence & Reputation and Domain, DNS & Infrastructure Intelligence**

VirusTotal —	Analyze files, URLs, IPs, and domains for malware reputation
WhereGoes —	Trace URL redirects and hidden destination links
IPinfo —		Retrieve IP address geolocation and network intelligence
[urlscan.io](http://urlscan.io/) —	Scan and analyze websites for threats and behavior
AbuseIPDB —	Check IP addresses reported for malicious activity
Shodan	 —	Search internet-connected devices and exposed services
[Whois.com](http://whois.com/) —	Find domain ownership and registration information
MalwareBazaar  —  Search and analyze malware samples and hashes
MXToolbox —	Analyze DNS records, email security, and blacklist status
Cisco Talos Intelligence Reputation Center —	Check IP, domain, and file reputation intelligence
Microsoft Header Analyzer —	Analyze email headers and trace message paths
[crt.sh](http://crt.sh/) —  Search SSL certificates and discover subdomains
Google Message Header Analyzer —	Investigate email routing and authentication headers

🦠 **Malware Sandbox Analysis Tools**

ANY.RUN	 —Interactive malware analysis in a controlled environment
Hybrid Analysis —	Automated malware behavior and threat analysis
Joe Sandbox —	Deep malware analysis with behavioral reports
PhishTool —	Analyze phishing emails and malicious indicators

**📧 Email Security & Authentication Analysis**

DMARCian SPF Survey —	Validate SPF records and email sender policies
DMARCian DKIM Inspector	Check  — DKIM signatures and email authentication
Google Message Header Analyzer —	Investigate email headers for phishing analysis

**📧 Email / Phishing Investigation Additions**

PhishGuardian — AI-powered phishing analysis and investigation platform for detecting, analyzing, and responding to email-based threats.
MailTester —	Test email deliverability and authentication
[EmailRep.io](http://emailrep.io/) —	Check email reputation and risk scoring
PhishTank —	Verify known phishing websites

**🕵️ Threat Hunting & IOC Investigation**

MISP —	   Share and manage threat intelligence indicators
OpenCTI	 — Model cyber threats and intelligence relationships
MITRE ATT&CK —	Map attacker behaviors and techniques
MITRE D3FEND —	Map defensive countermeasures against attacks
CyberChef —	Decode, transform, and analyze data artifacts