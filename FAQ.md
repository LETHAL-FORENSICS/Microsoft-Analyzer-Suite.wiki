# Frequently Asked Questions (FAQ) 

- [Frequently Asked Questions (FAQ)](#frequently-asked-questions-faq)
  - [How can I verify the digital signature of a script file?](#how-can-i-verify-the-digital-signature-of-a-script-file)
  - [How can I check a suspicious IP address?](#how-can-i-check-a-suspicious-ip-address)

<a name="how-can-i-verify-the-digital-signature"></a>
## How can I verify the digital signature of a script file?
  
All PowerShell scripts of the Microsoft-Analyzer-Suite are digitally signed with a valid code signing certificate.  

You can check the code signature of a script file on Windows with following PowerShell command: 
```powershell
Get-AuthenticodeSignature -FilePath "C:\Tools\Microsoft-Analyzer-Suite\UAL-Analyzer.ps1"
```
You can check the code signatures of all script files with following PowerShell command:
```powershell
Get-ChildItem -Path "C:\Microsoft-Analyzer-Suite" | Where-Object {$_.Extension -eq ".ps1"} | Get-AuthenticodeSignature
```
<a name="how-can-i-check-a-suspicious-ip-address"></a>
## How can I check a suspicious IP address?

Here is a list of websites/services recommended for VPN & Proxy detection during M365 investigations:  
- [IPinfo.io](https://ipinfo.io/)
- [SPUR - Context Search](https://spur.us/context-api/) &#8594; [Sign up](https://app.spur.us/start/create-account)
 - [IP2Proxy](https://www.ip2proxy.com/)
 - [VPNAPI.io](https://vpnapi.io/)
 - [AbuseIPDB](https://www.abuseipdb.com/)
 - [Scamalytics](https://scamalytics.com/)
 - [VirusTotal](https://www.virustotal.com/gui/home/search)

