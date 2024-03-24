## Create-Certificate.ps1

**TL;DR**  
Automated Creation of Self-Signed Certificate for using Microsoft-Extractor-Suite via Graph API.    

1.) Register an application with Microsoft Entra ID (e.g. Invictus_IR-App)  
2.) Create self-signed certificate  

`.\Create-Certificate.ps1`  

![Case-Number](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/d5ef3ecaeb8b64a2a6bcf9df7a77458a47f34edb/Wiki/Helper-Scripts/01.png)  
**Fig 1:** Enter Case Number (or Company Name)  

![Create-Certificate](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/d5ef3ecaeb8b64a2a6bcf9df7a77458a47f34edb/Wiki/Helper-Scripts/02.png)  
**Fig 2:** Generating Self-Signed Certificate for Microsoft Graph API  

3.) Upload public certificate (e.g. Invictus_IR-App.cer)  
4.) Add API permissions (e.g. IdentityRiskEvent.Read.All, AuditLogsQuery.Read.All, etc.)  
5.) Request permissions &#8594; Grant admin consent for your application  
6.) Specify App-only access for authentication and authorization when using Microsoft-Extractor-Suite functions.

`Get-RiskyDetections -Application`  

## Updater.ps1
Coming soon.