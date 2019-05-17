# General Information
These commands should be used after importing a PSSession to the local Exchange server or Exchange Online.

#### View the Spam/Junk mail settings on a mailbox
```powershell
Get-MailboxJunkEmailConfiguration -Identity "user@contoso.com"
```

#### View the Trusted Senders/Blocked Senders list
```powershell
Get-MailboxJunkEmailConfiguration -Identity "user@contoso.com" | Select-Object -ExpandProperty TrustedSendersandDomains

Get-MailboxJunkEmailConfiguration -Identity "user@contoso.com" | Select-Object -ExpandProperty BlockedSendersandDomains
```

***

#### View a mailbox's inbox rules
```powershell
Get-InboxRule -Mailbox "user@contoso.com"

Name                Enabled Priority RuleIdentity        
----                ------- -------- ------------        
Email from the boss True    1        4387192879655682049 
Forward emails      True    2        15346437689326960641
```

#### View a specific inbox rule's details
```powershell
Get-InboxRule -Mailbox "user@contoso.com" -Identity "Forward emails" | Select-Object -Property *
```