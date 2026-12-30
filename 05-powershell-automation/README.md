# 05 - PowerShell Bulk Onboarding & Reporting

Used a PowerShell script to automate creating multiple AD users from a CSV file (`new_hires.csv`), placing them in the right OUs and security groups, and exporting a quick AD user report.

## Steps

### 1. Bulk Onboarding Script (`DC-01`)
Created `C:\Scripts\new_hires.csv` with three sample hires (`Maya Patel`, `David Kim`, `Liam Carter`) and wrote `Bulk-Onboarding.ps1` using `Import-Csv`, `New-ADUser`, and `Add-ADGroupMember`.

![Bulk Onboarding PowerShell Script](5.1.png)

### 2. Running the Script
Ran the script in an elevated PowerShell window and verified all three accounts were created and added to their department groups (`SG-Sales`, `SG-HR`, `SG-Finance`).

![PowerShell Script Output](5.2.png)

### 3. ADUC Verification
Refreshed ADUC and checked the new accounts (`Maya Patel` in `Sales`, `David Kim` in `HR`, `Liam Carter` in `Finance`) to confirm their OU placement and group memberships.

![New User Verified in ADUC](5.3.png)

### 4. AD User Audit Report
Used `Get-ADUser` and `Export-Csv` to generate `AD-Audit-Report.csv` listing all users under `OU=Company` with their department and enabled/disabled status.

![AD Audit Report Output](5.4.png)
