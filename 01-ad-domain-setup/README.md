# 01 - Active Directory & DNS Setup

Set up a basic Windows domain (`corp.local`) in VMware Workstation with one Domain Controller and one Windows 11 client on an isolated network (`LAN Segment 1`).

## Machines
- **DC-01:** Windows Server 2025 Standard Evaluation (`192.168.10.10`, DNS `127.0.0.1`)
- **PC01:** Windows 11 Enterprise Evaluation (`192.168.10.20`, DNS `192.168.10.10`)

## Steps

### 1. Server Setup (`DC-01`)
Renamed the server to `DC-01`, set the time zone to Mountain Time (`UTC-07:00`), and assigned static IP `192.168.10.10`.

![DC-01 Local Server](1.png)

### 2. AD DS and DNS Install
Installed the Active Directory Domain Services role through Server Manager, promoted `DC-01` to a Domain Controller for `corp.local`, and confirmed AD DS and DNS came up healthy.

![Server Manager Dashboard](2.png)

### 3. DNS & Connectivity Check (`PC01`)
Set static IP `192.168.10.20` on `PC01` with `192.168.10.10` as the Preferred DNS server. Tested connectivity before joining the domain:
- `nslookup corp.local` returned `192.168.10.10` (`Server: UnKnown` shows up since there's no Reverse Lookup Zone set up yet).
- `ping 192.168.10.10` succeeded with `<1ms` response and `0%` loss.

![DNS and Ping Test](3.png)

### 4. Domain Join
Renamed the Windows 11 machine to `PC01`, joined it to `corp.local`, and rebooted.

![PC01 Domain Join](4.png)

### 5. ADUC Check
Opened Active Directory Users and Computers on `DC-01` and confirmed `PC01` showed up under the `Computers` container.

![PC01 in ADUC](5.png)
