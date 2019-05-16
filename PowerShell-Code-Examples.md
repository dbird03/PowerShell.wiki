### Test if a module is installed and available for import.

```powershell
$Module = "Microsoft.Online.SharePoint.PowerShell"

if (Get-Module -ListAvailable -Name $Module)
{
    Write-Host "Module $($Module) is installed"
}
else
{
    Write-Host "Module $($Module) is NOT installed"
}
```
***