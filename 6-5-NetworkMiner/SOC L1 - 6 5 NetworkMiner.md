# SOC/L1 - 6.5. NetworkMiner

### Task 1 - Room Introduction

NetworkMiner is an open-source Network Forensic Analysis Tool (NFAT). It runs on Windows, Linux, macOS, and FreeBSD, and can be used two ways: as a passive sniffer that fingerprints hosts, sessions, and open ports without sending any traffic, or as a PCAP parser that reassembles files and certificates from captured traffic for offline analysis.  

### Task 2 - NetworkMiner in Forensics

The ultimate goal of network forensics is to provide sufficient information to detect malicious activities, security breaches, and network anomalies based on the network traffic.  

- Context of captured hosts like their IP and MAC, hostnames, or OS information
- List of potential attack indicators or anomalies like traffic spikes or port scans
- Tools or toolkits used to perform the potential attacks like Nmap

**Supported Data Types**

- Live Traffic
- Traffic Captures
- Log Files

NetworkMiner is capable of processing and handling both packet pictures (PCAP) and live traffic.   

### Task 3 - What is NetworkMiner?

| **Capability** | **Description** |
| --- | --- |
| **Traffic sniffing** | It can intercept the traffic, sniff it, and collect and log packets that pass through the network. |
| **Parsing PCAP files** | It can parse pcap files and show the content of the packets in detail. |
| **Protocol analysis** | It can identify the used protocols from the parsed pcap file. |
| **OS fingerprinting** | It can identify the used OS by reading the pcap file. This feature strongly relies on [Satori (opens in new tab)](https://github.com/xnih/satori/)and [p0f(opens in new tab)](https://lcamtuf.coredump.cx/p0f3/). |
| **File Extraction** | It can extract images, HTML files and emails from the parsed pcap file. |
| **Credential grabbing** | It can extract credentials from the parsed pcap file. |
| **Clear text keyword parsing** | It can extract cleartext keywords and strings from the parsed pcap file. |

**Operating Modes:** There are two main operating modes:

- **Sniffer Mode**: NetworkMiner includes a basic Windows-only sniffing feature, but it is primarily a network forensics tool and is less reliable than dedicated sniffers like Wireshark or tcpdump.
- **Packet Parsing/Processing**: Quickly analyzes packet captures to extract key information and identify initial findings before deeper investigation.

**Pros**

- OS fingerprinting
- Easy file extraction
- Credential grabbing
- Clear text keyword parsing
- Overall overview

**Cons**

- Not useful in active sniffing
- Not useful for large pcap investigation
- Limited filtering
- Not built for manual traffic investigation

**Differences Between Wireshark and NetworkMiner**

| **Feature** | **NetworkMiner** | **Wireshark** |
| --- | --- | --- |
| Purpose | Quick overview, traffic mapping, and data extraction | In-Depth analysis |
| GUI | ✅ | ✅ |
| Sniffing | ✅ | ✅ |
| Handling PCAPS | ✅ | ✅ |
| OS Fingerprinting | ✅ | ❌ |
| Parameter/Keyword Discovery | ✅ | Manual |
| Credential Discovery | ✅ | ✅ |
| File Extraction | ✅ | ✅ |
| Filtering Options | Limited | ✅ |
| Packet Decoding | Limited | ✅ |
| Protocol Analysis | ❌ | ✅ |
| Payload Analysis | ❌ | ✅ |
| Statistical Analysis | ❌ | ✅ |
| Cross-Platform Support | ✅ | ✅ |
| Host Categorisation | ✅ | ❌ |
| Ease of Management | ✅ | ✅ |

### Task 4 - Tool Overview 1

**Landing Page:** This is the landing page of the NetworkMiner.

![](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/ce932d37ec0644050013046ccef1257e.png)

**File Menu:** Load or drag-and-drop PCAP files for quick traffic analysis; receiving PCAPs over IP is supported but not covered here.

![](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/730b42f10b004ab423cabc40c350b35d.png)

**Tools Menu:** The tools menu helps you clear the dashboard and remove the captured data.

![](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/77151efd472783b4f933597eb39ab48b.png)

**Help Menu:** The help menu provides information on updates and the current version.

![](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/9ccc2a883ea966c168a974b3165956e5.png)

**Case Panel:** The case panel shows the list of the investigated pcap files.  

![](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/44074972fae131e273adeee7a340c680.png)

**Viewing metadata of loaded files:** Open the PCAP, right-click the filename in the Case Panel, and select **"Show Metadata"** to view file details.

![](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/f767ec0200938b8ccf2fc986792a17af.png)

**Hosts:** The "hosts" menu shows the identified hosts in the pcap file. This section provides information on:

- IP address
- MAC address
- OS type
- Open ports
- Sent/Received packets
- Incoming/Outgoing sessions
- Host details

![](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/6c79384af9d5e2aae2587b0bd76a2e85.png)

**Sessions:** The session menu shows detected sessions in the pcap file. This section provides information on:

- Frame number
- Client and server address
- Source and destination port
- Protocol
- Start time

![](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/0897d01e900bd9f1fb1b2ec9b54f06eb.png)

It is possible to filter specific columns of the session menu as well. This menu accepts four types of inputs;

- "ExactPhrase"
- "AllWords"
- "AnyWord"
- "RegExe"

**DNS:** This section provides information on:

- Frame number
- Timestamp
- Client and server
- Source and destination port
- IP TTL
- DNS time
- Transaction ID and type
- DNS query and answer
- Alexa Top 1M

![](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/8632f3f01269b805a1a8a7aeee76c14d.png)

**Credential:** The credentials menu shows extracted credentials and password [hashes](https://tryhackme.com/room/hashingcrypto101) from investigated pcaps. NetworkMiner can extract credentials including:

- Kerberos hashes
- NTLM hashes
- RDP cookies
- HTTP cookies
- HTTP requests
- IMAP
- FTP
- SMTP
- MS SQL

The right-click menu is helpful in this part as well. You can easily copy the username and password values.

![](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/888d7b45713c75d2eb8a1687d2b16e6b.png)

**Answer the questions below**

> Use the "~/Desktop/Exercise Files/mx-3.pcap" file to answer the questions below. What is the total number of frames?
> 

(Right-click the case name in the Case panel, then select **Show Metadata**.) 460

![image.png](SOC%20L1%20-%206%205%20NetworkMiner/image.png)

> How many IP addresses use the same MAC address with host 145.253.2.203?
> 

2 ( Go to the last IP address, expand it, and select **MAC Address**. Two MAC addresses will be displayed. )

![image.png](SOC%20L1%20-%206%205%20NetworkMiner/image%201.png)

> How many packets were sent from host 65.208.228.223? 72 (choose ip)
> 

![image.png](SOC%20L1%20-%206%205%20NetworkMiner/image%202.png)

> What is the name of the webserver banner under host 5.208.228.223? Apache
> 

![image.png](SOC%20L1%20-%206%205%20NetworkMiner/image%203.png)

> Use the "~/Desktop/Exercise Files/mx-4.pcap" file to answer the questions below. What is the extracted username for the 02694W-WIN10 host?
> 

#B\Administrator (click credentials)

![image.png](SOC%20L1%20-%206%205%20NetworkMiner/image%204.png)

> What is the extracted password for the user logged into the 02694W-WIN10 host? Enter the full NTLM hash.
> 

$NETNTLMv2$#B$136B077D942D9A63$FBFF3C253926907AAAAD670A9037F2A5$01010000000000000094D71AE38CD60170A8D571127AE49E00000000020004003300420001001E003000310035003600360053002D00570049004E00310036002D004900520004001E0074006800720065006500620065006500730063006F002E0063006F006D0003003E003000310035003600360073002D00770069006E00310036002D00690072002E0074006800720065006500620065006500730063006F002E0063006F006D0005001E0074006800720065006500620065006500730063006F002E0063006F006D00070008000094D71AE38CD601060004000200000008003000300000000000000000000000003000009050B30CECBEBD73F501D6A2B88286851A6E84DDFAE1211D512A6A5A72594D340A001000000000000000000000000000000000000900220063006900660073002F003100370032002E00310036002E00360036002E0033003600000000000000000000000000

### Task 5 - Tool Overview 2

**Files:** The file menu shows extracted files from investigated pcaps. This section provides information on:

- Frame number
- Filename
- Extension
- Size
- Source and destination address
- Source and destination port
- Protocol
- Timestamp
- Reconstructed path
- Details

![](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/d0cb3d76e3dce6139611f8a451edee67.png)

**Images:** The file menu shows extracted images from investigated pcaps. The right-click menu is helpful in this part as well. 

![](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/77a5139e9cd949c57105bd42aab2d741.png)

Once you hover over the image, it shows the file's detailed information (source & destination address and file path).

![](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/9a6ad0aa93c7c700736487a1707ef44b.png)

**Parameters:** The file menu shows extracted parameters from investigated pcaps. This section provides information on:

- Parameter name
- Parameter value
- Frame number
- Source and destination host
- Source and destination port
- Timestamp
- Details

The right-click menu is helpful in this part as well. You can copy the parameters and values easily.

![](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/f07b50304faeb1767c49a9e002622f31.png)

**Keywords:** The file menu shows extracted keywords from investigated pcaps. This section provides information on:

- Frame number
- Timestamp
- Keyword
- Context
- Source and destination host
- source and destination port

**How to filter keywords:**

- Add keywords
- Reload case files!

**Note:** You can filter multiple keywords in this section; however, you must reload the case files after updating the search keywords. Keyword search investigates all possible data in the processed pcaps.

![](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/ab513599f2a948ad4e4e8f634f2cb6fd.png)

**Messages:** The messages menu shows extracted emails, chats and messages from investigated pcaps. This section provides information on:

- Frame number
- Source and destination host
- Protocol
- Sender (From)
- Receiver (To)
- Timestamp
- Size

You can use the built-in viewer to investigate overall information and the "open file" option to explore attachments.

![](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/3e4dfffef8d0518ffbfe152275aab8c6.png)

**Anomalies:** The anomalies menu shows detected anomalies in the processed pcap. Note that NetworkMiner isn't designated as an IDS. However, developers added some detections for EternalBlue exploit and spoofing attempts.

![](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/b7960a4440fd9eb7367b0fc6b2b5ec7b.png)

**Answer the questions below**

> Use "~/Desktop/Exercise files/mx-7 pcap" file to answer the questions below. What is the name of the Linux distro mentioned in the file associated with frame 63602?
> 

(Note: If there are no results associated with this frame, check out frame 63075) CentOS

![image.png](SOC%20L1%20-%206%205%20NetworkMiner/image%205.png)

> What name and surname are mentioned in the file associated with frame 76469?
> 

(Note: If there are no results associated with this frame, check out frame 75942) Ned Flanders (right click open file)

![image.png](SOC%20L1%20-%206%205%20NetworkMiner/image%206.png)

> What is the source address of the image ads.bmp.2E5F0FD9[1].bmp"? 80.239.178.187
> 

![image.png](SOC%20L1%20-%206%205%20NetworkMiner/image%207.png)

> What is the frame number of the possible TLS anomaly? 36255
> 

![image.png](SOC%20L1%20-%206%205%20NetworkMiner/image%208.png)

> Use "~/Desktop/Exercise files/mx-9" file to answer the questions below. Which platform sent an email with the subject starting with "You have more..."?
> 

Facebook (Click on the **Messages** section.)

![image.png](SOC%20L1%20-%206%205%20NetworkMiner/image%209.png)

> What is the email address of Branson Matheson? b[ranson@sandsite.org](mailto:branson@sandsite.org)
> 

### Task 6 - Version Differences

**Version Differences:** Newer NetworkMiner versions improve stability, security, and features, with v2.7 offering significant enhancements over v1.6.

**Mac Address Processing:** This option will help you identify if there is a MAC Address conflict. This feature is not available before version 2.

![](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/d1588f5c22ae8160fe21a766a719241a.png)

NetworkMiner versions up to version 1.6. can handle packets in much detail.  

![](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/41f7765a30763cc91a99fdd3ea63495c.png)

**Frame Processing:** NetworkMiner versions up to version 1.6. can handle frames. This option provides the number of frames and essential details about the frames. This feature is not available after version 1.6.

![](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/ac78e75cdfa166646029ae0d8166a320.png)

**Parameter Processing:** NetworkMiner versions after version 2 can handle parameters in a much more extensive form. Therefore version 1.6.xx catches fewer parameters than version 2.

![](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/ce0f46889c838a759888cb5336278fcc.png)

NetworkMiner versions up to version 1.6. can handle cleartext data. This option provides all extracted cleartext data in a single tab; it is beneficial to investigate cleartext data about the traffic data. However, it is impossible to match the cleartext data and packets. This feature is not available after version 1.6

![](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/b5631ad5ee54c314297b1f343b2f2913.png)

**Answer the questions below**

> Which version can detect duplicate MAC addresses?  2.7
> 

> Which version can handle frames?  1.6
> 

> Which version can provide more details on packet details?  1.6
> 

### Task 7 - Exercises

The upload may take up to 5 minutes, and NetworkMiner might look unresponsive for some time. For better performance, close NetworkMiner, then open it again before uploading the case1 PCAP file, and then again for the case2 PCAP file.

**Answer the questions below**

> Use the ~/Desktop/Exercise Files/case1.pcap file to answer the questions below. What is the full OS name of the host 131.151.37.122?
> 

Windows - Windows NT 4 (click on host section, select IP)

![image.png](SOC%20L1%20-%206%205%20NetworkMiner/image%2010.png)

> Investigate the hobetween 131.151.37.122 and 131.151.32.91. How many bytes were sent by the client (*.32.91) through port 1065? 192
> 

![image.png](SOC%20L1%20-%206%205%20NetworkMiner/image%2011.png)

> Investigate the communication between 131.151.37.122 and 131.151.32.21. How many bytes were sent back by the server (*.37.122) through port 143? 20769
> 

![image.png](SOC%20L1%20-%206%205%20NetworkMiner/image%2012.png)

> What is the sequence number of frame number 9? 2AD77400
> 

![image.png](SOC%20L1%20-%206%205%20NetworkMiner/image%2013.png)

> What is the number of the detected "content types"?
> 

2 ( Click **Parameters**. There are two different content types: **multipart/mixed** and **text/plain**.) 

> Use the ~/Desktop/Exercise Files/case2.pcap file to answer the questions below. What is the USB product's brand name? ASIX
> 

![image.png](SOC%20L1%20-%206%205%20NetworkMiner/image%2014.png)

> What is the name of the phone model? Lumia 535 (click on file, filter phone)
> 

> What is the source IP of the fish image? 50.22.95.9 (click on file, filter fish)
> 

> What is the password of the [homer.pwned.se@gmx.com](mailto:homer.pwned.se@gmx.com)? spring2015  ( click on credentials, filter email)
> 

> What is the DNS query of frame 62001? [pop.gmx.com](http://pop.gmx.com/) ( click on dns, filter frame)
> 

### Task 8 - Conclusion

In this room, we covered NetworkMiner, what it is, how it operates, and how to investigate pcap files. As I mentioned in the tasks before, there are a few things to remember about the NetworkMiner:

- Don't use this tool as a primary sniffer.
- Use this tool to overview the traffic, then move forward with Wireshark and tcpdump for a more in-depth investigation.