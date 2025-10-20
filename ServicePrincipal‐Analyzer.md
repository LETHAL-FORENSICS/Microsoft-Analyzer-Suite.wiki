## TL;DR  
ServicePrincipal-Analyzer.ps1 is a PowerShell script utilized to simplify the analysis of Microsoft Service Principal Sign-In Logs extracted via [Microsoft-Extractor-Suite](https://github.com/invictus-ir/Microsoft-Extractor-Suite) by [Invictus-IR](https://www.invictus-ir.com/).  

Unlike interactive and non-interactive user sign-ins, service principal sign-ins don't involve a user (App-Only Context).  

Instead, they're sign-ins by any nonuser account, such as apps or service principals (except managed identity sign-in, which are in included only in the managed identity sign-in log). In these sign-ins, the app or service provides its own credential, such as a certificate or app secret to authenticate or access resources.

Microsoft Entra ID Protection can detect, investigate, and remediate workload identities to protect applications and service principals in addition to user identities. 

A workload identity is an identity that allows an application access to resources, sometimes in the context of a user. These workload identities differ from traditional user accounts as they: 

- Can’t perform multifactor authentication
- Often have no formal lifecycle process
- Need to store their credentials or secrets somewhere

These differences make workload identities harder to manage and put them at higher risk for compromise.  

<br>

> [!NOTE]
> Full risk details and risk-based access controls are available to [Microsoft Entra Workload ID Premium](https://www.microsoft.com/security/business/identity-access/microsoft-entra-workload-identities#office-StandaloneSKU-k3hubfz) customers; however, customers without the Microsoft Entra Workload ID Premium licenses still receive all detections with limited reporting details.  

<br>

![ServicePrincipal-Analyzer](https://github.com/LETHAL-FORENSICS/Microsoft-Analyzer-Suite/blob/f3ccc9ebd2f569813de20e9288fa50b3bdc5134d/Wiki/ServicePrincipal-Analyzer/01.png)  
**Fig 1:** ServicePrincipal-Analyzer  

![Hunt-View](https://github.com/LETHAL-FORENSICS/Microsoft-Analyzer-Suite/blob/0de9535e717f78c091b06d9575cac66bedeb25d2/Wiki/ServicePrincipal-Analyzer/02.png)  
**Fig 2:** Hunt.xlsx  

![Line-Chart](https://github.com/LETHAL-FORENSICS/Microsoft-Analyzer-Suite/blob/f3ccc9ebd2f569813de20e9288fa50b3bdc5134d/Wiki/ServicePrincipal-Analyzer/03.png)  
**Fig 3:** Successful Sign-Ins (Line Chart) for every single Enterprise Application  

![AppDisplayName-ApplicationType](https://github.com/LETHAL-FORENSICS/Microsoft-Analyzer-Suite/blob/0de9535e717f78c091b06d9575cac66bedeb25d2/Wiki/ServicePrincipal-Analyzer/04.png)  
**Fig 4:** AppDisplayName / ApplicationType (Stats)  

![CredentialKeyId](https://github.com/LETHAL-FORENSICS/Microsoft-Analyzer-Suite/blob/f3ccc9ebd2f569813de20e9288fa50b3bdc5134d/Wiki/ServicePrincipal-Analyzer/05.png)  
**Fig 5:** CredentialKeyId (Stats)  

![ServicePrincipalName](https://github.com/LETHAL-FORENSICS/Microsoft-Analyzer-Suite/blob/f3ccc9ebd2f569813de20e9288fa50b3bdc5134d/Wiki/ServicePrincipal-Analyzer/06.png)  
**Fig 6:** ServicePrincipalname (Stats)  

![ServicePrincipalName-CredentialKeyId](https://github.com/LETHAL-FORENSICS/Microsoft-Analyzer-Suite/blob/f3ccc9ebd2f569813de20e9288fa50b3bdc5134d/Wiki/ServicePrincipal-Analyzer/07.png)  
**Fig 7:** ServicePrincipalName / CredentialKeyId (Stats)  &#8594; Number of Credentials  

![MessageBox](https://github.com/LETHAL-FORENSICS/Microsoft-Analyzer-Suite/blob/f3ccc9ebd2f569813de20e9288fa50b3bdc5134d/Wiki/ServicePrincipal-Analyzer/08.png)  
**Fig 8:** MessageBox  

## Links  
[What are service principal sign-ins in Microsoft Entra?](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-service-principal-sign-ins)  
[What are workload identities?](https://learn.microsoft.com/en-us/entra/workload-id/workload-identities-overview)  
[Securing workload Identities](https://learn.microsoft.com/en-us/entra/id-protection/concept-workload-identity-risk)  
[Frequently asked questions about Microsoft Entra Workload ID](https://learn.microsoft.com/en-us/entra/workload-id/workload-identities-faqs)  
[Get-MgBetaAuditLogSignIn](https://learn.microsoft.com/nb-no/graph/api/resources/signin?view=graph-rest-beta)  
[Sign-In Resource Type (Properties)](https://learn.microsoft.com/nb-no/graph/api/resources/signin?view=graph-rest-beta)  