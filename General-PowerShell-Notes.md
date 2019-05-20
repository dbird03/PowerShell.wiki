### Easily convert block of text into an array
Reference: (http://pleasework.robbievance.net/howto-easily-convert-block-of-text-into-an-array-in-powershell/)
```powershell
$Array = @" 
item 1
item 2
item3
item4
"@ -split "`n" | % { $_.trim() }
```
##### Example:
```powershell
$Processes = @" 
explorer
spoolsv
OneDrive
"@ -split "`n" | % { $_.trim() }

$Processes | % {Get-Process $_}

Handles  NPM(K)    PM(K)      WS(K)     CPU(s)     Id  SI ProcessName                                                                                                                                                
-------  ------    -----      -----     ------     --  -- -----------                                                                                                                                                
   3726     125   183340     153284     551.09   8680   1 explorer                                                                                                                                                   
    830      50    22568      27060               388   0 spoolsv                                                                                                                                                    
    742      53    20900      16980      41.81   8144   1 OneDrive
```

***


### Get Windows Updates/Patches
```powershell
Get-Hotfix -ComputerName SEA-SRV-01 | Select-Object HotfixID, Description, InstalledOn | Sort-Object InstalledOn
```

### Dynamically set the $ExportPath variable to the user's desktop
```powershell
$ExportPath = [System.Environment]::GetFolderPath([System.Environment+SpecialFolder]::Desktop) # This sets the export path to the user's desktop
```

### Test if a module is installed and available for import
```powershell
$Module = "Microsoft.Online.SharePoint.PowerShell"

if (Get-Module -ListAvailable -Name $Module)
{
    Write-Host "Module $($Module) is installed"
}
else
{
    throw "Module $($Module) is NOT installed" # Throw an error message and do not continue the rest of the code
}
```
***