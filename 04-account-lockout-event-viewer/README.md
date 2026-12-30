# 04 - Account Lockout Investigation

Simulated an account lockout ticket for `a.chen`, traced the source machine using Windows Event Viewer (`Event ID 4740`), unlocked the account without resetting the password, and reverted the test policy afterward.

## Steps

### 1. Account Lockout Policy (`DC-01`)
Edited `Default Domain Policy` under `Account Lockout Policy` to set a temporary threshold of `3` invalid logon attempts (with `30` minutes lockout duration/reset) and ran `gpupdate /force`.

![Account Lockout Policy in GPO](4.1.png)

### 2. Reproducing the Lockout (`PC01`)
Entered the wrong password multiple times for `a.chen` on `PC01` until Windows displayed `The referenced account is currently locked out`.

![Account Locked Out Error on PC01](4.2.png)

### 3. Finding the Source in Event Viewer (`DC-01`)
Opened Event Viewer on `DC-01`, went to `Windows Logs > Security`, and filtered for **Event ID `4740`**. Confirmed the locked account (`CORP\a.chen`) and the source workstation (`Caller Computer Name: PC01`).

![Event ID 4740 in Event Viewer](4.3.png)

### 4. Unlocking the Account (`DC-01`)
Opened `Alex Chen` in ADUC, went to the `Account` tab, and checked `Unlock account` without changing the user's password.

![Unlocking Account in ADUC](4.4.png)

### 5. Login Check & Cleanup (`PC01` & `DC-01`)
Logged back into `PC01` as `a.chen` using the existing password to confirm access was restored. Afterward, set `Account lockout threshold` back to `0` in `Default Domain Policy` and ran `gpupdate /force`.

![Successful Login After Unlock](4.5.png)
