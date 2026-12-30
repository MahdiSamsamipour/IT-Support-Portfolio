# 02 - User Onboarding, Transfer & Offboarding

Simulated a full employee lifecycle in Active Directory for a sample user (`Sarah Jenkins`), including OU setup, department drive mapping with Group Policy, a department transfer, and offboarding.

## Steps

### 1. OU Structure & Onboarding (`DC-01`)
Created a `Company` OU with sub-OUs (`Sales`, `HR`, `Groups`, `Disabled Users`), set up security groups (`SG-Sales`, `SG-HR`), and created `Sarah Jenkins` (`s.jenkins`) in `Sales` as a member of `SG-Sales`.

![ADUC OU Structure and Onboarding](2.1.png)

### 2. GPO Drive Mapping (`S:` Drive)
Set up the `Sales` and `HR` file shares on `DC-01` and linked a GPO (`Map-Sales-Drive`) to the `Sales` OU to map `\\DC-01\Sales` as `S:`.

![GPO Sales Drive Mapping](2.2.png)

### 3. Client Verification (`PC01`)
Logged into `PC01` as `s.jenkins`, confirmed the `Sales Share (S:)` drive showed up automatically, and created a test file (`Sarah-Sales-Report.txt`) to confirm write access.

![Sales Drive Mapped on PC01](2.3.png)

### 4. Department Transfer (Sales to HR)
Created a second GPO (`Map-HR-Drive`) on the `HR` OU for `H:`, moved Sarah to `HR`, replaced `SG-Sales` with `SG-HR`, ran `gpupdate /force`, and removed the old `S:` mapping (`net use S: /delete`).

![HR Drive Mapped After Transfer](2.4.png)

### 5. Offboarding (`DC-01`)
Disabled Sarah's account instead of deleting it (to keep audit logs and file ownership), added an offboarding date to the Description field, removed `SG-HR`, and moved the account to `Disabled Users`. Confirmed `Sarah-Sales-Report.txt` stayed intact.

![Disabled Account in ADUC](2.5.1.png)

### 6. Sign-In Block Check (`PC01`)
Tried logging back into `PC01` with `s.jenkins` and verified Windows blocked sign-in with the `Your account has been disabled` message.

![Account Disabled Error on PC01](2.5.2.png)
