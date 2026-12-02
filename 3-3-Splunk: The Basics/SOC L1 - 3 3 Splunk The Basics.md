# SOC/L1 - 3.3. Splunk: The Basics

#### **Splunk: The Basics**

#### **1 - Introduction**

Splunk is a platform for collecting, storing, and analysing machine data. It provides various tools for analysing data, including search, correlation, and visualisation. It is a powerful tool that organisations of all sizes can use to improve their IT operations and security posture.

Splunk is one of the leading SIEM solutions in the market. It allows users to collect, analyze, and correlate network and machine logs in real time. In this room, we will explore the basics of Splunk and its functionalities, and how it provides better visibility of network activities and helps speed up detection.

#### 2 **- Splunk Components**

Splunk has three main components: Forwarder, Indexer, and Search Head. These components work together to help us search and analyze the data. These components are explained below:

![Splunk components](https://tryhackme-images.s3.amazonaws.com/user-uploads/5e8dd9a4a45e18443162feab/room-content/cc8fd73eaca524b34ca4dc5e17771997.png)

**1. Splunk Forwarder** is a lightweight agent installed on the endpoint intended to be monitored, and its main task is to collect the data and send it to the Splunk instance. It does not affect the endpoint's performance as it takes a few resources to process. Some of the key data sources are:

- Web server generating web traffic.
- Windows machine generating Windows Event Logs, PowerShell, and Sysmon data.
- Linux host generating host-centric logs.
- Database generating DB connection requests, responses, and errors.

![Splunk Forwarder](https://tryhackme-images.s3.amazonaws.com/user-uploads/5e8dd9a4a45e18443162feab/room-content/2369fa2efc856b793f1ecbf415681d4d.png)

The forwarder collects the data from the log sources and sends it to the Splunk Indexer.

**2. Splunk Indexer** plays the main role in processing the data it receives from forwarders. It parses and normalizes the data into field-value pairs, categorizes it, and stores the results as events, making the processed data easy to search and analyze.

![Splunk Indexer](https://tryhackme-images.s3.amazonaws.com/user-uploads/5e8dd9a4a45e18443162feab/room-content/e699eaa9af523513e9c6a6ab8aaaa6a2.png)

Now, the data, which is normalized and stored by the indexer, can be searched by the Search Head, as explained below.

**3. Search Head:** Splunk Search Head is the place within the **Search & Reporting App** where users can search the indexed logs, as shown below. The searches are done using the **SPL** (Search Processing Language), a powerful query language for searching indexed data. When the user performs a search, the request is sent to the indexer, and the relevant events are returned as field-value pairs.

![Image showing Splunk Search Head](https://tryhackme-images.s3.amazonaws.com/user-uploads/5e8dd9a4a45e18443162feab/room-content/0f7738f88ca807d1edf2ac7d84f6951c.png)

The Search Head also allows you to transform results into presentable tables and visualizations such as pie, bar, and column charts, as shown below:

![Image showing the Visualization tab](https://tryhackme-images.s3.amazonaws.com/user-uploads/5e8dd9a4a45e18443162feab/room-content/ce38f9780efac6e22af23c2574367255.png)

> Which component is used to collect and send data over the Splunk instance? Forwarder
> 

#### **4 - Navigating Splunk**

When you access Splunk, you will see the default **home screen** as shown below:

![An image showing the Splunk Interface](https://tryhackme-images.s3.amazonaws.com/user-uploads/5e8dd9a4a45e18443162feab/room-content/3880f2e7938460c3aab5da62d622ceac.png)

Let's look at each section of this home screen.

**Splunk Bar:** The top panel is the **Splunk Bar** as shown below:

![An image showing the Splunk Bar](https://assets.tryhackme.com/additional/splunk-overview/splunk-bar.png)

In the Splunk Bar, we have the following options available:

- **Messages:** View system-level notifications and messages.
- **Settings:** Configure Splunk instance settings.
- **Activity:** Review the progress of search jobs and processes.
- **Help:** View tutorials and documentation.
- **Find:** Search across the App.

The Splunk Bar, allows users to switch between installed Splunk apps instead of using the Apps panel.

**Apps Panel:** Next is the **Apps Panel**. This panel shows the apps installed for the Splunk instance. The default app for every Splunk installation is **Search & Reporting**.

![An image showing the App Panel](https://assets.tryhackme.com/additional/splunk-overview/splunk-apps-panel.png)

You can also switch between the Splunk Apps directly from the Splunk Bar, as shown below, without using the Apps Panel.

![Shows App Bar](https://assets.tryhackme.com/additional/splunk-overview/splunk-bar2.png)

**Explore Splunk:** The next section is **Explore Splunk** . This panel contains quick links to add data to the Splunk instance, add new Splunk apps, and access the Splunk documentation.

![An image showing the option to add data, access documentation, and add new Splunk apps](https://assets.tryhackme.com/additional/splunk-overview/explore-splunk.png)

**Splunk Dashboard:** The last section is the **Home Dashboard**. By default, no dashboards are displayed. You can choose from a range of dashboards readily available within your Splunk instance. You can select a dashboard from the dropdown menu or by visiting the **dashboards listing page**.

![An image showing the Splunk dashboard](https://assets.tryhackme.com/additional/splunk-overview/splunk-add-dashboard.gif)

You can also create dashboards and add them to the Home Dashboard. The dashboards you create can be viewed separately from the other dashboards by clicking on the **Yours** tab.

> In the Add Data tab, which option is used to collect data from files and ports? Monitor
> 

#### **5 - Adding Data**

To upload the data successfully, you must follow five steps, which are explained below:

1. **Select Source:** Choose the Log file and the data source.
2. **Select Source Type:** Select what type of logs are being ingested, e.g, JSON, syslog.
3. **Input Settings:** Select the index where these logs will be dumped and the HOSTNAME to be associated with the logs.
4. **Review:** Review all the configurations.
5. **Done:** Complete the upload. Your data will be uploaded successfully and ready to be analyzed.

> Upload the data attached to this task and create an index "VPN_Logs". How many events are present in the log file? 2862
> 

![image.png](SOC%20L1%20-%203%203%20Splunk%20The%20Basics/image.png)

> How many log events are captured by the user Maleena? 60
> 

![image.png](SOC%20L1%20-%203%203%20Splunk%20The%20Basics/image%201.png)

> What is the username associated with IP 107.14.182.38? Smith
> 

![image.png](SOC%20L1%20-%203%203%20Splunk%20The%20Basics/image%202.png)

searchsource="VPN-logs-1663593355154.json" Source_ip="107.14.182.38”

> What is the number of events that originated from all countries except France?
> 

2814

![image.png](SOC%20L1%20-%203%203%20Splunk%20The%20Basics/image%203.png)

search: source="VPN-logs-1663593355154.json" NOT Source_Country=France

> How many VPN events were associated with the IP 107.3.206.58? 14
> 

![image.png](SOC%20L1%20-%203%203%20Splunk%20The%20Basics/image%204.png)

source="VPN-logs-1663593355154.json" Source_ip="107.3.206.58”