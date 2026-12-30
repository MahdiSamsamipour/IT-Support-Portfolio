# Windows Active Directory Home Lab

I set up this home lab in VMware Workstation to practice common Help Desk and IT Support tasks in a Windows domain environment. Both VMs run on an isolated network (`corp.local`).

## Lab Setup
- **Hypervisor:** VMware Workstation (LAN Segment 1)
- **DC-01:** Windows Server 2025 (`192.168.10.10`) - AD DS, DNS, File Server
- **PC01:** Windows 11 Enterprise (`192.168.10.20`) - Domain Client

## Labs
1. [Active Directory & DNS Setup](./01-ad-domain-setup/) - Set up AD DS and DNS, configured static IPs, verified resolution with `nslookup`, and joined `PC01` to the domain.
2. [User Onboarding, Transfer & Offboarding](./02-user-lifecycle-gpo/) - Built an OU structure, mapped department drives (`S:` and `H:`) via Group Policy, moved a user between departments, and handled offboarding.
3. [File Share Permissions & Access Denied Fix](./03-file-permissions-troubleshooting/) - Diagnosed an "Access Denied" issue using `whoami /groups`, configured SMB/NTFS permissions, and tested least privilege.
4. [Account Lockout Investigation](./04-account-lockout-event-viewer/) - Set up an account lockout policy, found the source machine (`PC01`) via Event ID `4740` in Event Viewer, and unlocked the account.
5. [PowerShell Bulk Onboarding & Reporting](./05-powershell-automation/) - Used a PowerShell script to create users from a CSV file, add them to security groups, and export an AD user list.

## Reference
- [Troubleshooting Notes](./TROUBLESHOOTING-PLAYBOOK.md) - Commands and quick checks from these labs.
