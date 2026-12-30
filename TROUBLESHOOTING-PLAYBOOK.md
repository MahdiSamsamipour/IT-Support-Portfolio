# Troubleshooting Notes

Quick commands and checks I used across these labs.

## DNS & Domain Join
- Check IP and DNS settings (client DNS should point to `DC-01`, not a public DNS):
  ```cmd
  ipconfig /all
  ```
- Test domain name resolution and connectivity:
  ```cmd
  nslookup corp.local
  ping 192.168.10.10
  ```
- Clear cached DNS entries:
  ```cmd
  ipconfig /flushdns
  ```

## Group Policy & Mapped Drives
- Force a Group Policy update:
  ```cmd
  gpupdate /force
  ```
- Check applied GPOs:
  ```cmd
  gpresult /r
  ```
- Remove an old mapped drive after a department transfer:
  ```cmd
  net use S: /delete
  ```
- Note: User GPOs (like mapped drives) need a sign out and sign back in to apply.

## File Share "Access Denied"
1. Check active groups on the client machine:
   ```cmd
   whoami /groups
   ```
   If the security group is missing, add the user in ADUC and have them sign out and back in to refresh their token.
2. Check both **Share (SMB)** and **NTFS (Security tab)** permissions on the server—Windows applies whichever is more restrictive.

## Account Lockouts
- On `DC-01`, open **Event Viewer** → `Windows Logs` → `Security` and filter for **Event ID `4740`**.
- Check `Account Name` and `Caller Computer Name` to see which machine caused the lockout.
- Quick PowerShell checks:
  ```powershell
  Search-ADAccount -LockedOut | Select-Object Name, SamAccountName, LockedOut
  Unlock-ADAccount -Identity <username>
  ```

## Useful AD PowerShell Commands
- Check a user's department, enabled status, and lockout status:
  ```powershell
  Get-ADUser <username> -Properties Department, LockedOut | Select-Object Name, Department, Enabled, LockedOut
  ```
- List members of a security group:
  ```powershell
  Get-ADGroupMember <GroupName> | Select-Object Name, SamAccountName
  ```
- Disable an offboarded user:
  ```powershell
  Disable-ADAccount -Identity <username>
  ```
