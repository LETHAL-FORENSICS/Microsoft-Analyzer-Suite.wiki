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
6.) Specify App-only access for authentication and authorization when using Microsoft-Extractor-Suite functions  

`Get-RiskyDetections -Application`  


**Helpful Commands**  

List Certificate(s) for 'Invictus_IR-App'  
```powershell
Get-ChildItem -Path "Cert:\CurrentUser\My" | Where-Object {$_.Subject -match "CN=Invictus_IR-App"} | Select-Object Thumbprint,Subject,NotBefore,NotAfter,FriendlyName | Sort-Object NotBefore
```  

Delete Self-Signed Certificate from Current User Certificate Store  
```powershell
Get-ChildItem -Path "Cert:\CurrentUser\My" | Where-Object {$_.Subject -match "CN=Invictus_IR-App"} | Where-Object {$_.Thumbprint -match "<Thumbprint>"} | Remove-Item
```  

Authenticate w/ Certificate  
```powershell
Connect-MgGraph -TenantId "<TenantId>" -AppId "<AppId>" -CertificateThumbprint "<CertificateThumbprint>"`  
```

Export the generated certificate with a private key to a password protected PFX file  
```powershell
$CertPassword = ConvertTo-SecureString -String "<CertPassword>" -Force -AsPlainText  
```
```powershell
Export-PfxCertificate -Cert "Cert:\CurrentUser\My\<CertificateThumbprint>" -FilePath "$env:USERPROFILE\Desktop\Invictus_IR-App.pfx" -Password $CertPassword | Out-Null
```  

Add PFX file to the Certificate Store on a different computer  
```powershell
$CertPassword = ConvertTo-SecureString -String "<CertPassword>" -Force -AsPlainText  
``` 
```powershell
Import-PfxCertificate -FilePath "$env:USERPROFILE\Desktop\Invictus_IR-App.pfx" -CertStoreLocation Cert:\CurrentUser\My -Password $CertPassword
```  

## Updater.ps1

**TL;DR**  
Automated Installer/Updater for the Microsoft-Analyzer-Suite.  

`.\Updater.ps1`  

![Updater](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/630dc2bec5b66481b6a51951ba6277fe9db26eec/Wiki/Helper-Scripts/03.png)  
**Fig 3:** Update all dependencies for Microsoft-Extractor-Suite and Microsoft-Analyzer-Suite :muscle:  
