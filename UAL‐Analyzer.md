## TL;DR  
UAL-Analyzer.ps1 is a PowerShell script utilized to simplify the analysis of Microsoft 365 Unified Audit Logs (UAL) extracted via [Microsoft-Extractor-Suite](https://github.com/invictus-ir/Microsoft-Extractor-Suite) by [Invictus-IR](https://www.invictus-ir.com/).  

<br>

> [!NOTE]
> Single User Audit only.

<br>

**Features:**
- Beautified Excel Sheets w/ Conditional Formatting  
- Data Enrichment w/ [IP Intelligence](https://ipinfo.io/products/ip-geolocation-api)  
- Data Enrichment w/ [Microsoft First Party App Name Lookup](https://github.com/merill/microsoft-info/blob/main/_info/MicrosoftApps.csv)
- (Enterprise) Application Blacklist  
- ASN Blacklist  
- Country Blacklist  
- UserAgent Blacklist
- Multiple Statistics (e.g. ASN, ClientIP, ClientInfoString) and Line Charts  
- GeoIP Mapping  
- Detects Suspicious Operations (e.g. Inbox Rules, Transport Rules, etc.)  
- Suspicious SessionIds and Sessions Duration
- Find-AiTMSuspiciousUserLogin via Timespan operator (Special thanks to [Frank Lindenblatt](https://github.com/Flittermelint))
- Mailbox Auditing (e.g. MailItemsAccessed)  
- SharePoint Auditing  
- and much more  

<br>

**Dependencies:**  
- Create your free IPinfo account (Access Token required)  
  [https://ipinfo.io/signup?ref=cli](https://ipinfo.io/signup?ref=cli)  

- ImportExcel (PowerShell Module)  
  https://github.com/dfinke/ImportExcel  

- IPinfo CLI (Standalone Binary)  
  https://github.com/ipinfo/cli  

- xsv (Standalone Binary)  
  https://github.com/BurntSushi/xsv

<br>

![File-Browser](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/c7023e8e588707e5120f2459dc8519ee36d7756f/Wiki/UAL-Analyzer/01.png)  
**Fig 1:** Select your 'UAL-Combined.csv' file

![UAL-Analyzer-1](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/2861f02e023ca1e79392d4526d710793ddeccc63/Wiki/UAL-Analyzer/02.png)  
**Fig 2:** UAL-Analyzer #1 (PowerShell 7)  

![UAL-Analyzer-2](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/c7023e8e588707e5120f2459dc8519ee36d7756f/Wiki/UAL-Analyzer/03.png)  
**Fig 3:** UAL-Analyzer #2 (PowerShell 5.1)  

![GeoIP-Mapping](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/c7023e8e588707e5120f2459dc8519ee36d7756f/Wiki/UAL-Analyzer/04.png)  
**Fig 4:** GeoIP-Mapping w/ IPinfo CLI ('Map_Authenticated-Operations.txt')  

![VPN-Services](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/c7023e8e588707e5120f2459dc8519ee36d7756f/Wiki/UAL-Analyzer/05.png)  
**Fig 5:** Check 'Summary.txt' to spot new VPN-Services  

![Hunt-View](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/c7023e8e588707e5120f2459dc8519ee36d7756f/Wiki/UAL-Analyzer/06.png)  
**Fig 6:** Hunt.xlsx - Filter column 'Country Name' or 'ASN' by Color &#8594; Filter by Cell Color 'Red'  

![Stats](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/c7023e8e588707e5120f2459dc8519ee36d7756f/Wiki/UAL-Analyzer/07.png)  
**Fig 7:** Stats  

![ClientIP-Stats](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/c7023e8e588707e5120f2459dc8519ee36d7756f/Wiki/UAL-Analyzer/08.png)  
**Fig 8:** ClientIP (Stats)  

![ASN-Stats](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/c7023e8e588707e5120f2459dc8519ee36d7756f/Wiki/UAL-Analyzer/09.png)  
**Fig 9:** ASN (Stats)  &#8594; Colorize your findings to track adversary activity

![ClientInfoString-Stats](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/9623ad9314fef3cf320059c36ff14bea0e993838/Wiki/UAL-Analyzer/10.png)  
**Fig 10:** ClientInfoString (Stats) &#8594; 'Client=OWA;Action=ViaProxy' and 'Client=WebServices;eM Client'  

![UserAgent-Stats](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/main/Wiki/UAL-Analyzer/11.png)  
**Fig 11:** UserAgent (Stats)  

![Suspicious-SessionIds](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/a096e0d0bbcafce0a96b4b14f5a584d98cb93d97/Wiki/UAL-Analyzer/12.png)  
**Fig 12:** Suspicious SessionIds 

![SessionIds-Duration](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/a096e0d0bbcafce0a96b4b14f5a584d98cb93d97/Wiki/UAL-Analyzer/13.png)  
**Fig 13:** SessionIds Duration 

![SuspiciousTimespan](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/a096e0d0bbcafce0a96b4b14f5a584d98cb93d97/Wiki/UAL-Analyzer/14.png)  
**Fig 14:** Detect consecutive user logins from different ClientIPs and ASN which occur within about 30 seconds

![Operations](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/a096e0d0bbcafce0a96b4b14f5a584d98cb93d97/Wiki/UAL-Analyzer/15.png)  
**Fig 15:** Operations (Line Chart) &#8594; Helps you to identify anomalies!  

![MailItemsAccessed-AppId](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/a096e0d0bbcafce0a96b4b14f5a584d98cb93d97/Wiki/UAL-Analyzer/16.png)  
**Fig 16:** Investigating Mailbox Synchronization (MailItemsAcessed by ApplicationId &#8594; Count by InternetMessageId)

![MessageBox](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/a096e0d0bbcafce0a96b4b14f5a584d98cb93d97/Wiki/UAL-Analyzer/17.png)  
**Fig 17:** MessageBox &#8594; Wake up! ;-)  
