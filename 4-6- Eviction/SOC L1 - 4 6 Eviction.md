# SOC/L1 - 4.6. Eviction

#### **Scenario:**

Sunny is a SOC analyst at E-corp, which manufactures rare earth metals for government and non-government clients. She receives a classified intelligence report that informs her that an APT group (APT28) might be trying to attack organizations similar to E-corp. To act on this intelligence, she must use the MITRE ATT&CK Navigator to identify the TTPs used by the APT group, to ensure it has not already intruded into the network, and to stop it if it has. 

**Answer the questions below**

> What is a technique used by the APT to both perform recon and gain initial access?
> 

Spearphishing link

When we check reconnaissance and initial access phase , we will see the mutual technic is spearphishing

![image.png](SOC%20L1%20-%204%206%20Eviction/image.png)

> Sunny identified that the APT might have moved forward from the recon phase. Which accounts might the APT compromise while developing resources?
> 

Email accounts

(next step is resource development after reconnaissance phase, easly compromise email accounts after spearphishing )

![image.png](SOC%20L1%20-%204%206%20Eviction/image%201.png)

> E-corp has found that the APT might have gained initial access using social engineering to make the user execute code for the threat actor. Sunny wants to identify if the APT was also successful in execution. What two techniques of user execution should Sunny look out for?
> 

Malicious file and malicious link (Check the 14 techniques in the Execution section; the relevant sections are available under User Executions.)

![image.png](SOC%20L1%20-%204%206%20Eviction/image%202.png)

> If the above technique was successful, which scripting interpreters should Sunny search for to identify successful execution?
> 

Powershell and Windows Command shell (Check the previous picture for the Command and Scripting Interpreter section.)

> While looking at the scripting interpreters identified in Q4, Sunny found some obfuscated scripts that changed the registry. Assuming these changes are for maintaining persistence, which registry keys should Sunny observe to track these changes?
> 

Registry run keys

![image.png](SOC%20L1%20-%204%206%20Eviction/image%203.png)

> Sunny identified that the APT executes system binaries to evade defences. Which system binary's execution should Sunny scrutinize for proxy execution?
> 

Rundll32

![image.png](SOC%20L1%20-%204%206%20Eviction/image%204.png)

![image.png](SOC%20L1%20-%204%206%20Eviction/image%205.png)

> Sunny identified tcpdump on one of the compromised hosts. Assuming this was placed there by the threat actor, which technique might the APT be using here for discovery?
> 

Network sniffing (For tpc dump uses network sniipping)

![image.png](SOC%20L1%20-%204%206%20Eviction/image%206.png)

> It looks like the APT achieved lateral movement by exploiting remote services. Which remote services should Sunny observe to identify APT activity traces?
> 

SMB/Windows Admin shares

![image.png](SOC%20L1%20-%204%206%20Eviction/image%207.png)

> It looked like the primary goal of the APT was to steal intellectual property from E-corp's information repositories. Which information repository can be the likely target of the APT?
> 

Sharepoint

![image.png](SOC%20L1%20-%204%206%20Eviction/image%208.png)

> Although the APT had collected the data, it could not connect to the C2 for data exfiltration. To thwart any attempts to do that, what types of proxy might the APT use?
> 

 external proxy and multi-hop proxy

![image.png](SOC%20L1%20-%204%206%20Eviction/image%209.png)