# 03 - File Share Permissions & Access Denied Fix

Simulated a common Help Desk ticket where a new Finance user (`Alex Chen`, `a.chen`) got an "Access Denied" error trying to open the department share (`\\DC-01\Finance`). Diagnosed the root cause, fixed the group membership, and verified least privilege.

## Steps

### 1. Share & NTFS Permissions (`DC-01`)
Created the `Finance` OU, `SG-Finance` security group, and user `a.chen` (intentionally left out of `SG-Finance` to reproduce the ticket). Set up `C:\Shares\Finance` with SMB permissions for `SG-Finance` and `Domain Admins`, disabled NTFS inheritance, removed the default `Users` group, and gave `SG-Finance` Modify access.

![Finance Folder NTFS Permissions](3.1.png)

### 2. Reproducing the Ticket (`PC01`)
Logged into `PC01` as `a.chen` and tried opening `\\DC-01\Finance`. Confirmed the `Access Denied` error.

![Access Denied on Finance Share](3.2.png)

### 3. Checking Group Membership (`PC01`)
Ran `whoami /groups` in Command Prompt to check Alex's active security token and confirmed `CORP\SG-Finance` was missing.

![whoami /groups Output](3.3.png)

### 4. Fix & Verification (`DC-01` & `PC01`)
Added `a.chen` to `SG-Finance` in ADUC, then signed out and back in on `PC01` to refresh the Kerberos token. Opened `\\DC-01\Finance` and created `Q4-Budget-Test.txt` to confirm write access.

![Finance Share Access Restored](3.4.png)

### 5. Least Privilege Check (`PC01`)
Tested `\\DC-01\HR` while still logged in as `a.chen` and confirmed access was denied, verifying department isolation.

![Access Denied on HR Share](3.5.png)
