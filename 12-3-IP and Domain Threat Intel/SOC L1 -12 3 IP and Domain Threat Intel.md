# SOC/L1 -12.3. IP and Domain Threat Intel

### <u>**Task 1 - Introduction**</u>

**Scenario:** It is Wednesday morning. The SOC has flagged two suspicious domains in phishing emails and three IP addresses in outbound proxy logs. You are tasked with triaging all seven artefacts, enriching them with context, and recommending actions with expiry.

**<u>Task 2 - IP Building Blocks</u>**

**Core DNS Records for Triage:**

- **A / AAAA Records**: Map the domain to IPv4 and IPv6 addresses. If you see several A records that hop between different networks, raise suspicion of rapid rotation. In practice, copy the A record from [nslookup.io(opens in new tab)](https://www.nslookup.io/) or [dnschecker.org(opens in new tab)](https://dnschecker.org/) and follow with pasting the IP into virustotal  for a quick read.
- **NS Records**: Identify the nameservers controlling the domain. Unusual or recently changed NS entries can mark fresh set up. As L1 analysts, we should note the provider name rather than chasing low-level details.
- **MX Records**: Define which servers handle email. Attackers may configure MX records to deliver  campaigns directly. If the alert relates to web browsing, just record whether MX exists.
- **TXT Records**: Store  and  rules or verification tags. Poorly configured or absent  can increase risk in mail cases.
- **SOA Record**: Points to the zone's primary authority and often includes contact information. It will be worth noting the primary host and serial, which will support a basic ownership picture.
- **TTL (Time To Live)**: Tells resolvers how long to cache answers. Very low TTLs, seconds or minutes, can point to frequent changes, and should be treated as clues.

> From the downloadable report, what are the IP addresses for the A Record associated with our flagged domain, advanced-ip-sccanner[.]com? Answer: IP-1, IP-2.
> 

Looked for A records,  Check domain advanced-ip-sccanner[.]com in [https://www.nslookup.io/](https://www.nslookup.io/)

> What nameserver addresses are associated with the IP address? Defang the addresses.
> 

DefangURL ns records in cyber chef 

![image.png](SOC%20L1%20-12%203%20IP%20and%20Domain%20Threat%20Intel/image.png)

### <u>**Task 3 - IP Enrichment: Geolocation and ASN**</u>

**Enrichment** is adding ownership, ASN (Autonomous System Number), geolocation, and service context to an IP so that our decision is evidence-driven. SOC Level 1 analysts must perform this consistently, since IPs are the most common indicators in alert queues.

The **Registration Data Access Protocol (RDAP)** is the authoritative source for IP ownership. Unlike commercial GeoIP services or provider marketing pages, RDAP data is maintained by Regional Internet Registries (RIRs) such as RIPE NCC, ARIN, and APNIC. It tells us precisely who has been provided with the netblock.

From RDAP, we obtain:

- **NetRange**: The range of addresses delegated.
- **Organisation**: The registered holder (e.g., Amazon, Vodafone, TryHackMe).
- **Remarks**: Often include whether the block is used for hosting, broadband, or mobile.
- **Abuse Contact**: The official mailbox for incident reporting.

An **Autonomous System (AS)** is a collection of IP prefixes under a single organisation’s control. Each AS is assigned a unique 16 or 32-bit number (ASN), only required for external communications. Looking at the ASN helps analysts assess the likely role of an IP.

![image.png](SOC%20L1%20-12%203%20IP%20and%20Domain%20Threat%20Intel/image%201.png)

Open [client.rdap.org (opens in new tab)](https://client.rdap.org/) and identify when the `64[.]31[.]63[.]194` IP was logged for registration.

12/27/2010, 3:51:03 PM (open the link above, investigate IP)

> What roles are assigned to the entity Entity NOC2791-ARIN associated with the IP address?
> 

administrative,technical

> What is the country's name for the same IP address (`64[.]31[.]63[.]194`)?
> 

France (checked iplocation.net)

> Can you identify the Autonomous System linked with the same IP address?
> 

AS136258 (shodan.io)

The **Registration Data Access Protocol (RDAP)** provides access to information about Internet resources ([domain names](https://en.wikipedia.org/wiki/Domain_name), [autonomous system numbers](https://en.wikipedia.org/wiki/Autonomous_system_(Internet)), and [IP addresses](https://en.wikipedia.org/wiki/IP_address)). Unlike [WHOIS](https://whois.icann.org/en/about-whois), which it replaces, RDAP provides:

- Machine-readable representations of registration data;
- Structured request and response semantics;
- Differentiated access;
- Internationalisation;
- Extensibility.

[**IPLocation.net**](https://www.iplocation.net/) is **a free, web-based tool that provides IP address geolocation, security, and networking resources**. It identifies the geographic location (city, country) of an IP address, the ISP, and displays your own public IP, while offering, and in some cases, other network tools.

[**shodan.io](http://shodan.io)** maps and indexes devices connected to the internet, often described as a search engine for the "Internet of Things" (IoT).

To identify the Autonomous System (AS) linked with an IP address, use online ASN lookup tools, These platforms map IP addresses (IPv4 or IPv6) to their registered Autonomous System Number (ASN), providing the owner, country, and network metadata.

### <u>Task 4 - Service Exposure</u>

[Shodan(opens in new tab)](https://www.shodan.io/) is a powerful reconnaissance tool for IP address analysis. By indexing internet-connected devices and services, Shodan provides detailed information about open ports, running services, and system configurations.

****We can look at TLS certificate information using tools such as [crt.sh(opens in new tab)](https://crt.sh/) as a gold mine for enrichment. Certificate Transparency logs every publicly trusted certificate. 

![image.png](SOC%20L1%20-12%203%20IP%20and%20Domain%20Threat%20Intel/image%202.png)

[Censys.io(opens in new tab)](https://search.censys.io/) can be a good alternative to Shodan for blue teams, as it shows exposed services even on non-standard ports and provides some advanced search capabilities. However, note that some of these features may require an account on the platform. For example, below you may see that Censys found yet another exposed port, `56003/SSH`.

![image.png](SOC%20L1%20-12%203%20IP%20and%20Domain%20Threat%20Intel/image%203.png)

> Using [shodan.io (opens in new tab)](https://www.shodan.io/), what is the first exposed service name of the `85[.]188[.]1[.]133` IP?
> 

FTP (open iP in shodan.io)

> How many ports have been identified as open on the server from Question 1?
> 

6 (written on shodan.io)

> Using [search.censys.io (opens in new tab)](https://search.censys.io/), what is the TLS certificate fingerprint for the IP address?
> 

5ea8e6046bdabaa8e23a1a012c01d1be5ccd42c66ef2577a59f3b3f0f056d12e

[https://search.censys.io/](https://search.censys.io/) HTTP 443 > TLS > Certificate > fingerprint

> According to [crt.sh (opens in new tab)](https://crt.sh/), what is the Subject's commonName of the identified TLS certificate?
> 

 opne [crt.sh](http://crt.sh) > sertificate > subject > commoName > [archive.scene.org](http://archive.scene.org/)

### <u>Task 5 - Reputation Checks and Passive DNS</u>

### **Reputation Services**

VirusTotal is a primary reputation source that provides information such as detection ratio and indicator relations. Another resource is Cisco Talos Intelligence, which provides frequently updated web and email reputation scores and category labels.

there are other features useful for enrichment:

- **Vulnerability Information**: Disclosure and zero-day vulnerability reports marked with  numbers and  scores. Details of the reported vulnerabilities are provided when you select a specific report, including the timeline to publish the report. Microsoft vulnerability advisories are also provided, with the applicable Snort rules that can be used.
- **Reputation Centre**: Provides access to searchable threat data related to  and files using their SHA256 hashes. Analysts would rely on these options to conduct their investigations. Additional email and spam data are under the Email & Spam Data tab.

**IP2Proxy:**  IP2Proxy is another vital resource for labelling VPN, proxy, and Tor exit nodes. These are legitimate shared egress points, which can weaken attribution.

In summary, our workflow in the SOC would look as follows. Be mindful that this would vary depending on established organisational processes and practices.

- **Check VirusTotal**: Record detection ratio, First Seen, Last Seen, and any community notes.
- **Check Cisco Talos**: Record reputation score and category, noting any changes in the last 30 days.
- **Check IP2Proxy**: Flag if //Tor; adjust severity accordingly.
- **Check Passive DNS**: Record First Seen, Last Seen, number of  in the last 7 days, and ASN spread.
- **Check CT Logs**: Note certificate bursts, suspicious SANs.
- **Cross-Reference with Wayback**: Identify content shifts (benign → ).
- **Decision**: Block, monitor, or close, with expiry tied to observed activity.

![image.png](SOC%20L1%20-12%203%20IP%20and%20Domain%20Threat%20Intel/image%204.png)

**Answer the questions below**

> What file has been linked to the IP 166[.]1.160[.]118?
> 

[ff4c287c60ede1990442115bddd68201d25a735458f76786a938a0aa881d14ef.exe](https://www.virustotal.com/gui/file/ff4c287c60ede1990442115bddd68201d25a735458f76786a938a0aa881d14ef)

virustotal > relation > scanned file

> What organisation is identified on historical WHOIS lookups?
> 

`Ace Data Centers, Inc.`[whois.com](http://whois.com) > provide IP > orgname 

### <u>Task 6 - Operational Integration</u>

We can now follow a simple playbook to make informed decisions when investigating an indicator.

- Verify: Confirm that the indicator appears in our telemetry and is relevant to our environment.
- Enrich: Collect geolocation, ASN, banners, certificates, reputation, and history.
- Score: Apply the confidence matrix and record the rationale.
- Decide: Block, monitor, or allow. Prefer precise controls, add expiry, and document.
- Hunt and notify: Search for related indicators, inform stakeholders, and create follow-up tasks.

### <u>Task 7 - Challenge</u>

It’s 09:10 on a Monday. Over the weekend, Finance reported a burst of “account verification” emails that looked unusually polished. Your secure email gateway caught a subset; one clicked sample was redirected to `santagift[.]shop`.

At the same time, your EDR shows workstations briefly beaconing to `170[.]130[.]202[.]134`.

Use the skills and tools covered in the room to enrich the three indicators and answer the questions below.

**Answer the questions below**

> What is the RIR associated with 170[.]130[.]202[.]134?
> 

 A Regional Internet Registry (RIR) is an organization responsible for allocating and registering Internet number resources—such as IPv4/IPv6 addresses and Autonomous System Numbers (ASNs)—within a specific geographic region.

virustotal > details > RIR: **ARIN (American Registry for Internet Numbers).**  This information is derived from RDAP (Registration Data Access Protocol) data, which identifies ARIN as the regional registry responsible for IP allocations in North America.

> What ASN is the IP connected with?
> 

virustotal or shodan.io> details > AS (Autonomous System Number) 62904

Identify the number of NS records for the domain santagift[.]shop.

 [nslookup.io](http://nslookup.io) > ns records > 4 

> Which NS is identified as the Start of Authority (SOA) for the domain?
> 

[nslookup.io](http://nslookup.io) > other records >SOA data

> When was the domain registered?
> 

(Answer: DD/MM/YYYY)  [who.is](http://who.is) > create data **30/10/2022**

### <u>Task 8 - Conclusion</u>

We have learned how to enrich and transform raw IPs and domains into decisions leadership can trust. We looked at RDAP for source-of-truth ownership, ASN role to judge risk, DNS patterns to tell flux from CDN, banners, and certificates to infer purpose and discover siblings, reputation, and history to add time context. Furthermore, we also looked at safe-block practices to avoid collateral damage. This workflow scales when automated, and remains effective even as adversaries churn infrastructure.