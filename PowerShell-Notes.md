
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