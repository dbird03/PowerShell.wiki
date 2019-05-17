# General Information
These commands should be used after importing a PSSession to the local Exchange server or Exchange Online.

### View the Spam/Junk mail settings on a mailbox
```powershell
Get-MailboxJunkEmailConfiguration -Identity "user@contoso.com"
```

***
### View the Trusted Senders/Blocked Senders list
```powershell
Get-MailboxJunkEmailConfiguration -Identity "user@contoso.com" | Select-Object -ExpandProperty TrustedSendersandDomains
```