# SOC/L1 -4.5. Summit

### Challenge

After participating in one too many incident response activities, PicoSecure has decided to conduct a threat simulation and detection engineering engagement to bolster its malware detection capabilities. You have been assigned to work with an external penetration tester in an iterative purple-team scenario. The tester will be attempting to execute malware samples on a simulated internal user workstation. At the same time, you will need to configure PicoSecure's security tools to detect and prevent the malware from executing.

**Answer the questions below**

> What is the first flag you receive after successfully detecting sample1.exe?
> 

THM{f3cbf08151a11a6a331db9c6cf5f4fe4}

1. on the top-left side , scan the mail attachment sample1.exe
2. go to the malware sandbox section of the website and submit the mail extension for analysis
3. copy the file hash, go to manage hashes section of website
4. Select the hash algorithm, enter the hash value, and submit it for analysis.
5. go to the mail section, review the sandbox report with the detection flag, and proceed with the next sample (sample2.exe).

![image.png](SOC%20L1%20-4%205%20Summit/image.png)

![image.png](SOC%20L1%20-4%205%20Summit/image%201.png)

> What is the second flag you receive after successfully detecting sample2.exe?
> 

THM{2ff48a3421a938b388418be273f4806d}

1. Scan sample2.exe, then go to the Malware Sandbox section to analyze the email attachment.
2. Identify the suspicious URL, then go to Firewall Manager to create a firewall rule to block it.
3. Go to the Mail section, review the sandbox report with the detection flag, and proceed with the next sample (sample3.exe).

![image.png](SOC%20L1%20-4%205%20Summit/image%202.png)

![image.png](SOC%20L1%20-4%205%20Summit/image%203.png)

![image.png](SOC%20L1%20-4%205%20Summit/image%204.png)

> What is the third flag you receive after successfully detecting sample3.exe?
> 

THM{4eca9e2f61a19ecd5df34c788e7dce16}

1. Scan sample3.exe, then go to the Malware Sandbox section to analyze the email attachment.
2. Identify the suspicious domain, then go to DNS Filter to create a DNS rule to block it.
3. Go to the Mail section, review the sandbox report with the detection flag, and proceed with the next sample (sample4.exe).

![image.png](SOC%20L1%20-4%205%20Summit/image%205.png)

![image.png](SOC%20L1%20-4%205%20Summit/image%206.png)

![image.png](SOC%20L1%20-4%205%20Summit/image%207.png)

> What is the fourth flag you receive after successfully detecting sample4.exe?
> 

THM{c956f455fc076aea829799c0876ee399}

1. Scan **sample4.exe**, then go to the **Malware Sandbox** section to analyze the email attachment.
2. Identify the suspicious registry activity related to **DisableRealtimeMonitoring**, then go to **Sigma Rules** to create a registry modification detection rule to prevent or detect this behavior.

**HKEY_LOCAL_MACHINE (HKLM):** Stores system-wide configuration settings that apply to all users on the computer.

**HKEY_CURRENT_USER (HKCU):** Stores user-specific settings and preferences for the currently logged-in user.

**HKLM = Machine settings** | **HKCU = Current user's settings**.

1. go to mail list, received sandbox report with flag and next connections.logs

![image.png](SOC%20L1%20-4%205%20Summit/image%208.png)

![image.png](SOC%20L1%20-4%205%20Summit/image%209.png)

![image.png](SOC%20L1%20-4%205%20Summit/image%2010.png)

> What is the fifth flag you receive after successfully detecting sample5.exe?
> 

THM{46b21c4410e47dc5729ceadef0fc722e}

According to the log details, create network rules and review the received command logs. Then, apply Sigma rules to detect suspicious network connections.

![image.png](SOC%20L1%20-4%205%20Summit/image%2011.png)

![image.png](SOC%20L1%20-4%205%20Summit/image%2012.png)

![image.png](SOC%20L1%20-4%205%20Summit/image%2013.png)

> What is the final flag you receive from Sphinx?
> 

THM{c8951b2ad24bbcbac60c16cf2c83d92c}

According to the log details, create file rules and review the generated alerts. Then, receive the final flag.

![image.png](SOC%20L1%20-4%205%20Summit/image%2014.png)

![image.png](SOC%20L1%20-4%205%20Summit/image%2015.png)

![image.png](SOC%20L1%20-4%205%20Summit/image%2016.png)