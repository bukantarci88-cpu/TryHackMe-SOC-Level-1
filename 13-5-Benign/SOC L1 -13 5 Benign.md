# SOC/L1 -13.5.Benign

#### **Benign**

We will investigate host-centric logs in this challenge room to find suspicious process execution. Before moving forward, deploy the machine. When you deploy the machine, it will be assigned an IP. 

#### Scenario: Identify and Investigate an Infected Host

One of the client’s IDS indicated a potentially suspicious process execution indicating one of the hosts from the HR department was compromised. Some tools related to network information gathering / scheduled tasks were executed which confirmed the suspicion. Due to limited resources, we could only pull the process execution logs with Event ID: 4688 and ingested them into Splunk with the index **win_eventlogs** for further investigation.

**About the Network Information:** The network is divided into three logical segments. It will help in the investigation.

**IT Department:** James, Moin, Katrina

**HR department:** Haroon, Chris, Diana

**Marketing department:** Bell, Amelia, Deepak

**Answer the questions below:** 

> How many logs are ingested from the month of March, 2022? 13959
> 

index=win_eventlogs

![image.png](SOC%20L1%20-13%205%20Benign/image.png)

> Imposter Alert: There seems to be an imposter account observed in the logs, what is the name of that user? Amel1a
> 

![image.png](SOC%20L1%20-13%205%20Benign/image%201.png)

index=win_eventlogs UserName=*
| table UserName
| dedup UserName (dedup: Removes duplicate usernames, leaving only one occurrence of each unique username.) 

> Which user from the HR department was observed to be running scheduled tasks? Chris.fort
> 

![image.png](SOC%20L1%20-13%205%20Benign/image%202.png)

index=win_eventlogs schtasks

> Which user from the HR department executed a system process (LOLBIN) to download a payload from a file-sharing host. haroon
> 

![image.png](SOC%20L1%20-13%205%20Benign/image%203.png)

> To bypass the security controls, which system process (lolbin) was used to download a payload from the internet? certutil.exe
> 

![image.png](SOC%20L1%20-13%205%20Benign/image%204.png)

index=win_eventlogs UserName=haroon
| table CommandLine
| dedup CommandLine

> What was the date that this binary was executed by the infected host? 2022-03-04
> 

![image.png](SOC%20L1%20-13%205%20Benign/image%205.png)

index=win_eventlogs https

> Which third-party site was accessed to download the malicious payload? [controlc.com](http://controlc.com/)
> 

![image.png](SOC%20L1%20-13%205%20Benign/image%206.png)

> What is the name of the file that was saved on the host machine from the C2 server during the post-exploitation phase? benign.exe
> 

![image.png](SOC%20L1%20-13%205%20Benign/image%207.png)

> The suspicious file downloaded from the C2 server contained malicious content with the pattern THM{..........}; what is that pattern? THM{KJ&*H^B0}
> 

![image.png](SOC%20L1%20-13%205%20Benign/image%208.png)

> What is the URL that the infected host connected to? [https://controlc.com/e4d11035](https://controlc.com/e4d11035)
> 

![image.png](SOC%20L1%20-13%205%20Benign/image%209.png)