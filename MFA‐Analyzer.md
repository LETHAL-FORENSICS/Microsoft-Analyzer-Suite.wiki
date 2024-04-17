## TL;DR  
MFA-Analyzer.ps1 is a PowerShell script utilized to simplify the analysis of the MFA status of all users extracted via [Microsoft-Extractor-Suite](https://github.com/invictus-ir/Microsoft-Extractor-Suite) by [Invictus-IR](https://www.invictus-ir.com/).  

![MFA-Analyzer](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/a5df20c7ccb6ddedd16a7566ec89a96d23e32ca4/Wiki/MFA-Analyzer/01.png)  
**Fig 1:** MFA-Analyzer (Microsoft 365 Developer Tenant)  

![AuthenticationMethods](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/a5df20c7ccb6ddedd16a7566ec89a96d23e32ca4/Wiki/MFA-Analyzer/02.png)  
**Fig 2:** Authentication Methods  

![UserRegistrationDetails](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/a5df20c7ccb6ddedd16a7566ec89a96d23e32ca4/Wiki/MFA-Analyzer/03.png)  
**Fig 3:** User Registration Details  

![MFA-Status](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/a5df20c7ccb6ddedd16a7566ec89a96d23e32ca4/Wiki/MFA-Analyzer/04.png)  
**Fig 4:** MFA-Status (Stats)  

![AuthenticationMethod](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/a5df20c7ccb6ddedd16a7566ec89a96d23e32ca4/Wiki/MFA-Analyzer/05.png)  
**Fig 5:** AuthenticationMethod (Stats)  

![MethodsRegistered](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/a5df20c7ccb6ddedd16a7566ec89a96d23e32ca4/Wiki/MFA-Analyzer/06.png)  
**Fig 6:** MethodsRegistered (Stats)  

> [!NOTE] 
Get-MFA uses the Get-MgUserAuthenticationMethod cmdlet and the Get-MgReportAuthenticationMethodUserRegistrationDetails to get the MFA Status of all users.

## Links  
[What authentication and verification methods are available in Microsoft Entra ID?](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-methods)  
[authenticationMethod resource type](https://learn.microsoft.com/en-us/graph/api/resources/authenticationmethod?view=graph-rest-1.0)  
[userRegistrationDetails resource type](https://learn.microsoft.com/en-us/graph/api/resources/userregistrationdetails?view=graph-rest-1.0)  
