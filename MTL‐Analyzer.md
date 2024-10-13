## TL;DR  
MTL-Analyzer.ps1 is a PowerShell script utilized to simplify the analysis of M365 Message Trace Logs extracted via [Microsoft-Extractor-Suite](https://github.com/invictus-ir/Microsoft-Extractor-Suite) by [Invictus-IR](https://www.invictus-ir.com/). Message Trace Logs are useful for identifying suspicious messages sent by attackers from compromised accounts, and can also aid in identifying initial phishing emails.  

<br>

> [!NOTE]
> Single User Audit only.

<br> 

![MTL-Analyzer](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/b17f597aa4b39e856f6158d79fbdc1b532fb1ad3/Wiki/MTL-Analyzer/01.jpg)  
**Fig 1:** MTL-Analyzer

![Hunt-View](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/main/Wiki/MTL-Analyzer/02.png)  
**Fig 2:** Hunt.xlsx - Filter column 'Country Name' or 'ASN' by Color &#8594; Filter by Cell Color 'Red'

![ASN](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/main/Wiki/MTL-Analyzer/03.png)  
**Fig 3:** ASN (Stats) w/ ASN Blacklisting and ASN Whitelisting

![Country](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/main/Wiki/MTL-Analyzer/04.png)  
**Fig 4:** Country (Stats)

![FromIP](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/main/Wiki/MTL-Analyzer/05.png)  
**Fig 5:** FromIP (Stats)

![Status](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/main/Wiki/MTL-Analyzer/06.png)  
**Fig 6:** Delivery Status (Stats)

## Delivery Status

| Name  | Description |
| -- | -- |
| Delivered | The message was successfully delivered to the intended destination. |
| Expanded | A distribution group recipient was expanded before delivery to the individual members of the group. |
| Failed | The message wasn't delivered. |
| FilteredAsSpam | The message was identified as spam, and was rejected or blocked (not quarantined). |
| Pending | Delivery of the message is being attempted or reattempted. |
| Quarantined | The message was quarantined (as spam, bulk mail, or phishing). |
| Resolved | The message was redirected to a new recipient address based on an Active Directory look up. When this event happens, the original recipient address is listed in a separate row in the message trace along with the final delivery status for the message. |

![Subject-Status](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/b17f597aa4b39e856f6158d79fbdc1b532fb1ad3/Wiki/MTL-Analyzer/07.png)  
**Fig 7:** Subject / Delivery Status - Outbound (Stats) &#8594; Outgoing Spam

![Outbound-Messages](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/main/Wiki/MTL-Analyzer/08.png)  
**Fig 8:** Outbound Messages (Line Chart)

![GeoIP-Mapping](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/b17f597aa4b39e856f6158d79fbdc1b532fb1ad3/Wiki/MTL-Analyzer/09.png)  
**Fig 9:** GeoIP-Mapping w/ IPinfo CLI ('Map-All.txt')

![MessageBox](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/b17f597aa4b39e856f6158d79fbdc1b532fb1ad3/Wiki/MTL-Analyzer/10.png)  
**Fig 10:** MessageBox

## Links  
[Microsft-Extractor-Suite: Get-MessageTraceLog](https://microsoft-365-extractor-suite.readthedocs.io/en/latest/functionality/MessageTraceLog.html)  
[Get-MessageTrace](https://learn.microsoft.com/en-us/powershell/module/exchange/get-messagetrace?view=exchange-ps)  
[Message trace in the new Exchange admin center in Exchange Online](https://learn.microsoft.com/en-us/exchange/monitoring/trace-an-email-message/message-trace-modern-eac)  
