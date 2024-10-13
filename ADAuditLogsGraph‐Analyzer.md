## TL;DR  
ADAuditLogsGraph-Analyzer.ps1 is a PowerShell script utilized to simplify the analysis of Microsoft Entra Audit Logs extracted via [Microsoft-Extractor-Suite](https://github.com/invictus-ir/Microsoft-Extractor-Suite) by [Invictus-IR](https://www.invictus-ir.com/).  

Microsoft Entra Audit Logs (previously AD Audit Logs) are found at the tenant layer and include the history of all logged events (e.g. changes to applications, groups, users, and licenses) executed within a particular tenant.

Microsoft Entra Audit Logs play a crucial role in detecting and mitigating various security threats in your Microsoft Entra ID environment (e.g. Account Compromise, Role Escalation, Group Membership Changes, Configuration Changes, Malicious Application Activities, User Deletion or Suspension, License Assignment, etc.).

<br>

![ADAuditLogsGraph-Analyzer](Link01)  
**Fig 1:** ADAuditLogsGraph-Analyzer  

![Hunt-View](Link02)  
**Fig 2:** Hunt.xlsx - Filter column 'Activity', 'Country Name' or 'ASN' by Color &#8594; Filter by Cell Color 'Red'

<br>

> [!NOTE]
> Always filter columns 'Initiated By (UPN)' and 'TargetResources (UPN)' by your UPN of interest.

<br>

![ActivityDisplayName](Link03)  
**Fig 3:** Activity (Stats)  

![StatusReason](Link04)  
**Fig 4:** StatusReason (Stats)  

![ASN](Link05)  
**Fig 5:** ASN (Stats) w/ ASN Blacklisting and ASN Whitelisting  

![Country](Link06)  
**Fig 6:** Country (Stats)  

![User-Agent](Link07)  
**Fig 7:** User-Agent (Stats)  

![GeoIP-Mapping](Link08)  
**Fig 8:** GeoIP-Mapping w/ IPinfo CLI ('Map.txt')  

![MessageBox](Link09)  
**Fig 9:** MessageBox 

## Links  
[What are Microsoft Entra audit logs?](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-audit-logs)  
[Microsoft Entra audit log categories and activities](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/reference-audit-activities)  