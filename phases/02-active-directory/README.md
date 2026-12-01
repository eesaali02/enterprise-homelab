## 2026-11-02 – Identity design and change
* Wrote the Identity section of docs/network-design.md before building anything: OU tree, naming standards, AGDLP group model and GPO inventory.
* Raised change CHG0030004 "Build Active Directory domain corp.lab.internal (Phase 2)", approved by Network group and CAB, moved to Implement.

## 2026-11-04 – Built DC01
* Gen 2, 2 vCPU, 2 GB dynamic RAM (min 1.5, max 3 GB), 60 GB disk, LAB-CORE VLAN 10.
* Windows Server 2025 Standard Evaluation (Desktop Experience).
* Static IP 10.10.10.10/24, gateway 10.10.10.1, DNS 127.0.0.1 (it will be its own DNS server once promoted).
* Checkpoint "CHG0030004-pre-promotion" taken (backout plan).

## 2026-11-04 – Promoted DC01
* Installed AD DS + DNS, created new forest corp.lab.internal (NetBIOS name CORP).
* DSRM password stored in KeePassXC only (it's the emergency repair password for AD).
* Domain admin login: CORP\Administrator.
* Checked: Get-ADDomain shows corp.lab.internal, DC01 is a Global Catalog at 10.10.10.10.
![DCO1 Promoted](screenshots/dc01-promoted.png)

## 2026-11-04 – AD and DNS health
* dcdiag issue: "DC01 is not advertising as a time server" (Advertising + LocatorCheck failed).
  - Why it matters: Kerberos logins fail if a PC's clock is more than 5 minutes off the DC.
  - Cause: Hyper-V time sync was overriding the DC's clock, and the DC wasn't set as a reliable source.
  - Fix: disabled Hyper-V Time Synchronization for DC01 (Microsoft best practice for virtual DCs), then w32tm /config /manualpeerlist:"time.windows.com,0x8 pool.ntp.org,0x8" /syncfromflags:manual /reliable:yes /update.
* DFSREvent and SystemLog errors were from the first boot after promotion. They clear after 24 hours.

* SRV record _ldap._tcp.dc._msdcs.corp.lab.internal points to DC01 on port 389. This is how clients find a domain controller, which is why failed domain joins are usually DNS problems.
![Resolve DNS Name](screenshots/resolve-dns-name.png)
* Reverse lookup zones added for 10.10.10, 10.10.20, 10.10.30, plus a PTR record for DC01.
![Reverse Lookup Records](screenshots/reverse-lookup-zones.png)
* DNS forwarders: 1.1.1.1 and 8.8.8.8 (CORE-RTR01 doesn't run DNS). To be changed to LNX-SVC01 in Phase 3.
* Tests: google.com resolves, 10.10.10.10 reverse-resolves to DC01.
![DNS Forwarders](screenshots/set-dns-forwarders.png)

## 2026-11-04 - Build the OU tree
* Created CORP and its five children in the GUI to match the design doc (docs\netowrk-desing.md).
![CORP OU and Children](screenshots/corp-and-children.png)
 *Created sub OU's beneath Users and Computers using PowerShell.
![Sub OU's](screenshots\sub-ous.png)
*Redirected new computers by default to the workstations OU using DN (Distinguished Name) that maps the path to the OU.
![Redirect Computers](screenshots/redirect-computers.png)
![Final OU Tree](screenshots/ou-tree.png)

## 2026-11-05 – Users and groups (AGDLP)

### Users
* Created sarah.khan by hand in ADUC first, to see every field a new user needs.
* Created the rest with scripts/powershell/New-LabUsers.ps1, which reads scripts/powershell/users.csv (FirstName, LastName, Department) and creates each user in their department OU.
  - Logon name built as first.last (lower case), UPN first.last@corp.lab.internal.
  - Starting password typed in at runtime with Read-Host -AsSecureString, never stored in the script or the CSV.
  - Accounts enabled, and must change password at first logon.
  - Tested with -WhatIf before running for real.
* Copied the files into DC01 with Copy-VMFile (later, scripts will run from MGMT01).
![Users created](screenshots/users-created.png)

### Groups
| Group | Scope | Type | Members |
|---|---|---|---|
| GG_Finance_Staff / GG_HR_Staff / GG_Sales_Staff / GG_IT_Staff | Global | Security | Users from each department OU |
| GG_Helpdesk | Global | Security | One IT user (for Task 7) |
| DL_FinanceShare_RW | Domain Local | Security | GG_Finance_Staff |
| DL_FinanceShare_R | Domain Local | Security | (empty, ready for read-only access) |

* Security vs Distribution: only Security groups can be given permissions. Distribution groups are for email lists.
* Filled the department groups with one loop: each OU name matches its group name (Finance → GG_Finance_Staff).

### Finance share
* Folder C:\Shares\Finance, shared as \\DC01\Finance.
* Share permissions: Authenticated Users = Change, Administrators = Full. Kept simple on purpose, with real control in NTFS.
* NTFS on C:\Shares\Finance: inheritance disabled, Users removed, DL_FinanceShare_RW = Modify, DL_FinanceShare_R = Read & execute, Administrators/SYSTEM = Full.
* Share and NTFS permissions combine, and the most restrictive wins.
* Mistake fixed: first set NTFS on the parent C:\Shares instead of C:\Shares\Finance. Moved it to the Finance folder, so future department folders don't inherit Finance's permissions.

### Test (Effective Access)
| User | Expected | Result |
|---|---|---|
| Finance user | Modify | Modify |
| HR user | No access | No access |

![Finance user](screenshots/finance-effective-access.png)
![HR user](screenshots/hr-effective-access.png)

## 2026-11-05 – Built WS01 and joined it to the domain

### Build
* Gen 2, 2 vCPU, 4 GB startup RAM (dynamic, min 2 GB, max 4 GB), 64 GB disk, LAB-CORE VLAN 20.
* Windows 11 Enterprise Evaluation. Windows 11 needs a TPM, so I turned on the virtual TPM in Hyper-V (Settings > Security) before first boot.

### Network
| Setting | Value |
|---|---|
| Adapter name | VLAN20-Workstations |
| IP | 10.10.20.50/24 (temporary static until DHCP in Phase 3) |
| Gateway | 10.10.20.1 |
| DNS | 10.10.10.10 (DC01) |

* Why DNS must be DC01: clients find a domain controller by asking DNS for its SRV records (_ldap._tcp.dc._msdcs.corp.lab.internal), and those only exist in DC01's DNS. Public DNS (1.1.1.1) has never heard of corp.lab.internal, so the join would fail. That's why most failed joins are DNS problems.
* Tested before joining: ping 10.10.10.10 and Resolve-DnsName corp.lab.internal both worked.

### Domain join (GUI)
* sysdm.cpl > Change: renamed to WS01 and joined corp.lab.internal with CORP\Administrator, then restarted.
* WS01 landed in CORP > Computers > Workstations, which proves the redircmp from Task 4 works.
* First login as a domain user (CORP\sarah.khan) forced a password change. That's because the script set "must change password at next logon": the admin knew the starting password, so the user sets one only they know.

![WS01 joined](screenshots/ws01-joined.png)

## 2026-11-05 – Built MGMT01 and joined it to the domain

### Build
* Same specs as WS01, but in LAB-CORE VLAN 30.

### Network
| Setting | Value |
|---|---|
| Adapter name | VLAN30-Management |
| IP | 10.10.30.20/24 (from IPAM sheet) |
| Gateway | 10.10.30.1 |
| DNS | 10.10.10.10 (DC01) |

### Domain join (PowerShell)
* Command: Add-Computer -DomainName corp.lab.internal -NewName MGMT01 -Credential CORP\Administrator -Restart (renames, joins and restarts in one step, with one reboot instead of two).
* Mistake along the way:
  - Put Rename-Computer and Add-Computer on one line with no ; between them, so PowerShell read the second command as a value for the first.
* Problem: the domain join succeeded, but the rename failed ("directory service is busy"). The earlier Rename-Computer had already queued a rename waiting on a restart, and it clashed with -NewName.
* Fix: restarted, logged in as .\localadmin, then [renamed with Rename-Computer -NewName MGMT01 -DomainCredential CORP\Administrator -Restart
* Lesson: restart after every rename before doing anything else, and rename a domain-joined PC with -DomainCredential so AD is updated too.
* Checked: MGMT01 appears in CORP > Computers > Workstations with no leftover DESKTOP-... object.

## 2026-11-08 – MGMT01 as the admin workstation

### Moved to Admin Workstations
* Moved MGMT01 from CORP > Computers > Workstations to CORP > Computers > Admin Workstations, so it'll get admin-PC policies instead of normal workstation ones.
* Why redircmp didn't put it there automatically: It was setup to put all computers into CORP > Computers > Workstations.

### Separate admin account
* Created adm-eesa.ali in CORP > Admin Accounts and added it to Domain Admins.
* Domain Admins = built-in group with full control of the whole domain (every user, PC, DC and GPO). It lives in the built-in Users container.
* The Admin Accounts OU only organizes accounts. Membership of the Domain Admins group is what grants the rights.
* Why a separate admin account: ...

### RSAT on MGMT01
* Logged in as CORP\adm-eesa.ali and installed RSAT: Active Directory, Group Policy Management, DNS.
* Checked: ADUC on MGMT01 shows the whole domain, and Get-ADUser works from MGMT01.
* From now on, admin work is done from MGMT01, not on DC01's console.


## 2026-11-08 – Delegated helpdesk permissions
Done from MGMT01 as adm-eesa.ali, using the Delegation of Control Wizard in ADUC.

| Delegated on | To | Rights |
|---|---|---|
| CORP > Users | GG_Helpdesk | Reset passwords and force change at next logon (common task) |
| CORP > Users | GG_Helpdesk | Read/Write lockoutTime on User objects (custom task, so they can unlock accounts) |
| CORP > Computers > Workstations | GG_Helpdesk | Create/Delete computer objects, reset password, validated write to DNS host name and SPN (so they can join PCs) |

* Delegated on CORP > Users (not the built-in Users container), so it covers every department OU, including future ones, but not Admin Accounts.
* Unlocking = clearing the lockoutTime property, which is why it's a property-specific permission.
* Why delegate to a group, not a person: ...

### Test (as the helpdesk user, using runas)
| Action | Expected | Result |
|---|---|---|
| Reset joe.bob's password (Finance) | Allowed | Succeeded |
| Reset adm-eesa.ali's password | Denied | Access is denied |

* Denied for two reasons: Admin Accounts is outside the delegated OU, and AdminSDHolder automatically protects members of privileged groups like Domain Admins.
* Real helpdesk procedure: set a temporary password AND force a change at next logon, so the user can log in but only they know the final password.

![User test](screenshots/reset-password-adm.png)
![Admin test](screenshots/reset-password-user.png)

## 2026-11-09 – Incident: no routing after restart (INC0010001)
* Symptom: ADUC on MGMT01 showed "server is not operational". DC01 and MGMT01 had no internet. Login still worked thanks to cached credentials, which hid the problem.
* Troubleshooting: both VMs were running, so I checked the device they share, CORE-RTR01.
* Root cause: the RemoteAccess (RRAS) service was stopped.
* Fix: Start-Service RemoteAccess; Set-Service RemoteAccess -StartupType Automatic.
* Lesson: when several machines in different networks fail at once, check what they have in common first.

## 2026-11-09 – Service accounts, part 1: svc-web and Kerberoasting

### Classic service account: svc-web
* Created in CORP > Service Accounts using ADUC 
* For the intranet web server, LNX-WEB01, in Phase 3.
* Password: 30+ random characters from KeePassXC, stored only there.
* Settings:
  - User must change password at next logon: OFF (a service can't answer a password-change prompt, so it would fail to start)
  - User cannot change password: OFF (Password must not be changed by a user for a service account)
  - Password never expires: ON (if it expired, the web service would shut off without warning. The trade-off is that the password never changes on it's own. Risk can be reduced by making it long, rotate it manually, or use gSMA (next step)
* Description on the account: purpose, owner, link to docs/service-accounts.md.

### SPN
* Registered: setspn -S HTTP/lnx-web01.corp.lab.internal CORP\svc-web
* SPN = Service Principal Name: a label (service/host) that tells Kerberos which account runs a service, so the DC knows whose password to lock the service ticket with.

### Kerberoasting check (looking only, no attack)
* Logged in to WS01 as a normal user (sarah.khan) and ran setspn -Q */* : any domain user can list every account with an SPN.
* Computer accounts (DC01, WS01, MGMT01) have SPNs too, but their passwords are long, random and rotate every 30 days, so they're not realistic targets.
* svc-web is the only USER account with an SPN, so it's the obvious Kerberoasting target.
* I learned: Kerberoasting is a cyberattack that targets Kerberos authentication is AD and allows an attacker to steal account credentials without administrative access and without triggering account lockouts.
* Defence: long random passwords on service accounts, or better, gMSAs (240-character passwords rotated automatically).

![setspn query as a normal user](screenshots/setspn-query.png)

## 2026-11-10 – Service accounts, part 2: gMSA

### KDS root key (on DC01, once per domain)
* Add-KdsRootKey -EffectiveTime ((Get-Date).AddHours(-10))
* The KDS root key is the master secret DC01 uses to calculate gMSA passwords.
* Normally it isn't usable for 10 hours, so every DC can receive a copy. Backdated by 10 hours because this lab has only one DC. In a real company: Add-KdsRootKey -EffectiveImmediately, then wait 10 hours.

### Created gmsa-uptime
* New-ADServiceAccount -Name "gmsa-uptime" -DNSHostName "gmsa-uptime.corp.lab.internal" -Path "OU=Service Accounts,OU=CORP,DC=corp,DC=lab,DC=internal" -PrincipalsAllowedToRetrieveManagedPassword 'MGMT01$'
* No password was ever set or seen. Windows generates a 240-character password and rotates it every 30 days.
* Only MGMT01 is allowed to retrieve the password from DC01. The account is useless from any other machine.
* 'MGMT01$' in single quotes: computer accounts end in $, and single quotes stop PowerShell from reading $ as a variable.
* Real companies usually allow a group of servers instead of one named computer, so hosts can be added without editing the gMSA.

![gMSA created](screenshots/gmsa-created.png)

### Installed and tested on MGMT01
* Install-ADServiceAccount gmsa-uptime, then Test-ADServiceAccount gmsa-uptime returned True.
* Will run the uptime monitor scheduled task in Phase 6.

![gMSA test](screenshots/gmsa-test-true.png)

### svc-web vs gmsa-uptime
| | svc-web (classic) | gmsa-uptime (gMSA) |
|---|---|---|
| Who knows the password | Admin (stored in KeePassXC) | Nobody |
| Password length | 30+ characters | 240 characters |
| Rotation | Manual (yearly, or when someone leaves) | Automatic every 30 days, no outage |
| Where it can be used | Anywhere the password is typed | Only on MGMT01 |
| Kerberoasting risk | Low with a strong password, but never zero | Practically uncrackable |

* In my own words, a gMSA is safer than svc-web because it rotates a password known to no one every 30 days. Only certain computers (or server groups) can access the gSMA.

## 2026-11-10 – Group Policy change (CHG0030006)
* Decision: one Normal change for the whole GPO baseline, with one Change Task per GPO, instead of 7 separate changes. Each GPO is still tracked, tested and closed on its own, with less admin overhead.
* Checkpoint "CHG0030006-before-GPOs" taken on DC01 (backout plan).


## 2026-11-10 – GPO 1: GPO_Domain_Password
* Created in GPMC on MGMT01, linked at the domain root (corp.lab.internal), moved to link order 1 above Default Domain Policy (lower link order wins).
* Why the domain root: DCs only read password policy for domain accounts from GPOs linked at domain level. Linked to an OU, it would only affect local accounts. (For different rules per group, use Fine-Grained Password Policies.)

| Setting | Value | Why |
|---|---|---|
| Minimum length | 14 | Length matters most for strength (NIST) |
| Complexity | Enabled | Still expected by auditors and older systems |
| Password history | 24 | Stops reuse of old passwords |
| Minimum age | 1 day | Stops users cycling through 24 changes to get an old password back |
| Maximum age | 0 (never expires) | NIST: only force a change if compromised; forced changes create weak patterns |
| Lockout threshold | 5 attempts | Stops guessing, tolerates typos |
| Lockout duration | 15 min | Unlocks itself, fewer helpdesk calls |
| Reset counter after | 15 min | Failed attempts forgotten after 15 min |

![Password policy](screenshots/gpo1-password-policy.png)

### Test
| Step | Expected | Result |
|---|---|---|
| gpupdate /force on DC01, then Get-ADDefaultDomainPasswordPolicy | Values match the table | Match |
| 5 wrong passwords for sarah.khan on WS01 | Account locked | "Account is currently locked out" |
| Search-ADAccount -LockedOut | sarah.khan listed | Listed |
| Unlock-ADAccount as buzz.lightyear (helpdesk, checked with whoami) | Allowed by Task 7 delegation | Unlocked, Search-ADAccount now empty |

* New and reset passwords (including helpdesk temporary passwords) must now be 14+ characters. Existing passwords keep working until they're next changed.
* Lockouts create Event ID 4740 on DC01, which the SIEM will alert on in Phase 7.

![Locked out](screenshots/gpo1-locked-out.png)
![Locked accounts](screenshots/gpo1-search-locked.png)
![Helpdesk unlock](screenshots/gpo1-helpdesk-unlock.png)

## 2026-11-10 – GPO 2: GPO_WS_Baseline
* Created in GPMC on MGMT01, linked to CORP > Computers > Workstations. (MGMT01 is in Admin Workstations, so it doesn't get this GPO; admin PCs get their own treatment.)

| Setting | Location | Value | Why |
|---|---|---|---|
| Logon banner title + text | Security Options > Interactive logon: Message title / text | "Authorized use only" + warning | Users can't claim they didn't know the rules; supports action against misuse |
| Block USB storage | Admin Templates > System > Removable Storage Access | All classes: Deny all access | Stops data leaving on USB sticks and malware coming in |
| Firewall | Windows Defender Firewall > Properties (Domain, Private, Public) | On, inbound Block, outbound Allow | Default deny for incoming connections |
| Firewall logging | Same, Logging > Customize | Log dropped packets, 16 MB, pfirewall.log | Evidence for troubleshooting and the SIEM (Phase 7) |
| Inbound rule | Inbound Rules | Allow ICMPv4 from 10.10.30.0/24 only | Only IT (Management VLAN) can ping workstations |

* Workstation-to-workstation traffic (traffic policy: "Nothing") is already covered by inbound Block, so no extra rule was needed.

### Verified on WS01
* gpupdate /force, then gpresult /r /scope computer: GPO_WS_Baseline listed under Applied Group Policy Objects.
* USB: Deny_All = 1 in HKLM\SOFTWARE\Policies\Microsoft\Windows\RemovableStorageDevices.
* Firewall: Get-NetFirewallProfile -PolicyStore ActiveStore shows Enabled and LogBlocked True on all profiles.
* Rule: "Allow ping from Management VLAN" active.
* Logon banner shows before login.

### Not tested
* Ping from MGMT01 (expected: allowed) and from DC01 (expected: blocked). The 16 GB host is too slow running four VMs at once. The rule's presence and scope were verified on WS01 instead. To re-test later with lighter VMs, use Kali on VLAN 30 as the Management client.


## 2026-11-12 – GPO 3: GPO_SRV_Firewall
* Linked to CORP > Computers > Servers (empty for now) and Domain Controllers (DC01 isn't in the Servers OU).
* Enabled Remote Desktop: Admin Templates > Windows Components > Remote Desktop Services > Remote Desktop Session Host > Connections > Allow users to connect remotely.
* Also added firewall logging (dropped packets) to this GPO, because the logging in GPO_WS_Baseline only reaches the Workstations OU.

### Firewall rules
| Rule | Ports | From | Action |
|---|---|---|---|
| Allow RDP and WinRM from Management VLAN | TCP 3389, 5985 | 10.10.30.0/24 | Allow |
| Block RDP and WinRM from non-Management VLANs | TCP 3389, 5985 | 10.10.10.0/24, 10.10.20.0/24, 10.10.40.0/24 | Block |

* Why two rules: GPO rules are added to the built-in local rules, and Windows Server has local rules allowing WinRM from anywhere. With allow rules, one allow is enough, so an allow-only GPO wouldn't restrict anything. Block rules always win over allow rules, so the block rule enforces the policy without disabling the local rules Active Directory needs (DNS, Kerberos, LDAP).

![Rules active on DC01](screenshots/inbound_rules_dc01.png)

### Tests (one client at a time because of RAM)
| From | To | Port | Expected | Result |
|---|---|---|---|---|
| MGMT01 (10.10.30.20) | DC01 | 3389 RDP | Allowed | TcpTestSucceeded True |
| MGMT01 (10.10.30.20) | DC01 | 5985 WinRM | Allowed | TcpTestSucceeded True, Enter-PSSession opened |
| WS01 (10.10.20.50) | DC01 | 3389 RDP | Blocked | TcpTestSucceeded False |
| WS01 (10.10.20.50) | DC01 | 5985 WinRM | Blocked | TcpTestSucceeded False |

* WS01's ping to DC01 still succeeded, so DC01 was reachable. Only the admin ports were blocked, which proves the block rule (not a network problem) caused the failure.

![MGMT01 allowed](screenshots/gpo3-mgmt-test.png)
![WS01 blocked](screenshots/gpo3-test-ws01.png)

### Troubleshooting: firewall log missing on DC01
* gpresult showed the GPO applied, and Get-NetFirewallProfile showed LogBlocked True with the right path, but the folder C:\Windows\System32\LogFiles\Firewall didn't exist.
* Root cause: Windows Firewall writes into the log folder but doesn't create it, and it was missing on this fresh Server 2025 install.
* Fix: created the folder and granted NT SERVICE\mpssvc Modify with icacls. Long-term fix: a Group Policy Preference (Folders) to create it on every server.
* Open item: [log file now created after restart / still not created]. Blocked connections will also be checked as Event ID 5152 once the audit policy (GPO 4) is in place.

## GPO 4: GPO_All_Audit (Advanced Audit Policy)

**Goal:** Log the security events a SOC would need to investigate an incident (process execution, logons, Kerberos activity, lockouts, group changes, firewall drops and policy changes) on every domain machine. These logs will feed the SIEM in a later phase.

**Linked to:** Domain root (`corp.lab.internal`), so it applies to workstations, servers and domain controllers.

### Settings

**Computer Configuration → Policies → Windows Settings → Security Settings → Advanced Audit Policy Configuration**

| Subcategory | Audit | Key event IDs | Why it matters |
|---|---|---|---|
| Detailed Tracking → Process Creation | Success | 4688 | Records every program that runs; core evidence for malware and attacker activity |
| Logon/Logoff → Logon | Success, Failure | 4624 / 4625 | Successful and failed logons per machine |
| Account Logon → Kerberos Authentication Service | Success, Failure | 4771 | Failed Kerberos pre-auth on the DC; detects password guessing and spraying |
| Account Logon → Kerberos Service Ticket Operations | Success, Failure | 4769 | Service ticket requests; used to detect Kerberoasting (T1558.003) |
| Logon/Logoff → Account Lockout | Success | 4740 | Which account locked out, and from where |
| Account Management → Security Group Management | Success, Failure | 4728 / 4729 | Members added to or removed from security groups; failures show unauthorized attempts |
| Object Access → Filtering Platform Packet Drop | Failure | 5152 | Packets dropped by Windows Firewall; confirms GPO 3's block rules work |
| Policy Change → Audit Policy Change | Success, Failure | 4719 | Alerts if someone changes or disables auditing |
| DS Access → Directory Service Changes | Success | 5136 | Changes to AD objects (e.g. OUs, GPOs, user attributes) |
| Logon/Logoff → Special Logon | Success | 4672 | Flags logons by privileged accounts (e.g. Domain Admins); useful for tracking admin activity |

**Other settings**
- **Administrative Templates → System → Audit Process Creation → Include command line in process creation events:** Enabled. 4688 then shows the full command, not just the program name.
- **Security Options → Audit: Force audit policy subcategory settings to override audit policy category settings:** Enabled. This stops the older "basic" audit policy from overriding these advanced settings.
- **Event Log → Maximum security log size:** 512 MB, so events aren't overwritten within hours.

### Tests

| # | Test | Machine | Expected event | Result |
|---|---|---|---|---|
| 1 | Run `whoami /groups` | WS01 | 4688 with the full command line | ✅ Pass |
| 2 | Two failed logons for `joe.bob` | WS01 / DC01 | 4625 (WS01), 4771 Status 0x18 (DC01) | ✅ Pass |
| 3 | Add and remove a user from a group | DC01 | 4728 / 4729 | ✅ Pass |
| 4 | Blocked connection to a server | DC01 | 5152 (also closes the GPO 3 firewall log item) | ✅ Pass |

#### Test 1: Process creation 

Ran `whoami /groups` in PowerShell as `CORP\adm-eesa.ali` and queried event 4688:

```powershell
Get-WinEvent -FilterHashtable @{ LogName = 'Security'; Id = 4688 } -MaxEvents 30 |
  Where-Object Message -match 'whoami' | Select-Object -First 1 | Format-List TimeCreated, Message
```

The event recorded the user, the parent process (`powershell.exe`), elevation (`TokenElevationTypeFull`) and the full command line (`whoami.exe /groups`), which is the detail a SOC needs to spot attacker reconnaissance.

![Event 4688](screenshots/gp04-event-4688.png)

#### Test 2: Failed logons 

Ran `runas /user:CORP\joe.bob cmd` on WS01 with a wrong password, twice.

**WS01 (4625):** both failures logged with SubStatus `0xC000006A` (bad password).

![Event 4625 on WS01](screenshots/gp04-ws01-4625-query.png)

**DC01 (4771):** at first, no events. `auditpol` on DC01 showed Kerberos Authentication Service set to Success only, and `gpresult` showed GPO_All_Audit wasn't applied: it was linked to `CORP/Computers`, and DCs live in the built-in Domain Controllers OU. I linked the GPO to Domain Controllers and retested:

```powershell
New-GPLink -Name GPO_All_Audit -Target "OU=Domain Controllers,DC=corp,DC=lab,DC=internal"
```

Both failures were then logged with Status `0x18` (bad password) from `10.10.20.50` (WS01).

![Event 4771 on DC01](screenshots/gp04-dc01-4771-query.png)

**Lesson:** a GPO linked to an OU doesn't reach domain controllers. The DCs, the most important machines to audit, need their own link.

#### Test 3: Group membership changes

On DC01, added `joe.bob` to `GG_HR_Staff` and removed him again:

```powershell
Add-ADGroupMember -Identity GG_HR_Staff -Members joe.bob
Remove-ADGroupMember -Identity GG_HR_Staff -Members joe.bob -Confirm:$false
```

Both changes were logged: **4728** (added) and **4729** (removed), each showing the member, the group, and who made the change (`adm-eesa.ali`). Using named admin accounts instead of a shared Administrator makes every change traceable to a person.

![Events 4728 and 4729 on DC01](screenshots/gp04-4728-4729-test.png)

#### Test 4: Firewall packet drop 

From WS01, tried to connect to RDP on DC01. GPO_SRV_Firewall only allows RDP from the Management VLAN, so the connection failed:

```powershell
Test-NetConnection 10.10.10.10 -Port 3389
```

![RDP from WS01 blocked](screenshots/gp04-ws01-rdp-blocked.png)

DC01 logged **5152** for each dropped attempt, from `10.10.20.50` (WS01) to port 3389. TCP retries the connection, so one test produced several events. This confirms the firewall rules from GPO 3 are enforced and that dropped traffic is logged.

![Event 5152 on DC01](screenshots/gp04-dc01-5152-drops.png)

## GPO 5: GPO_All_PSLogging (PowerShell logging)

**Goal:** Record the actual code PowerShell runs, including obfuscated or Base64-encoded commands that attackers use to hide activity.

**Linked to:** `CORP/Computers` and `Domain Controllers`

**Computer Configuration → Policies → Administrative Templates → Windows Components → Windows PowerShell**

| Setting | Value | Event |
|---|---|---|
| Turn on PowerShell Script Block Logging | Enabled (invocation logging off, to reduce noise) | 4104 |
| Turn on Module Logging | Enabled, module names: `*` | 4103 |
| Turn on PowerShell Transcription | Not configured (revisit with SIEM) | — |

### Test: Encoded command 

Ran a harmless Base64-encoded command on WS01 (`powershell.exe -EncodedCommand ...`), then compared the two logs:

- **4688 (process creation):** only the unreadable Base64 string.
- **4104 (script block):** the decoded code in plain text: `Write-Output "lab-test: decoded by script block logging"`.

PowerShell logs the script after decoding it, so encoding a command hides it from the command line but not from Script Block Logging.

![4688 vs 4104 for an encoded command](screenshots/gp05-encoded-4688-vs-4104.png)

## GPO 6: GPO_Users_DriveMaps (Finance drive mapping)

**Goal:** Map the Finance share as F: for Finance staff only, without per-user setup.

**Linked to:** `CORP/Users` (user setting, so it's linked where the user accounts are)

**User Configuration → Preferences → Windows Settings → Drive Maps**

| Setting | Value |
|---|---|
| Action | Update (creates or fixes the drive, never deletes it) |
| Location | `\\DC01\Finance` |
| Drive letter / label | F: / Finance |
| Run in logged-on user's security context | Yes |
| Item-level targeting | User in group `CORP\GG_Finance_Staff` |

### Test 

| User | Department | F: mapped? | GPO applied? |
|---|---|---|---|
| sarah.khan | Finance | Yes | Yes |
| buzz.lightyear | IT | No | Yes |

The GPO applies to every user in the OU, and item-level targeting decides per item whether it runs. So `gpresult` showing a GPO as applied doesn't mean every setting in it took effect. New Finance hires get the drive as soon as they're added to `GG_Finance_Staff`.

![Finance user: F: mapped](screenshots/gp06-drivemap-finance-user.png)
![Non-Finance user: no drive](screenshots/gp06-drivemap-non-finance-user.png)

## GPO 7: GPO_All_DenySvcLogon (service account logon restrictions)

**Goal:** Stop service accounts from being used to sign in. If a service account password is stolen (e.g. through Kerberoasting), it can't be used for a desktop or RDP session.

**Linked to:** `CORP/Computers` and `Domain Controllers`. User rights are enforced by each computer, so the GPO is linked where the computers are, not where the service accounts are.

**Group:** `GG_Service_Accounts` (Global, Security), containing `svc-web`. New service accounts are protected as soon as they're added to the group.

**Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → User Rights Assignment**

| Right | Value |
|---|---|
| Deny log on locally | `CORP\GG_Service_Accounts` |
| Deny log on through Remote Desktop Services | `CORP\GG_Service_Accounts` |

"Log on as a service" and "Log on as a batch job" are left alone, since service accounts need them.

The gMSA isn't in the group: its 240-character password is generated and rotated by AD and nobody knows it, so it can't be used for an interactive logon.

### Test 

Signed in to WS01 as `CORP\svc-web` with the correct password. Windows refused: *"The sign-in method you're trying to use isn't allowed."*

![svc-web logon denied](screenshots/gp07-svc-web-logon-denied.png)

Event **4625** recorded Status **`0xC000015B`** ("not granted the requested logon type") with Logon Type 2. Compared with `0xC000006A` (wrong password), this status means **the correct password was used**. In a real environment, that would mean the account's password is compromised and must be reset.

![Event 4625 with 0xC000015B](screenshots/gp07-event-4625-0xc000015b.png)

**Note:** the svc-web password was reset during this task after the original password database was lost. Before resetting a service account, confirm which services use it, because the reset breaks any service still using the old password.

## Task 11: Backup and close-out

**GPO backup:** backed up all 9 GPOs (7 custom + 2 default) in GPMC with **Back Up All** to `C:\GPOBackups\2026-12-01`, then copied the backup off DC01 to the host and the external drive. A backup stored only on the DC would be lost with the DC. Backups don't include GPO links, so the "Linked to" sections in this doc are part of the recovery record.

![GPO backups](screenshots/gpo-backups.png)

**GPO reports:** HTML reports of each custom GPO are in [`configs/gpo-reports/`](../../configs/gpo-reports/), checked for secrets before committing.

**Checkpoint:** took a production (VSS) checkpoint of DC01 (`CHG-GPO-baseline-complete-2026-12-01`) and deleted the outdated pre-promotion checkpoint, which would have rolled back the entire domain.

**Change closed:** all 7 Change Tasks closed. The change was closed as **Successful with issues**: GPO_All_Audit wasn't initially applied to the Domain Controllers OU. This was found in testing, fixed, and applied to the later GPOs.

## Task 12: CMDB update

Added the Phase 2 machines to the ServiceNow CMDB and modeled Active Directory as a service, so the impact of an outage is visible.

**New CIs:** DC01 (Windows Server), WS01, MGMT01, GUEST01 (Computer). Each is *Virtualized by* HOST01 and *Connects to* its VLAN network CI from Phase 1. A demo CI also named DC01 was renamed `DC01-demo` to avoid duplicates.

**Service CI:** `Active Directory - corp.lab.internal`
- AD *Depends on* DC01
- WS01 and MGMT01 *Depend on* AD (GUEST01 is not domain-joined, so it doesn't)

![DC01 dependency map](screenshots/cmdb-dc01-dependency-map.png)

**Impact analysis:** if HOST01 or DC01 fails, AD goes down and neither workstation can log users on. DC01 and HOST01 are both single points of failure.

**How a real company would fix this:**
- **A second domain controller,** ideally on a different host. AD replicates between DCs automatically, so if one fails, users still log on through the other. Clients get both DCs as DNS servers.
- **More than one Hyper-V host** (a cluster), so VMs can move to another host if one fails.
- **Off-host backups** of AD (system state), not just checkpoints.

In this lab, a second DC is a possible later addition. For now the risk is accepted and documented, with checkpoints and GPO backups as the recovery plan.

## Knowledge articles

Published in the ServiceNow knowledge base for helpdesk use:

| KB | Title | Covers |
|---|---|---|
| KB0010004 | How to join a Windows computer to the corp.lab.internal domain | Network prerequisites, DNS requirement, rename and join in one step, OU placement, troubleshooting |
| KB0010007 | Helpdesk password reset and account unlock procedure | Identity verification, unlock vs. reset, password policy, AdminSDHolder limits, logging the reset |

