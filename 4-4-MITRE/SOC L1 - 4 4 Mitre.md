# SOC/L1 - 4.4. Mitre

### Task 1 - Introduction

MITRE is a not-for-profit organization that conducts research and development across a range of domains, including cyber security, artificial intelligence, healthcare, and space systems.

In this room, we will focus on MITRE's cyber security frameworks and resources, including MITRE ATT&CK, the CAR Knowledge Base, D3FEND, MITRE Engage

### Task 2 - ATT&CK® Framework

The [MITRE ATT&CK®(opens in new tab)](https://attack.mitre.org/) framework is "a globally-accessible knowledge base of adversary tactics and techniques based on real-world observations. The ATT&CK knowledge base is used as a foundation for the development of specific threat models and methodologies in the private sector, in government, and in the cyber security product and service community".

In 2013, MITRE recognized the need to document and categorize the standard tactics, techniques, and procedures (TTPs) used by advanced persistent threat (APT) groups. To better understand how adversaries operate, it's helpful to break down what each part of TTP represents:

- [Tactic(opens in new tab)](https://attack.mitre.org/tactics/enterprise/): An adversary's goal or objective. The “why” of an attack.
- [Technique(opens in new tab)](https://attack.mitre.org/techniques/enterprise/): How an adversary achieves their goal or objective.
- Procedure: The implementation or how the technique is executed.

**ATT&CK Matrix**

The [MITRE ATT&CK Matrix(opens in new tab)](https://attack.mitre.org/matrices/) is a powerful visual representation of all tactics and techniques that exist within the framework. You can also utilize the [ATT&CK Navigator(opens in new tab)](https://mitre-attack.github.io/attack-navigator/), a handy tool for annotating and exploring matrices. The tactics are represented across the top of the matrix. Each tactic contains techniques nested below, which can be expanded to reveal sub-techniques.

1. **Tactic**: Let's say that an attacker wants to perform Reconnaissance on their target. This is the attacker's goal.
2. **Technique**: They may utilize the Active Scanning technique. This is how they achieve their Reconnaissance goal.
3. **Sub-technique**: Active Scanning comprises three specific methods: Scanning IP Blocks, Vulnerability Scanning, or Wordlist Scanning.

![A portion of the MITRE ATT&CK matrix with the Reconnaissance tactic highlighted, as well as its techniques and subtechniques.](https://tryhackme-images.s3.amazonaws.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1760433073448.svg)

**Answer the questions below**

> What Tactic does the Phishing technique belong to in the ATT&CK Matrix? Initial Access
> 

![image.png](SOC%20L1%20-%204%204%20Mitre/image.png)

> Which ID is associated with the Create Account technique? T1136
> 

![image.png](SOC%20L1%20-%204%204%20Mitre/image%201.png)

### Task 3 - **Why ATT&CK Matters**

ATT&CK helps bridge the gap between threat intelligence and defensive operations. A threat report might describe what an attacker did, but not how to turn that information into usable detection measures. Through mapping threat activity to TTPs, defenders can translate intelligence into real detection logic, queries, and playbooks.  

| **Who** | **Their Goal** | **How They Use ATT&CK** |
| --- | --- | --- |
| Cyber Threat Intelligence (CTI) Teams | Collect and analyze threat information to improve an organization's security posture | Map observed threat actor behavior to ATT&CK TTPs to create profiles that are actionable across the industry |
| SOC Analysts | Investigate and triage security alerts | Link activity to tactics and techniques to provide detailed context for alerts and prioritize incidents |
| Detection Engineers | Design and improve detection systems | Map SIEM/EDR and other rules to ATT&CK to ensure better detection efforts |
| Incident Responders | Respond to and investigate security incidents | Map incident timelines to MITRE tactics and techniques to better visualize the attack. |
| Red & Purple Teams | Emulate adversary behavior to test and improve defenses | Build emulation plans and exercises aligned with techniques and known group operations |

**Answer the questions below**

> In which country is Mustang Panda based? China
> 

![image.png](SOC%20L1%20-%204%204%20Mitre/image%202.png)

> Which ATT&CK technique ID maps to Mustang Panda’s Reconnaissance tactics? T1598 ( click entrerprise layer)
> 

![image.png](SOC%20L1%20-%204%204%20Mitre/image%203.png)

> Which software is Mustang Panda known to use for Access Token Manipulation? Cobalt Strike
> 

![image.png](SOC%20L1%20-%204%204%20Mitre/image%204.png)

### Task 4 - ATT&CK for Threat Intelligence

**Scenario:** Your task is to use ATT&CK to gather intelligence on APT groups known to target this sector, identify their tactics and techniques, and assess any potential gaps in your defensive coverage.

**Answer the questions below**

> Which APT group has targeted the aviation sector and has been active since at least 2013? APT33
> 

![image.png](SOC%20L1%20-%204%204%20Mitre/image%205.png)

> Which ATT&CK sub-technique used by this group is a key area of concern for companies using Office 365? Cloud Accounts
> 

![image.png](SOC%20L1%20-%204%204%20Mitre/image%206.png)

> According to ATT&CK, what tool is linked to the APT group and the sub-technique you identified? Ruler
> 

![image.png](SOC%20L1%20-%204%204%20Mitre/image%207.png)

> Which mitigation strategy advises removing inactive or unused accounts to reduce exposure to this sub-technique? User Account Management
> 

![image.png](SOC%20L1%20-%204%204%20Mitre/image%208.png)

> What Detection Strategy ID would you implement to detect abused or compromised cloud accounts? DET0546
> 

![image.png](SOC%20L1%20-%204%204%20Mitre/image%209.png)

### Task 5 - Cyber Analytics Repository (CAR)

The **Cyber Analytics Repository (CAR)** by **MITRE** is a collection of **ready-made detection analytics** based on the **MITRE ATT&CK framework**. It helps defenders identify attacker behaviors and create detections for specific **TTPs (Tactics, Techniques, and Procedures)**. CAR provides:

- Detection logic for adversary behaviors.
- Explanations of how and why each detection works.
- Example queries for security tools such as **Splunk** and **LogPoint**.
- Pseudocode to describe detection logic in a simple format.
- Unit tests to validate analytics when available.

Each CAR analytic maps to related **MITRE ATT&CK tactics and techniques**. For example, **CAR-2020-09-001: Scheduled Task - File Access** includes detection guidance and SIEM query examples. **CAR** helps SOC analysts and threat hunters convert **MITRE ATT&CK techniques into practical detections** by providing tested analytics, queries, and detection strategies.

**Answer the questions below**

> Which ATT&CK Tactic is associated with CAR-2019-07-001 (opens in new tab)? Defense Evasion
> 

![image.png](SOC%20L1%20-%204%204%20Mitre/image%2010.png)

> What is the Analytic Type for Access Permission Modification? Situational Awareness
> 

![image.png](SOC%20L1%20-%204%204%20Mitre/image%2011.png)

### Task 6 - MITRE D3FEND Framework

**D3FEND (Detection, Denial, and Disruption Framework Empowering Network Defense)** is a defensive cybersecurity framework that defines and organizes **security countermeasures** against attacker techniques. It provides:

- A **matrix of defensive tactics and techniques**.
- Unique technique IDs for security controls.
- Guidance on how defenses work and how to implement them.

Example:

- **Credential Rotation (D3-CRO):** Regularly changing passwords to prevent attackers from reusing stolen credentials.

D3FEND helps defenders understand the relationship between **attacker techniques (MITRE ATT&CK)** and **defensive actions**, allowing organizations to build stronger security controls.

**Answer the questions below**

> Which sub-technique of User Behavior Analysis (opens in new tab) would you use to analyze the geolocation data of user logon attempts? User Geolocation Logon Pattern Analysis
> 

![image.png](SOC%20L1%20-%204%204%20Mitre/image%2012.png)

> Which digital artifact does this sub-technique rely on analyzing? Network Traffic
> 

![image.png](SOC%20L1%20-%204%204%20Mitre/image%2013.png)

### Task 7 - Other MITRE Projects

**Emulation Plans:** MITRE’s **Adversary Emulation Library** provides step-by-step guides for simulating real-world attacks from known threat groups. It helps security teams test their defenses using realistic attack scenarios.

**Caldera: MITRE Caldera** is an automated adversary emulation platform based on the **MITRE ATT&CK framework**. It allows teams to simulate attacker behavior test detection capabilities, and practice incident response in a controlled environment.

**AADAPT: AADAPT (Adversarial Actions in Digital Asset Payment Technologies)** is a threat framework focused on digital asset systems. It helps defenders understand attacks targeting **blockchain, smart contracts, and digital wallets**.

**ATLAS: ATLAS (Adversarial Threat Landscape for Artificial-Intelligence Systems)** is a framework focused on **AI and machine learning security threats**. It documents AI attack techniques, vulnerabilities, and defense strategies.

**Answer the questions below**

> What technique ID is associated with Scrape Blockchain Data (opens in new tab) in the AADAPT framework? ADT3025
> 

![image.png](SOC%20L1%20-%204%204%20Mitre/image%2014.png)

> Which tactic does LLM Prompt Obfuscation (opens in new tab) belong to in the ATLAS framework? Defense Evasion
> 

![image.png](SOC%20L1%20-%204%204%20Mitre/image%2015.png)

###