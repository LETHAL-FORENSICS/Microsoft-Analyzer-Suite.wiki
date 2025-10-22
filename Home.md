> Welcome to the Microsoft-Analyzer-Suite Wiki! :rocket:

# Overview  
This suite contains multiple PowerShell scripts for analyzing data from Microsoft 365 and Microsoft Entra ID extracted via [Microsoft-Extractor-Suite](https://github.com/invictus-ir/Microsoft-Extractor-Suite) by [Invictus Incident Response](https://www.invictus-ir.com/).  

## Prerequisites  
1. Windows PowerShell 5.1 or newer.

## Setup
1. Download the latest version of the <b>Microsoft-Analyzer-Suite</b> from the [Releases](https://github.com/evild3ad/Microsoft-Analyzer-Suite/releases/latest) section.  
2. Create your free IPinfo account (Access Token required).  
   [https://ipinfo.io/signup?ref=cli](https://ipinfo.io/signup?ref=cli)  
3. Enter your personal IPinfo Access Token within `Config.json` (and edit optional settings)  

![Config.json](https://github.com/user-attachments/assets/fb8d9c05-1ea2-4825-aef5-41fc43e203c8)  

4. Install [ImportExcel](https://github.com/dfinke/ImportExcel) PowerShell module to import/export Excel spreadsheets, without Excel.  

   ```powershell
   Install-Module -Name ImportExcel
   ```  
5. Run the specific script in PowerShell (e.g. UAL-Analyzer.ps1).  

## Usage  
Open PowerShell and navigate to the directory containing UAL-Analyzer.ps1 and run the script with following command:  

`.\UAL-Analyzer.ps1`

![File-Browser](https://github.com/evild3ad/Microsoft-Analyzer-Suite/blob/c7023e8e588707e5120f2459dc8519ee36d7756f/Wiki/UAL-Analyzer/01.png)  
**Fig 1:** Select your 'UAL-Combined.csv' file     

You can skip the file selection dialog and provide the file path to your log file with following command:  
`.\UAL-Analyzer.ps1 -Path "$env:USERPROFILE\Desktop\UAL-Combined.csv"`  

You can specify the output directory with following command (Default is "$env:USERPROFILE\Desktop\UAL-Analyzer"):   
`.\UAL-Analyzer.ps1 -Path "H:\Microsoft-Extractor-Suite\UAL-Combined.csv" -OutputDir "H:\Microsoft-Analyzer-Suite"`  

> [!NOTE]
> The subdirectory 'UAL-Analyzer' is automatically created.  

## Get-Help  
Display basic help information about a script:  
```powershell
Get-Help -Name C:\Tools\Microsoft-Analyzer-Suite\ADSignInLogsGraph-Analyzer.ps1
``` 

Display examples of using a script
```powershell
Get-Help -Name C:\Tools\Microsoft-Analyzer-Suite\ADSignInLogsGraph-Analyzer.ps1 -Examples
```

Display detailed information about a script:
```powershell
Get-Help -Name C:\Tools\Microsoft-Analyzer-Suite\ADSignInLogsGraph-Analyzer.ps1 -Detailed
```

<br>
Happy Hunting! :detective: