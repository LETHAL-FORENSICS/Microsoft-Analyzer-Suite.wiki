## TL;DR  
TransportRules-Analyzer.ps1 is a simple PowerShell script utilized to beautify the transport rules information extracted via [Microsoft-Extractor-Suite](https://github.com/invictus-ir/Microsoft-Extractor-Suite) by [Invictus-IR](https://www.invictus-ir.com/).  

Transport Rules (or mail flow rules) are similar to the Inbox Rules. The main difference is that the Transport Rule take action on messages while they're in transit, and not after the message is delivered to the mailbox. An adversary or insider threat may create/modify a transport rule to exfiltrate data or evade defenses.  

<br>  

![TransportRules-Analyzer](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/eba59c23a51009cb0732551a78e972dabd2a4ebb/Wiki/TransportRules-Analyzer/01.png)  
**Fig 1:** TransportRules-Analyzer  

<br>  

> [!NOTE] 
A transport rule  is configured on the entire email flow of an organization and can only be configured by users with administrative roles/permissions. Its is a set of policies that allow organizations to apply specific actions and conditions to incoming or outgoing email messages.  

## Links  
[Transport Rules (Mail Flow Rules) in Exchange Online](https://learn.microsoft.com/en-us/exchange/security-and-compliance/mail-flow-rules/mail-flow-rules)  
[Mastering Email Forwarding Rules in Microsoft 365](https://invictus-ir.medium.com/email-forwarding-rules-in-microsoft-365-295fcb63d4fb)  
[Get-Transport](https://learn.microsoft.com/en-us/powershell/module/exchange/get-transportrule?view=exchange-ps)  
[New-TransportRule](https://learn.microsoft.com/en-us/powershell/module/exchange/new-transportrule?view=exchange-ps&viewFallbackFrom=ex-change-ps)  
[Set-TransportRules](https://learn.microsoft.com/en-us/powershell/module/exchange/set-transportrule?view=exchange-ps)  