## TL;DR  
Devices-Analyzer.ps1 is a PowerShell script utilized to simplify the analysis of Microsoft Entra ID Device Information extracted via [Microsoft-Extractor-Suite](https://github.com/invictus-ir/Microsoft-Extractor-Suite) by [Invictus-IR](https://www.invictus-ir.com/).  

This data contains information about all devices registered in Microsoft Entra ID, including detailed information about device status, operating system details, trust type, and device management information.

<br>

> [!NOTE]
> LastSignInDateTime property is used to check for active/inactive devices and new registered devices (Last 7 days).  

<br>

![Devices-Analyzer](https://github.com/LETHAL-FORENSICS/Microsoft-Analyzer-Suite/blob/8633a34e321ef64937ecc1c7425575d36f6ec2ec/Wiki/Devices-Analyzer/01.jpg)  
**Fig 1:** Devices-Analyzer  

![Devices.xlsx](https://github.com/LETHAL-FORENSICS/Microsoft-Analyzer-Suite/blob/8633a34e321ef64937ecc1c7425575d36f6ec2ec/Wiki/Devices-Analyzer/02.jpg)  
**Fig 2:** Devices.xlsx (1)  

![Devices.xlsx](https://github.com/LETHAL-FORENSICS/Microsoft-Analyzer-Suite/blob/8633a34e321ef64937ecc1c7425575d36f6ec2ec/Wiki/Devices-Analyzer/03.jpg)  
**Fig 3:** Devices.xlsx (2)  

## Links  
[Get-MgDevice](https://learn.microsoft.com/en-us/powershell/module/microsoft.graph.identity.directorymanagement/get-mgdevice?view=graph-powershell-1.0)  
[Get-MgDeviceRegisteredOwner](https://learn.microsoft.com/en-us/powershell/module/microsoft.graph.identity.directorymanagement/get-mgdeviceregisteredowner?view=graph-powershell-1.0)  
[Get-MgDeviceRegisteresdUser](https://learn.microsoft.com/en-us/powershell/module/microsoft.graph.identity.directorymanagement/get-mgdeviceregistereduser?view=graph-powershell-1.0)  
[Device Resource Type](https://learn.microsoft.com/en-us/graph/api/resources/device?view=graph-rest-1.0)  
