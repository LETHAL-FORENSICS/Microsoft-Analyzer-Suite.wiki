## TL;DR  
ADSignInLogsGraph-Analyzer.ps1 is a PowerShell script utilized to simplify the analysis of the Microsoft Entra ID Sign-In Logs extracted via [Microsoft-Extractor-Suite](https://github.com/invictus-ir/Microsoft-Extractor-Suite) by [Invictus-IR](https://www.invictus-ir.com/). 

**Features:**
- Beautified Excel Output Files w/ Conditional Formatting  
- Data Enrichment w/ IP Intelligence (e.g. adding the missing 'OrgName')  
- (Enterprise) Application Blacklist  
- ASN Blacklist (VPN-Services)  
- Country Blacklist  
- Multiple Statistics and Line Charts  
- GeoIP Mapping (for all steps of Authentication and Conditional Access)  
- Analytics (e.g. Adversary-in-the-Middle (AiTM) detection, Device Code authentication, Brute Force, Very Risky Authentication, etc.)  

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

![File-Browser](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/3b4184f507a90be4402843c7a4989068c620d5e7/Wiki/ADSignInLogsGraph-Analyzer/01.png)  
**Fig 1:** Select your 'SignInLogs-Combined.json' file

![ADSignInLogsGraph-Analyzer](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/3b4184f507a90be4402843c7a4989068c620d5e7/Wiki/ADSignInLogsGraph-Analyzer/02.png)  
**Fig 2:** ADSignInLogsGraph-Analyzer   

![GeoIP-Mapping](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/3b4184f507a90be4402843c7a4989068c620d5e7/Wiki/ADSignInLogsGraph-Analyzer/03.png)  
**Fig 3:** GeoIP-Mapping w/ IPinfo CLI &#8594; [Sign up for free](https://ipinfo.io/signup?ref=cli)  

![VPN-Services](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/3b4184f507a90be4402843c7a4989068c620d5e7/Wiki/ADSignInLogsGraph-Analyzer/04.png)  
**Fig 4:** Check 'Summary.txt' to spot new VPN-Services  

![Hunt-View](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/3b4184f507a90be4402843c7a4989068c620d5e7/Wiki/ADSignInLogsGraph-Analyzer/05.png)  
**Fig 5:** Hunt.xlsx - Filter column 'ASN' by Color &#8594; Filter by Cell Color 'Red'  

![Stats-Everywhere](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/3b4184f507a90be4402843c7a4989068c620d5e7/Wiki/ADSignInLogsGraph-Analyzer/06.png)  
**Fig 6:** Woody and Buzz Lightyear: Stats Everywhere!  

![ASN-Stats](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/3b4184f507a90be4402843c7a4989068c620d5e7/Wiki/ADSignInLogsGraph-Analyzer/07.png)  
**Fig 7:** ASN (Stats)  

![IpAddress-Stats](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/3b4184f507a90be4402843c7a4989068c620d5e7/Wiki/ADSignInLogsGraph-Analyzer/08.png)  
**Fig 8:** IpAddress (Stats)  

![ClientAppUsed-Stats](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/3b4184f507a90be4402843c7a4989068c620d5e7/Wiki/ADSignInLogsGraph-Analyzer/09.png)  
**Fig 9:** ClientAppUsed (Stats)  

![MessageBox](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/3b4184f507a90be4402843c7a4989068c620d5e7/Wiki/ADSignInLogsGraph-Analyzer/10.png)  
**Fig 10:** MessageBox &#8594; Wake up!  

<br>

> [!NOTE] 
You must have a Microsoft Entra ID P1 or P2 license to download sign-in logs using the Microsoft Graph API.  