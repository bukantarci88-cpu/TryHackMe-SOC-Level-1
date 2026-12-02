# SOC/L1 - 8.2. Detecting Web Attack

### Task 1 - Introduction

Web attacks are among the most common ways attackers gain entry into target systems. Public-facing websites and web applications often sit in front of databases and other infrastructure, which are appealing targets for attackers.  

### Task 2 - Client-Side Attacks

**Client-side** attacks rely on abusing weaknesses in user behavior or on the user's device. These attacks often exploit vulnerabilities in browsers or trick the user into performing unsafe actions to gain access to accounts and steal sensitive information. Valuable data can be stored on a user's device, so a successful client-side attack can result in data loss. 

**Common Client-Side Attacks**

- [**Cross-Site Scripting](https://tryhackme.com/room/axss)** (XSS) ****is the [most common(opens in new tab)](https://www.hackerone.com/blog/how-cross-site-scripting-vulnerability-led-account-takeover) client-side attack, in which malicious scripts are run in a trusted website and executed in the user's browser. If your website has a comment box that doesn't filter input, an attacker could post a comment like: `Hello <script>alert('You have been hacked');</script>`. When visitors load the page, the script runs inside their browser, and the pop-up appears. In a real attack, instead of a harmless pop-up, the attacker could steal cookies or session data.
- [**Cross-Site Request Forgery](https://tryhackme.com/room/csrfV2)** (CSRF): The browser is tricked into sending unauthorized requests on behalf of the trusted user.
- **Clickjacking**: Attackers overlay invisible elements on top of legitimate content, making users believe they are interacting with something safe.

**Answer the questions below**

> What class of attacks relies on exploiting the user's behavior or device? Client-Side
> 

> What is the most common client-side attack? XSS
> 

 

### Task 3 - Server-Side Attacks

Server-side attacks exploit backend systems and code flaws—such as poorly secured user input forms—to directly breach databases, steal sensitive data, and compromise web application servers.

**Catching Server-Side Attacks:** Defenders can catch server-side attacks by tracking the digital evidence left behind in server logs and network traffic.

**Common Server-Side Attacks**

- [**Brute-force**](https://tryhackme.com/room/passwordattacks) attacks occur when an attacker repeatedly attempts different usernames or passwords in an attempt to gain unauthorized access to an account. Automated tools are often used to send these requests quickly, allowing attackers to go through large lists of credentials and common passwords.
- [**SQL Injection**](https://tryhackme.com/room/sqlinjectionlm) (SQLi) relies on attacking the database that sits behind a website and occurs when applications build queries through string concatenation instead of using parameterized queries, allowing attackers to alter the intended SQL command and access or manipulate data.
- [**Command Injection**](https://tryhackme.com/room/oscommandinjection) is a [common attack(opens in new tab)](https://krishnag.ceo/blog/the-2024-cwe-top-25-understanding-and-mitigating-cwe-78-os-command-injection/) that occurs when a website takes user input and passes it to the system without checking it. Attackers can sneak in commands, making the server run them with the same permissions as the application.

**Answer the questions below**

> What class of attacks relies on exploiting vulnerabilities within web servers? Server-Side
> 

> Which server-side attack lets attackers abuse forms to dump database contents? SQLi
> 

### Task 4 - Log-Based Detection

**Access Log Format**:

| **Log Field** | **Example Indicator** |
| --- | --- |
| 1. Client IP Address | A known malicious or outside of the expected geo range |
| 2. Timestamp and Requested Page | Requests made at unusual hours or repeated in a short period of time |
| 3. Status Code | Repeated `404` responses indicating a page could not be found |
| 4. Response Size | Significantly smaller or larger than normal response sizes |
| 5. Referrer | Referring pages that don't fit normal site navigation |
| 6. User-Agent | Outdated browser versions or common attack tools (e.g. `sqlmap`, `wpscan`) |

![A sample access log showing the different fields logged by a web server.](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1755581520615.svg)

**Attacks in Logs**

1. The attacker tests for potential directories and forms to exploit with a directory fuzz. The `200` response codes signify valid finds for the attacker.
2. Next, the attacker exploits the `login.php` form found with a brute-force attack. Note the repeated `POST` requests in quick succession. The last `POST` request has a different response code, `302 Found`, which, in this case, signifies a successful login attempt. The page then redirects to the user's account page at `/account`.
3. Once the attacker gains access to the account, they attempt two SQLi payloads, `' OR '1'='1` and `1' OR 'a'='a`, on the `/search` form. If the application builds SQL queries dynamically instead of using parameterised queries, the attacker could dump the database.

![A sample access log showing an attack chain beginning with directory fuzzing, brute force, and SQL injection.](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1755573006862.svg)

**Log Limitations**

`10.10.10.100 [12/Aug/2025:14:32:10] "POST /login HTTP/1.1" 200 532 "/home.html" "Mozilla/5.0"`

The above sample log shows the request method, the requested page, and the status code, but not the actual credentials or payload that was submitted in the request. Importantly, access logs do not record the actual `POST` body data, such as submitted credentials, so investigators can only see that the request occurred. `GET` requests may log full paths and query strings, but some log formats won't include them at all. It depends entirely on the server software being used and the logging configuration.

**Investigation:** TryBankMe, a small online banking platform, has suffered a breach. Attackers broke in and leaked sensitive customer data on a darknet forum. Management believes the intrusion began through the company’s public website, and it’s up to you to uncover exactly how it happened. Begin by opening up the `access.log` file on the desktop.

**Answer the questions below**

> What is the attacker's User-Agent while performing the directory fuzz? FFUF v2.1.0
> 

open access logs with vim . agent is FFUF

> What is the name of the page on which the attacker performs a brute-force attack? /login.php
> 

![image.png](SOC%20L1%20-%208%202%20Detecting%20Web%20Attack/image.png)

> What is the complete, decoded (opens in new tab) SQLi payload the attacker uses on the /changeusername.php form? %' OR '1'='1
> 

%25%27+OR+%271%27%3D%271

![image.png](SOC%20L1%20-%208%202%20Detecting%20Web%20Attack/image%201.png)

User-Agent: A header sent in HTTP requests that tells the web server what software, operating system, or tool is accessing the page. It could be human , bot, script, tool. 	"FFUF v2.1.0"	Identifies the tool making the request: ffuf (Fuzz Faster U Fool), a popular open-source web fuzzing tool.

### Task 5 - Network-Based Detection

**Network traffic analysis** allows analysts to examine the raw data exchanged between a client and a server. By capturing and inspecting packets, analysts can observe attack behavior on a more detailed level, including the underlying transport protocols and the application data itself. Network captures are more verbose than server logs, revealing the data behind every request and response. This can include full HTTP headers, POST bodies, cookies, and uploaded and downloaded files, for example.

**Attacks in Network Traffic:** Recall the sequence of events.

1. Directory fuzz to find valid directories or forms
2. Brute-force attempt with packet 13 being a successful login
3. SQL injection attempts

![Network traffic viewed in Wireshark showing an attack sequence beginning with a directory fuzz, followed by brute force, and SQL injection.](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1757667081561.svg)

![A network packet inspected in Wireshark showing a brute force login attempt to /login.php.](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1757139222895.svg)

 

![A network packet inspected in Wireshark showing a SQL injection attempt to /passreset.](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1757139222765.svg)

**Answer the questions below**

> What password does the attacker successfully identify in the brute-force attack?
> 

astrongpassword123 

Apply **Admin** as a column, identify the password attack, and filter by `http` in Wireshark. Finally, use the filter `http && http.user_agent` and apply it as a column.

http.request.method == POST

![image.png](SOC%20L1%20-%208%202%20Detecting%20Web%20Attack/image%202.png)

http.request.method == POST or http.response

![image.png](SOC%20L1%20-%208%202%20Detecting%20Web%20Attack/image%203.png)

As shown in the image below, a **POST** request with a specific User-Agent successfully logs in. Checking the **Hypertext Transfer Protocol** section reveals both the admin username and password.

![image.png](SOC%20L1%20-%208%202%20Detecting%20Web%20Attack/image%204.png)

> What is the flag the attacker found in the database using SQLi? THM{dumped_the_db}
> 

![image.png](SOC%20L1%20-%208%202%20Detecting%20Web%20Attack/image%205.png)

![image.png](SOC%20L1%20-%208%202%20Detecting%20Web%20Attack/image%206.png)

### Task 6 - Web Application Firewall

**Web Application Firewalls (WAFs)** are often the first line of defense for websites and web applications. WAFs act as gatekeepers for your web applications, inspecting full request packets, similar to Wireshark but with the ability to decrypt TLS traffic and filter it before it reaches the server.

**Rules:** 

| **Rule Type** | **Description** | **Example Use Case** |
| --- | --- | --- |
| Block common attack patterns | Blocks known malicious payloads and indicators | Block malicious User-Agents: `sqlmap` |
| Deny known malicious sources | Uses IP reputation, threat intel, or geo-blocking to stop risky traffic | Block IPs from recent botnet campaigns |
| Custom-built rules | Tailored to your specific application’s needs | Allow only GET/POST requests to `/login` |
| Rate-limiting & abuse prevention | Limits request frequency to prevent abuse | Limit login attempts to 5 per minute per IP |

![A list of custom firewall rules. The first rule blocks the IP 10.10.10.100, the second rule blocks the user agent Hydra, and the third rule challenges requests originating outside of the U.S. and EU.](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1756708312890.svg)

**Answer the questions below**

> What do WAFs inspect and filter? Web Requests
> 

> Create a custom firewall rule to block any User-Agent that matches "BotTHM".
> 

IF User-Agent CONTAINS "BotTHM" THEN block

### Task 7 - Conclusion

This room covers web attack detection—from client and server-side threats to log, network, and WAF analysis—showing how to correlate data sources for a stronger defense.