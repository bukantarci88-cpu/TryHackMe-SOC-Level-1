# SOC/L1 - 6.3. Wireshark Packet Operations

### Task 1 - Introduction

In this room, we will cover the fundamentals of packet analysis with Wireshark and investigate the event of interest at the packet-level. 

### Task 2 - Statistics | Summary

**Statistics:** Wireshark’s **Statistics** menu provides a quick overview of captured network traffic, including protocols, endpoints, conversations, and protocol-specific details such as DNS and DHCP. Security analysts use these statistics to understand traffic patterns, identify suspicious activity, and create investigation hypotheses before performing deeper packet analysis.

**Resolved Addresses:** Wireshark’s **Resolved Addresses** feature displays IP addresses and associated hostnames identified from DNS responses within the PCAP file. Analysts can use this information to quickly identify accessed resources, investigate suspicious domains, and evaluate network activity during security investigations. **"Statistics --> Resolved Addresses"** menu to view all resolved addresses by Wireshark.

![Wireshark - resolved addresses](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/38baec5d1f2fcdf85c0e1e2a78fe3bfe.png)

**Protocol Hierarchy:** Provides a breakdown of protocols, packet counts, and traffic percentages, helping analysts understand network activity, identify unusual services, and filter relevant traffic for investigation. "Statistics --> Protocol Hierarchy"

![Wireshark - protocol hierarchy](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/725ea0a97383aeee70ddfae49743cce1.png)

**Conversations:** Displays traffic exchanges between endpoints across Ethernet, IPv4, IPv6, TCP, and UDP, helping analysts identify communication relationships and investigate relevant network connections.

![Wireshark - conversations](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/c54cc40b174b5ee7540b063ae3b075ed.png)

**Endpoints:** Shows unique network devices and addresses (Ethernet, IPv4, IPv6, TCP, and UDP) within a capture file, helping analysts identify hosts of interest and optionally resolve MAC addresses to manufacturer names for easier analysis. "Statistics --> Endpoints"  

![Wireshark - endpoints](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/8971957ac8c031276167d110ce187d4e.png)

If you want to use Name resolution functionalities, you need to activate them through the **"Edit --> Preferences --> Name Resolution"**menu.  

![Wireshark - name resolution settings](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/f19928be2591fd6aa59550e0a96f7563.png)

Endpoint menu view with name resolution:

![Wireshark - name resolution view](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/fb672714d13bf9a40502134193102907.png)

MaxMind DB files and provide the database path to Wireshark by using the  "Edit --> Preferences --> Name Resolution --> MaxMind database directories" menu.  

![Wireshark - geoip details](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/5bac23950841825eef688ca87dcd63d6.png)

Endpoints and GeoIP view:

![Wireshark - geoip map view](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/4056095d90ec25260a5538f23649e057.png)

**Note: You need an active internet connection to view the GeoIP map. The lab machine doesn't have an active internet connection!**

**Answer the questions below**

> Investigate the resolved addresses. What is the IP address of the hostname starts with "bbc"?
> 

199.232.24.81 (Go to the Statistics menu, then click on Resolved Addresses.)

![image.png](SOC%20L1%20-%206%203%20Wireshark%20Packet%20Operations/image.png)

> What is the number of IPv4 conversations? 435 (Statics > conversations)
> 

![image.png](SOC%20L1%20-%206%203%20Wireshark%20Packet%20Operations/image%201.png)

> How many bytes (k) were transferred from the "Micro-St" MAC address?
> 

7474 (statistics > endpoints)

![image.png](SOC%20L1%20-%206%203%20Wireshark%20Packet%20Operations/image%202.png)

> What is the number of IP addresses linked with "Kansas City"? 4
> 

![image.png](SOC%20L1%20-%206%203%20Wireshark%20Packet%20Operations/image%203.png)

> Which IP address is linked with "Blicnet" AS Organisation? 188.246.82.7
> 

![image.png](SOC%20L1%20-%206%203%20Wireshark%20Packet%20Operations/image%204.png)

### Task 3 - Statistics | Protocol Details

**IPv4 and IPv6:** Provides separate statistics for IPv4 and IPv6 traffic, allowing analysts to filter, identify, and investigate events related to a specific IP version.   "Statistics --> IPvX Statistics" menu to view this info.

![Wireshark - ipv4 and ipv6 statistics](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/25a89e845d7d34586b4b633e8a091ac0.png)

**DNS:** Provides a detailed breakdown of DNS traffic, including queries, response codes, query types, and usage statistics, helping analysts identify DNS activity patterns and investigate suspicious communications.  **"Statistics --> DNS"** 

![Wireshark - dns statistics](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/0e395ce1c33dc355ca2468b13130fd48.png)

**HTTP:** Provides a breakdown of HTTP traffic, including request/response codes and original requests, helping analysts understand web activity and investigate potential security events.  "Statistics --> HTTP" 

![Wireshark - http statistics](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/6e73622f7521aba567b9c8b049c97284.png)

**Answer the questions below**

> What is the most used IPv4 destination address?
> 

10.100.1.33 (Statistics > IPv4 statistics > destinations and ports)

![image.png](SOC%20L1%20-%206%203%20Wireshark%20Packet%20Operations/image%205.png)

> What is the max service request-response time of the DNS packets?
> 

0.467897 (statistics > DNS > Service-stats > request response time)

![image.png](SOC%20L1%20-%206%203%20Wireshark%20Packet%20Operations/image%206.png)

> What is the number of HTTP Requests accomplished by "rad[.]msn[.]com?
> 

39 (statistics > http > requests )

![image.png](SOC%20L1%20-%206%203%20Wireshark%20Packet%20Operations/image%207.png)

### Task 4 - Packet Filtering | Principles

**Packet Filtering: T**here are two types of filters in Wireshark. While both use similar syntax, they are used for different purposes.  

| **Capture Filters** | This type of filter is used to save only a specific part of the traffic. It is set before capturing traffic and not changeable during the capture. |
| --- | --- |
| **Display Filters** | This type of filter is used to investigate packets by reducing the number of visible packets, and it is changeable during the capture |

**Capture Filter Syntax**

- **Scope:** host, net, port and portrange.
- **Direction:** src, dst, src or dst, src and dst,
- **Protocol:** ether, wlan, ip, ip6, arp, rarp, tcp and udp.
- **Sample filter to capture port 80 traffic:** `tcp port 80`

A quick reference is available under the **"Capture --> Capture Filters"** menu.

![Wireshark - capture filters](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/50a3e8a1cce46524f6de3ea14efd99e2.png)

**Display Filter Syntax**

- **Sample filter to capture port 80 traffic:** `tcp.port == 80` **"Analyse --> Display Filters"**

![Wireshark - display filters](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/aa2ca30ccfff2d7eba16d031f0ab1f38.png)

**Comparison Operators**

| **English** | **C-Like** | **Description** | **Example** |
| --- | --- | --- | --- |
| eq | == | Equal | `ip.src == 10.10.10.100` |
| ne | != | Not equal | `ip.src != 10.10.10.100` |
| gt | > | Greater than | `ip.ttl > 250` |
| lt | < | Less Than | `ip.ttl < 10` |
| ge | >= | Greater than or equal to | `ip.ttl >= 0xFA` |
| le | <= | Less than or equal to | `ip.ttl <= 0xA` |

**Logical Expressions**

| **English** | **C-Like** | **Description** | **Example** |
| --- | --- | --- | --- |
| and | && | Logical AND | `(ip.src == 10.10.10.100) AND (ip.src == 10.10.10.111)` |
| or | || | Logical OR | `(ip.src == 10.10.10.100) OR (ip.src == 10.10.10.111)` |
| not | ! | Logical NOT | `!(ip.src == 10.10.10.222)`
**Note:** Usage of `!=value` is deprecated; using it could provide inconsistent results. Using the `!(value)` style is suggested for more consistent results. |

**Packet Filter Toolbar**

- Packet filters are defined in lowercase.
- Packet filters have an autocomplete feature to break down protocol details, and each detail is represented by a "dot".
- Packet filters have a three-colour representation explained below.

| **Green** | Valid filter |
| --- | --- |
| **Red** | Invalid filter |
| **Yellow** | Warning filter. This filter works, but it is unreliable, and it is suggested to change it with a valid filter. |

![Wireshark - filter colours](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/98be05db82a2b7a2fd449c2155512f87.png)

Filter toolbar features are shown below.

![Wireshark - toolbar features](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/b929ceb69199b99071fa95ce11d8ca44.png)

### Task 5 - Packet Filtering | Protocol Filters

**Protocol Filters:**  Wireshark supports 3000 protocols and allows packet-level investigation by filtering the protocol fields. This task shows the creation and usage of filters against different protocol fields.

**IP Filters:** IP filters help analysts filter the traffic according to the IP level information from the packets (Network layer of the OSI model). This is one of the most commonly used filters in Wireshark. These filters filter network-level information like IP addresses, version, time to live, type of service, flags, and checksum values.

| Filter | Description |
| --- | --- |
| `ip` | Show all IP packets. |
| `ip.addr == 10.10.10.111` | Show all packets containing IP address 10.10.10.111. |
| `ip.addr == 10.10.10.0/24` | Show all packets containing IP addresses from 10.10.10.0/24 subnet. |
| `ip.src == 10.10.10.111` | Show all packets originated from 10.10.10.111 |
| `ip.dst == 10.10.10.111` | Show all packets sent to 10.10.10.111 |
| ip.addr **vs** ip.src/ip.dst | **Note:** The ip.addr filters the traffic without considering the packet direction. The ip.src/ip.dst filters the packet depending on the packet direction. |

![Wireshark - ip filters](https://cdn-images.tryhackme.com/user-uploads/66c44fd9733427ea1181ad58/room-content/66c44fd9733427ea1181ad58-1761586610914.gif)

**TCP and UDP Filters:** Enable analysts to filter transport-layer traffic based on details such as ports, sequence numbers, flags, timestamps, packet length, and protocol errors to investigate specific network communications. 

| **Filter** | **Description** | Filter | Expression |
| --- | --- | --- | --- |
| `tcp.port == 80` | Show all TCP packets with port 80 | `udp.port == 53` | Show all UDP packets with port 53 |
| `tcp.srcport == 1234` | Show all TCP packets originating from port 1234 | `udp.srcport == 1234` | Show all UDP packets originating from port 1234 |
| `tcp.dstport == 80` | Show all TCP packets sent to port 80 | `udp.dstport == 5353` | Show all UDP packets sent to port 5353 |

![Wireshark - tcp and udp filters](https://cdn-images.tryhackme.com/user-uploads/66c44fd9733427ea1181ad58/room-content/66c44fd9733427ea1181ad58-1761586612247.gif)

**Application Level Protocol Filters | HTTP and DNS**

| Filter | Description | Filter | Description |
| --- | --- | --- | --- |
| `http` | Show all HTTP packets | `dns` | Show all DNS packets |
| `http.response.code == 200` | Show all packets with HTTP response code "200" | `dns.flags.response == 0` | Show all DNS requests |
| `http.request.method == "GET"` | Show all HTTP GET requests | `dns.flags.response == 1` | Show all DNS responses |
| `http.request.method == "POST"` | Show all HTTP POST requests | `dns.qry.type == 1` | Show all DNS "A" records |

![Wireshark - http and dns filters](https://cdn-images.tryhackme.com/user-uploads/66c44fd9733427ea1181ad58/room-content/66c44fd9733427ea1181ad58-1761586610894.gif)

**Display Filter Expressions:** Provides a built-in filter builder that helps analysts create Wireshark display filters by showing available protocol fields, value types, and predefined options, making complex packet analysis easier. **"Analyse --> Display Filter Expression"**  

![Wireshark - display filter expressions](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/08c2f3592d0b286f784d14407206bee8.png)

**"View --> Coloring Rules"** menu to assign colours to highlight your display filter results.

**Answer the questions below**

> What is the number of IP packets? 81420
> 

![image.png](SOC%20L1%20-%206%203%20Wireshark%20Packet%20Operations/image%208.png)

> What is the number of packets with a "TTL value less than 10"?
> 

66(Analyse > display filter expression)

![image.png](SOC%20L1%20-%206%203%20Wireshark%20Packet%20Operations/image%209.png)

> What is the number of packets which uses "TCP port 4444"? 632
> 

![image.png](SOC%20L1%20-%206%203%20Wireshark%20Packet%20Operations/image%2010.png)

> What is the number of "HTTP GET" requests sent to port "80"? 527
> 

![image.png](SOC%20L1%20-%206%203%20Wireshark%20Packet%20Operations/image%2011.png)

> What is the number of type A DNS Queries? 51
> 

![image.png](SOC%20L1%20-%206%203%20Wireshark%20Packet%20Operations/image%2012.png)

### Task 6 - Advanced Filtering

**Filter: "contains"**

| **Filter** | **contains** |
| --- | --- |
| **Type** | Comparison Operator |
| **Description** | Search a value inside packets. It is case-sensitive and provides similar functionality to the "Find" option by focusing on a specific field. |
| **Example** | Find all "Apache" servers. |
| **Workflow** | List all HTTP packets where packets' "server" field contains the "Apache" keyword. |
| **Usage** | `http.server contains "Apache"` |

![Wireshark - contains operator](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/fb733f3af660c22a26d44e4087dc38a3.png)

**Filter: "matches"**

| Filter | **matches** |
| --- | --- |
| Type | Comparison Operator |
| Description | Search a pattern of a regular expression. It is case insensitive, and complex queries have a margin of error. |
| **Example** | Find all .php and .html pages. |
| Workflow | List all  HTTP packets where packets' "host" fields match keywords ".php" or ".html". |
| **Usage** | `http.host matches "\.(php|html)"` |

![Wireshark - matches operator](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/c7c03c7306f9965b97423f8431a944cb.png)

**Filter: "in"**

| Filter | **in** |
| --- | --- |
| Type | Set Membership |
| Description | Search a value or field inside of a specific scope/range. |
| Example | Find all packets that use ports 80, 443 or 8080. |
| Workflow | List all TCP packets where packets' "port" fields have values 80, 443 or 8080. |
| Usage | `tcp.port in {80 443 8080}` |

![Wireshark - in operator](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/db1cac52cf9ff629c21d104834cb689e.png)

**Filter: "upper"**

| Filter | **upper** |
| --- | --- |
| Type | Function |
| Description | Convert a string value to uppercase. |
| Example | Find all "APACHE" servers. |
| Workflow | Convert all  HTTP packets' "server" fields to uppercase and list packets that contain the "APACHE" keyword. |
| Usage | `upper(http.server) contains "APACHE"` |

![Wireshark - upper operator](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/289b8e6c53ab1adfd894874b7053de75.png)

**Filter: "lower"**

| Filter | **lower** |
| --- | --- |
| Type | Function |
| Description | Convert a string value to lowercase. |
| Example | Find all "apache" servers. |
| Workflow | Convert all  HTTP packets' "server" fields info to lowercase and list packets that contain the "apache" keyword. |
| **Usage** | `lower(http.server) contains "apache"` |

![Wireshark - lower operator](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/6cb5da0c3d4b10a3f29f15a193b9ab92.png)

**Filter: "string"**

| Filter | **string** |
| --- | --- |
| Type | Function |
| Description | Convert a non-string value to a string. |
| Example | Find all frames with odd numbers. |
| Workflow | Convert all "frame number" fields to string values, and list frames end with odd values. |
| Usage | `string(frame.number) matches "[13579]$"` |

![Wireshark - string operator](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/2f67a74f70e2f1a9acdbeee9bddd31d4.png)

**Bookmarks and Filtering Buttons:** Allow analysts to save frequently used or complex Wireshark filters as bookmarks or buttons, enabling quick reuse and improving investigation efficiency.

![Wireshark - bookmarks and filtering buttons](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/197e4e319adb4b8a70d7a4ca419bd52f.png)

Creating and using display filter buttons:

![Wireshark - creating a filter button](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/95212f1e231477a046950011715208ab.png)

**Profiles:** Allow analysts to create and switch between different Wireshark configurations, including filters, coloring rules, and preferences, making it easier to adapt the tool for different investigation scenarios. **"Edit --> Configuration Profiles"**menu or the**"lower right bottom of the status bar --> Profile"** 

![Wireshark - profiles](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/9254b0bb582c55723327550a68c9a11e.png)

**Answer the questions below**

> Find all Microsoft IIS servers. What is the number of packets that did not originate from "port 80"?
> 

21 (run the query: http.server contains "IIS" && !tcp.srcport == 80)

> Find all Microsoft IIS servers. What is the number of packets that have "version 7.5"?
> 

71 (run the query: http.server contains "IIS" and http.server matches "7.5”)

> What is the total number of packets that use ports 3333, 4444 or 9999?
> 

2235 ( run the query: tcp.port in {3333  4444  9999})

> What is the number of packets with "even TTL numbers"?
> 

77289  (run the query: string(ip.ttl) matches "[24680]$”)

> Change the profile to "Checksum Control". What is the number of "Bad TCP Checksum" packets? 34185
> 

![image.png](SOC%20L1%20-%206%203%20Wireshark%20Packet%20Operations/image%2013.png)

(then go analyse > display  filter expression)

![image.png](SOC%20L1%20-%206%203%20Wireshark%20Packet%20Operations/image%2014.png)

![image.png](SOC%20L1%20-%206%203%20Wireshark%20Packet%20Operations/image%2015.png)

> Use the existing filtering button to filter the traffic. What is the number of displayed packets? 261
> 

![image.png](SOC%20L1%20-%206%203%20Wireshark%20Packet%20Operations/image%2016.png)