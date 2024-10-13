## TL;DR  
ADAuditLogsGraph-Analyzer.ps1 is a PowerShell script utilized to simplify the analysis of Microsoft Entra Audit Logs extracted via [Microsoft-Extractor-Suite](https://github.com/invictus-ir/Microsoft-Extractor-Suite) by [Invictus-IR](https://www.invictus-ir.com/).  

Microsoft Entra Audit Logs (previously AD Audit Logs) are found at the tenant layer and include the history of all logged events (e.g. changes to applications, groups, users, and licenses) executed within a particular tenant.

Microsoft Entra Audit Logs play a crucial role in detecting and mitigating various security threats in your Microsoft Entra ID environment (e.g. Account Compromise, Role Escalation, Group Membership Changes, Configuration Changes, Malicious Application Activities, User Deletion or Suspension, License Assignment, etc.).

<br>

![ADAuditLogsGraph-Analyzer](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/92b1ead71727f65fa1791fbf38d2970f07adfe58/Wiki/ADAuditLogsGraph-Analyzer/01.png)  
**Fig 1:** ADAuditLogsGraph-Analyzer  

![Hunt-View](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/92b1ead71727f65fa1791fbf38d2970f07adfe58/Wiki/ADAuditLogsGraph-Analyzer/02.png)  
**Fig 2:** Hunt.xlsx - Filter column 'Activity', 'Country Name' or 'ASN' by Color &#8594; Filter by Cell Color 'Red'

<br>

> [!NOTE]
> Always filter columns 'Initiated By (UPN)' and 'TargetResources (UPN)' by your UPN of interest.

<br>

![ActivityDisplayName](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/92b1ead71727f65fa1791fbf38d2970f07adfe58/Wiki/ADAuditLogsGraph-Analyzer/03.png)  
**Fig 3:** Activity (Stats)  

![StatusReason](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/92b1ead71727f65fa1791fbf38d2970f07adfe58/Wiki/ADAuditLogsGraph-Analyzer/04.png)  
**Fig 4:** StatusReason (Stats)  

![ASN](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/92b1ead71727f65fa1791fbf38d2970f07adfe58/Wiki/ADAuditLogsGraph-Analyzer/05.png)  
**Fig 5:** ASN (Stats) w/ ASN Blacklisting and ASN Whitelisting  

![Country](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/92b1ead71727f65fa1791fbf38d2970f07adfe58/Wiki/ADAuditLogsGraph-Analyzer/06.png)  
**Fig 6:** Country (Stats)  

![User-Agent](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/92b1ead71727f65fa1791fbf38d2970f07adfe58/Wiki/ADAuditLogsGraph-Analyzer/07.png)  
**Fig 7:** User-Agent (Stats)  

![GeoIP-Mapping](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/92b1ead71727f65fa1791fbf38d2970f07adfe58/Wiki/ADAuditLogsGraph-Analyzer/08.png)  
**Fig 8:** GeoIP-Mapping w/ IPinfo CLI ('Map.txt')  

![MessageBox](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/92b1ead71727f65fa1791fbf38d2970f07adfe58/Wiki/ADAuditLogsGraph-Analyzer/09.png)  
**Fig 9:** MessageBox 

## Links  
[What are Microsoft Entra audit logs?](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-audit-logs)  
[Microsoft Entra audit log categories and activities](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/reference-audit-activities)  