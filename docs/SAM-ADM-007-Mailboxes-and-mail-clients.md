# SAM-ADM-007: Mailboxes, distribution lists and mail clients

| Field | Value |
| --- | --- |
| Document ID | SAM-ADM-007 |
| Title | Mailbox types (user, shared, distribution list), mail clients and simulated email on the Stalwart server |
| Owner / Author | Techworks |
| Status | **Parts A to E complete 2026-12-16; follow-up items open.** Parts A, B and C done 2026-12-08. Part D: D2 and D3 pilot done 2026-12-09; D3 rollout to TW-CL00, 01, 02 done 2026-12-14; D1 (port 465), D4 and D5 done 2026-12-16. Part E (email from the activity script) done 2026-12-16 in test mode; first scheduled morning run still to be checked. Related change CHG-20261214-01 (non-lab devices) implemented 2026-12-14; user test of RDP and label printing pending |
| Last updated | 2026-12-16 |
| Depends on | SAM-ADM-005 (Stalwart on `twmail`, AD over LDAPS); SAM-ADM-006 (`Techworks Root CA`, twmail certificate); SAM-ADM-008 (`Software$` share on TW-FS01); SAM-ADM-001 (simulated users, AGDLP groups, activity script) |

**Search keywords:** `servicedesk`, `Mailboxes OU`, `shared mailbox`, `group account`, `distribution list`, `mailing list`, `filterRecipient`, `mail attribute`, `just-in-time provisioning`, `provisioned at mail arrival`, `Get-ADGroupMember`, `Get-ADUser -Properties mail`, `User cannot change password`, `curl smtps`, `SEARCH ALL`, `echo $?`, `exit code 127`, `GG_Finance`, `Shared Folders`, `memberOf direct membership`, `EXAMINE`, `all-staff`, `Mailing Lists`, `RCPT TO`, `fan-out`, `Get-ADObject`, `Thunderbird MSI`, `Software Installation`, `Assigned`, `hidden share`, `Software$`, `Get-AuthenticodeSignature`, `event 302`, `error 1274`, `MsiInstaller 1034`, `wrapper MSI`, `security filtering`, `GG_SW_Thunderbird`, `klist purge -li 0x3e7`, `Block Inheritance`, `Unmanaged Devices`, `Remote Desktop Users`, `Authenticated Users`, `macOS GPO`, `Invoke-SimTyping.ps1`, `Export-Clixml`, `RemoteSigned`, `Zone.Identifier`, `Unblock-File`, `not digitally signed`, `Invoke-Command`, `scheduled task as signed-in user`

## How to read this document

| If you are | Read |
| --- | --- |
| Level 1 / Level 2 technician | Purpose, the **Steps** and **Expected result** in each Part, Troubleshooting, Command reference |
| Systems administrator / engineer | All of the above, plus the **Why** notes and **Automation equivalent** |
| Architect / reviewer | Purpose, Design decisions, Change records, Open items |

Conventions as in SAM-ADM-005: click paths one click per line starting with `>`; every step has an **Expected result**; **Roadblock** notes record real problems; **▶ Run on** says which machine and shell each block runs on. Placeholders: `<user>`, `<domain-admin>`, `<password>`, `<msi-file-name>`. Angle brackets only mark the part to replace; never type them.

---

## 1. Purpose and outcome

Give the lab the three kinds of recipient that a service desk meets every day, on the internal Stalwart server, and connect real mail clients and the simulated users to them:

| Type | In this lab | Exchange Online equivalent |
| --- | --- | --- |
| User mailbox | `servicedesk@techworks.local`, an AD user (Part A) | User mailbox |
| Shared mailbox | `finance@techworks.local` on AD group `GG_Finance`, which Stalwart turns into a group account (Part B) | Shared mailbox |
| Distribution list | `all-staff@techworks.local`, a Stalwart mailing list with recipients kept by hand (Part C) | Distribution group |

The mail client (Thunderbird) is deployed to the Windows clients by Group Policy Software Installation from the `Software$` share (Part D).

The service desk mailbox is the intake for tickets: techs read it now, and GLPI polls it from SAM-ADM-010.

## 2. Design decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Service desk mailbox | Dedicated AD **user** `servicedesk` (option A, chosen 2026-12-08) | One real inbox that techs and, later, GLPI sign in to. Closest to how ticketing systems poll a mailbox |
| Name | `servicedesk@techworks.local` (chosen over `helpdesk@` and `support@`) | Matches the service desk / ticketing role; set once because GLPI and every client will use it |
| Where the account lives | New OU `Mailboxes` at the domain root | The department OUs under `Sim` have the SAM-ADM-001 user GPOs (auto logon, activity script, drive maps). A mailbox account must not get them |
| Account options | Password never expires; user cannot change password; long generated password in KeePass ("servicedesk mailbox") | Several people and a system sign in to it, so only an admin changes the password. In production: documented owner, scheduled rotation, and ideally a sign-in that cannot be used interactively |
| Shared mailboxes | AD group with a `mail` value | In Stalwart an AD group with an address becomes a **group account**: a shared mailbox, not a distribution list (Stalwart docs, Group accounts) |
| Distribution lists | Stalwart **mailing list** | The only object that copies each message to each recipient. It is local to Stalwart and **not linked to AD groups** (Stalwart support forum, 2026-09). Its address must not exist on any AD object, or the LDAP lookup answers first and the list is never checked |
| Address plan | `servicedesk@` (user), `finance@` (shared, on `GG_Finance`), `all-staff@` (list; `it-team@` dropped because the lab has no IT staff accounts yet) | Each address belongs to exactly one object |
| Mail client deployment | Thunderbird **MSI**, GPO Software Installation, computer configuration, **Assigned**, from `\\tw-fs01.techworks.local\Software$\Thunderbird` | Installs at startup with no user rights needed; the source is a UNC path every computer account can read |
| Who gets the client | Security filtering on a **deployment group** `GG_SW_Thunderbird` (computers), in new OU `IT Groups` | Pilot on one machine, then roll out by group membership, not by editing the GPO for each machine. `IT Groups` keeps infrastructure groups apart from the `Sim` simulation groups |
| Thunderbird channel | 162.0 (monthly release) MSI for now; ESR later | The MSI first downloaded was the monthly build. Swapping to ESR later doubles as a GPO package-upgrade exercise |
| Password for scripted email | Each user's mail sign-in in `%LOCALAPPDATA%\sim-mail.xml`, made with `Export-Clixml`; handed to `curl.exe` through its input | Windows encrypts it for that user on that PC. The script is in NETLOGON, which every domain user can read, so no password may be in it; input keeps it off the command line. In production: a service account or token, not user passwords |
| Non-lab devices | Own OU `Unmanaged Devices` with **Block Inheritance**, outside `Workstations` | A personal PC joined to the domain must not receive the lab or simulation GPOs (CHG-20261214-01) |

## Change record

| Field | Value |
| --- | --- |
| Change | Add service desk mailbox, shared mailbox and distribution list; deploy and configure mail clients; email from the activity script |
| Risk | Low. New objects only; no change to existing users, groups or Stalwart settings in Parts A to C. Part D adds one GPO, linked to `Workstations` but filtered to a group |
| Implementation | Parts A to E below |
| Validation | Each step's Expected result |
| Communication | Lab only; none needed. In production: notify the service desk team of the new address and how to add the mailbox; tell pilot users that Thunderbird will appear after a restart |
| Rollback (Part A) | Delete the `servicedesk` user and the `Mailboxes` OU in AD (untick "Protect from accidental deletion" first); delete the `servicedesk` account in Stalwart (Management > Directory > Accounts) |
| Rollback (Part D) | Remove the computer from `GG_SW_Thunderbird`, or unlink `Workstations - Thunderbird`. Note: because the Mozilla MSI drops its own registration (D3 roadblock), "uninstall when out of scope" may not remove Thunderbird; uninstall it from Settings > Apps if needed (to be tested) |
| Rollback (Part E) | Copy the backup `C:\LabFiles\Invoke-SimTyping-backup-2026-12-16.ps1` (TWMGMT) back to NETLOGON. It is the version from before this change, so it has the old server name; delete `sim-mail.xml` on each client |

---

## Part A: Plan, and the service desk mailbox

**Outcome:** `servicedesk@techworks.local` exists in AD, and Stalwart accepts mail for it before anyone has signed in.

| Step | What | Date | Result |
| --- | --- | --- | --- |
| A1 | Check how Stalwart finds recipients | 2026-12-08 | Passed |
| A2 | Check the simulated users and their groups | 2026-12-08 | Passed |
| A3 | Create the `Mailboxes` OU and the `servicedesk` user | 2026-12-08 | Passed |
| A4 | Mail accepted before the first sign-in | 2026-12-08 | Passed |

### A1. Check how Stalwart finds recipients (read-only)

**▶ Run on:** desktop browser, `https://twmail.techworks.local/admin`, signed in as `<domain-admin>@techworks.local`.

```
> Settings
> Authentication
> Directories
> Active Directory (techworks.local)
```

**Expected result (passed):**

| Field | Value | What it means for this phase |
| --- | --- | --- |
| Login Filter | `(&(objectClass=user)(userPrincipalName=?))` | Users sign in as `name@techworks.local` (the UPN) |
| Recipient Filter | `(\|(&(objectClass=user)(mail=?))(&(objectClass=group)(mail=?)))` | Users **and groups** with a `mail` value receive mail: Part B needs no change. (The backslash is only for this table) |
| Member Of Filter | `(&(objectClass=group)(member=?))` | |
| Member Of Attribute | `memberOf` | Group memberships come from AD |
| Primary E-mail Attribute | `mail` | The AD **E-mail** field |
| Group Object Class | `group` | AD groups become Stalwart groups |

### A2. Check the simulated users and their groups

**▶ Run on:** PowerShell on a domain machine with RSAT (here as the domain Administrator).

```
Get-ADUser -Filter 'Enabled -eq $true' -Properties mail | Sort-Object SamAccountName | Select-Object SamAccountName,UserPrincipalName,mail
```

```
Get-ADGroupMember GG_Finance | Select-Object SamAccountName
```

(and the same for `GG_GIS` and `GG_Operations`)

**Expected result (passed):**

| User | `mail` | Role group |
| --- | --- | --- |
| `amy.fin` | `amy.fin@techworks.local` | `GG_Finance` |
| `ben.gis` | `ben.gis@techworks.local` | `GG_GIS` |
| `cara.ops` | `cara.ops@techworks.local` | `GG_Operations` |

**Why it matters:** Stalwart accepts mail for an AD user only if the `mail` attribute is set. With it set, a mailbox is created when the first message arrives, not only at first sign-in.

> **Roadblock (false alarm):** in Active Directory Users and Computers the `GG_` groups looked empty. **Cause:** the list of groups only shows name, type and description; members are on each group's **Members** tab. `Get-ADGroupMember` confirmed the SAM-ADM-001 memberships were intact. **Lesson:** check membership with the Members tab or `Get-ADGroupMember`, not the folder view.

### A3. Create the `Mailboxes` OU and the `servicedesk` user

**▶ Run on:** DC-02 over RDP (Active Directory Users and Computers), or `TWMGMT` with RSAT.

1. **The OU:**

```
> right-click techworks.local
> New
> Organizational Unit
> Name: Mailboxes
> OK
```

**Expected result (passed):** in Group Policy Management, `Mailboxes` sits at the domain root with **no linked GPOs**; it inherits only the domain-level GPOs (`Default Domain Policy`, `GPO - Drive mapping`, which targets by group).

2. **The user:**

```
> right-click Mailboxes
> New
> User
> Full name: Techworks ServiceDesk
> User logon name: servicedesk @techworks.local
> Next
> password: long, generated, saved in KeePass as "servicedesk mailbox"
> untick User must change password at next logon
> tick User cannot change password
> tick Password never expires
> Next
> Finish
```

3. **The mail fields:**

```
> double-click Techworks ServiceDesk
> General
> E-mail: servicedesk@techworks.local
> Description: Service desk mailbox: ticket intake (GLPI from SAM-ADM-010)
> OK
```

**Verify:**

```
Get-ADUser servicedesk -Properties mail,PasswordNeverExpires | Select-Object SamAccountName,UserPrincipalName,mail,PasswordNeverExpires,DistinguishedName
```

**Expected result (passed):** `servicedesk`; UPN and `mail` both `servicedesk@techworks.local`; `PasswordNeverExpires True`; `CN=Techworks ServiceDesk,OU=Mailboxes,DC=techworks,DC=local`.

**Automation equivalent** (not run in this lab):

```
New-ADOrganizationalUnit -Name Mailboxes -Path "DC=techworks,DC=local"
New-ADUser -Name "Techworks ServiceDesk" -SamAccountName servicedesk -UserPrincipalName servicedesk@techworks.local -EmailAddress servicedesk@techworks.local -Path "OU=Mailboxes,DC=techworks,DC=local" -AccountPassword (Read-Host -AsSecureString "Initial") -PasswordNeverExpires $true -CannotChangePassword $true -Enabled $true
```

### A4. Mail accepted before the first sign-in

GLPI will read this mailbox without anyone signing in to it first, so the test sends mail first and signs in afterwards.

**▶ Run on:** twmail over SSH (check the prompt shows `@twmail`). The server trusts `Techworks Root CA`, so `curl` accepts the certificate.

```
printf 'From: amy.fin@techworks.local\r\nTo: servicedesk@techworks.local\r\nSubject: A4 test before first sign-in\r\n\r\nThe printer on floor 2 is offline.\r\n' > /tmp/a4-test.eml
```

```
curl --ssl-reqd smtps://twmail.techworks.local:465 --mail-from amy.fin@techworks.local --mail-rcpt servicedesk@techworks.local --user amy.fin@techworks.local --upload-file /tmp/a4-test.eml
```

```
echo $?
```

**Expected result (passed 2026-12-08):** after Amy's password, only curl's progress meter (141 bytes uploaded) and no error. `echo $?` straight after it prints `0`.

**Then, in the Stalwart admin (desktop browser):**

```
> Management
> Directory
> Accounts
```

**Expected result (passed):** `servicedesk@techworks.local`, full name `Techworks ServiceDesk`, created at 12:12:14 on 2026-12-08, the moment the message arrived. Its Inbox shows 1 message, 1 unread. Nobody had signed in to it.

**Sign in as the mailbox** (twmail; the password from KeePass):

```
curl --user servicedesk@techworks.local imaps://twmail.techworks.local/INBOX -X 'SEARCH ALL'
```

**Expected result:** `* SEARCH 1`. (Not run in Part A: the admin console showed the message in the Inbox. The mailbox's own password was proved in C3, when `servicedesk` signed in to send to the list.)

**What this proves:** Amy's AD sign-in works for sending (465); Stalwart's recipient filter found `servicedesk` in AD by its `mail` value; the account and mailbox were created just in time, when mail arrived; the mailbox's own AD password works over IMAP (993) (see the note above).

No `-v` on any of these commands: it prints the sign-in exchange, which contains the password in base64 (SAM-ADM-005 F7).

> **Roadblock:** `echo $?` printed `127`, which looked like a failed send. **Cause:** the line before it was the typo `echo$?`, so `$?` held that command's code: 127 means "command not found". curl's own result was already gone. **Lesson:** `$?` is the exit code of the **last** command only; check it immediately after the command under test.

**Part A result:** the service desk mailbox exists, receives mail before first use, and its account is kept out of user GPOs.

---

## Part B: Shared mailbox from an AD group

**Outcome:** `finance@techworks.local` is one mailbox shared by the members of `GG_Finance`, managed entirely through AD membership.

| Step | What | Date | Result |
| --- | --- | --- | --- |
| B1 | Give `GG_Finance` a mail address | 2026-12-08 | Passed |
| B2 | One copy, in the shared mailbox, visible to members | 2026-12-08 | Passed |

**Why `GG_Finance` and not a new `DL_` group:** Stalwart reads a user's groups from the `memberOf` attribute, which lists **direct** memberships only. `amy.fin` is a direct member of `GG_Finance`; she is in `DL_Finance_RW` only through `GG_Finance`, so a mail address on the `DL_` group would not give her the mailbox. Windows file permissions follow nesting; Stalwart does not. A mail-enabled role group is also the common pattern in Exchange.

### B1. Give `GG_Finance` a mail address

**▶ Run on:** DC-02 over RDP, Active Directory Users and Computers.

```
> techworks.local
> Sim
> Groups
> double-click GG_Finance
> General
> E-mail: finance@techworks.local
> OK
```

```
Get-ADGroup GG_Finance -Properties mail | Select-Object Name,mail,GroupScope
```

**Expected result (passed):** `GG_Finance  finance@techworks.local  Global`.

**Automation equivalent:** `Set-ADGroup GG_Finance -Replace @{mail="finance@techworks.local"}`

### B2. Prove it is a shared mailbox, not a distribution list

**▶ Run on:** twmail over SSH.

1. Amy's own Inbox before (Amy's password): `curl --user amy.fin@techworks.local imaps://twmail.techworks.local/INBOX -X 'SEARCH ALL'`. **Result:** `* SEARCH` (no numbers: empty).
2. Ben writes to `finance@`:

```
printf 'From: ben.gis@techworks.local\r\nTo: finance@techworks.local\r\nSubject: B2 shared mailbox test\r\n\r\nPlease send the Q4 invoice summary.\r\n' > /tmp/b2-test.eml
```

```
curl --ssl-reqd smtps://twmail.techworks.local:465 --mail-from ben.gis@techworks.local --mail-rcpt finance@techworks.local --user ben.gis@techworks.local --upload-file /tmp/b2-test.eml
```

**Result:** progress meter only, 132 bytes uploaded, no error.

3. Stalwart admin (desktop browser):

```
> Management
> Directory
> Groups
```

**Result:** `finance@techworks.local`, created 12:24:26 on 2026-12-08, the moment Ben's message arrived.

4. Amy's folder list: `curl --user amy.fin@techworks.local imaps://twmail.techworks.local/`

**Result:** her five folders, then `Shared Folders`, `Shared Folders/finance@techworks.local` and that mailbox's `INBOX`, `Deleted Items`, `Drafts`, `Junk Mail`, `Sent Items`.

5. Amy's own Inbox after: **Result:** still `* SEARCH` (empty).
6. The shared Inbox through Amy's sign-in:

```
curl --user amy.fin@techworks.local imaps://twmail.techworks.local/ -X 'EXAMINE "Shared Folders/finance@techworks.local/INBOX"'
```

**Result:** `* 1 EXISTS`.

**What this proves:** mail to the group's address is stored **once**, in the group's own mailbox; members reach it with their own sign-in under `Shared Folders`; nobody receives a personal copy. Access follows AD: add a user to `GG_Finance` and the mailbox appears at their next sign-in; remove them and it goes. No Stalwart setting was touched.

**Part B result:** a working shared mailbox, controlled by AD group membership.

---

## Part C: Distribution list (mailing list)

**Outcome:** `all-staff@techworks.local` delivers a separate copy of each message to every person on the list.

| Step | What | Date | Result |
| --- | --- | --- | --- |
| C1 | No AD object uses the address | 2026-12-08 | Passed |
| C2 | Create the mailing list | 2026-12-08 | Passed |
| C3 | Send to the list from `servicedesk` | 2026-12-08 | Passed |
| C4 | Each recipient gets a copy | 2026-12-08 | Passed |

**Why a Stalwart mailing list and not an AD group:** Part B showed that an AD group with an address is a shared mailbox. The only Stalwart object that copies a message to each recipient is the **mailing list**. It is local to Stalwart: its recipients are plain addresses, not linked to AD, so adding someone to an AD group does not add them to the list.

### C1. Check that no AD object uses the address

**▶ Run on:** PowerShell on a domain machine with RSAT.

```
Get-ADObject -Filter 'mail -eq "all-staff@techworks.local"' -Properties mail
```

**Expected result (passed):** no output.

**Why:** with an LDAP directory, Stalwart asks AD first. If AD returns an object for the address, the mailing list is never checked (Stalwart support forum, 2026-09).

### C2. Create the mailing list

**▶ Run on:** desktop browser, `https://twmail.techworks.local/admin`.

```
> Management
> Directory
> Mailing Lists
> Create
> Name: all-staff
> Domain: techworks.local
> Recipients: amy.fin@techworks.local (Enter), ben.gis@techworks.local (Enter), cara.ops@techworks.local (Enter)
> Description: All staff (distribution list)
> Save
```

**Expected result (passed):** Mailing Lists shows `all-staff@techworks.local`; the form shows the read-only **Email Address** `all-staff@techworks.local` (formed from Name and Domain) and the three recipients. **Aliases** can add more addresses for the same list; **Tenant** is padlocked (paid edition).

**Automation equivalent** (not run in this lab): `stalwart-cli create MailingList --field name=all-staff --field 'domainId=<domain id>' --field 'recipients={"amy.fin@techworks.local":true,"ben.gis@techworks.local":true,"cara.ops@techworks.local":true}'`

### C3. Send to the list from `servicedesk`

**▶ Run on:** twmail over SSH.

```
printf 'From: servicedesk@techworks.local\r\nTo: all-staff@techworks.local\r\nSubject: C3 distribution list test\r\n\r\nPlanned maintenance on Friday at 18:00.\r\n' > /tmp/c3-test.eml
```

```
curl --ssl-reqd smtps://twmail.techworks.local:465 --mail-from servicedesk@techworks.local --mail-rcpt all-staff@techworks.local --user servicedesk@techworks.local --upload-file /tmp/c3-test.eml
```

```
echo $?
```

**Expected result (passed):** after the `servicedesk` password, curl's progress meter (145 bytes uploaded), then `0`. This is also the first sign-in with the `servicedesk` password itself (left over from A4).

### C4. Each recipient gets a copy

**▶ Run on:** twmail (each asks for that user's password), then the Stalwart admin.

```
curl --user amy.fin@techworks.local imaps://twmail.techworks.local/INBOX -X 'SEARCH ALL'
```

```
curl --user ben.gis@techworks.local imaps://twmail.techworks.local/INBOX -X 'SEARCH ALL'
```

```
> Management
> Directory
> Accounts
```

**Expected result (passed):**

| Recipient | Before | After | Note |
| --- | --- | --- | --- |
| `ben.gis` | `* SEARCH 1` (SAM-ADM-005 F8 test) | `* SEARCH 1 2` | His own copy |
| `cara.ops` | No Stalwart account | Account created 12:34:32, the time of the send | Created when the list delivered to her |
| `amy.fin` | `* SEARCH` (empty) | Message in her Inbox | Result line cut off in the screenshot on 2026-12-08; confirmed in Thunderbird on 2026-12-16 (D5) |

**What this proves:** one message to one address became one copy per recipient, the opposite of Part B. The list is expanded when Stalwart accepts the address (`RCPT TO`); the sender's address is kept, so a bounce from any recipient goes back to the original sender, not to a list owner, and no `List-Id` headers are added (Stalwart docs, Mailing lists).

**Operational note (real-world support issue):** the list does not follow AD. When someone joins or leaves, the list must be edited by hand, or it goes stale: a classic "I'm not getting the all-staff emails" ticket. Automating the sync from AD group membership is an open item for SAM-ADM-023 (Ansible).

**Part C result:** a working distribution list, and a clear comparison of the three recipient types.

| | User mailbox (A) | Shared mailbox (B) | Distribution list (C) |
| --- | --- | --- | --- |
| Address | `servicedesk@` | `finance@` | `all-staff@` |
| Defined in | AD user | AD group (`mail` set) | Stalwart only |
| Storage | Its own mailbox | One shared mailbox | None: copies go to each recipient |
| Who reads it | Anyone with its password (later GLPI) | Group members, through their own sign-in | Each recipient in their own Inbox |
| Membership managed in | n/a | AD (direct membership) | Stalwart, by hand |
| Exchange Online equivalent | User mailbox | Shared mailbox | Distribution group |

---

## Part D: Thunderbird on the Windows clients (GPO Software Installation)

**Outcome:** Thunderbird installs itself on the lab's Windows clients at startup, from one copy on the file server, to the computers in one AD group; it trusts `Techworks Root CA`; Amy's client is set up with her mailbox, the shared mailbox and `servicedesk`.

| Step | What | Date | Result |
| --- | --- | --- | --- |
| D1 | Pre-checks on TW-CL00 (CA trust, ports) | 2026-12-08, 2026-12-16 | Passed (993 on 12-08, 465 on 12-16) |
| D2 | Thunderbird MSI into `Software$`, signature checked | 2026-12-09 | Passed |
| D3a | GPO `Workstations - Thunderbird`, pilot on TW-CL00 | 2026-12-09 | Passed (installed at restart) |
| D3b | Deployment group `GG_SW_Thunderbird`; roll out to TW-CL01, TW-CL02 | 2026-12-14 | Passed (all three clients) |
| D4 | Central Store created; Thunderbird ADMX templates; Certificates of the operating system (Import Enterprise Roots) | 2026-12-16 | Passed on TW-CL00, TW-CL01 and TW-CL02 |
| D5 | Thunderbird accounts: Amy (own, shared `finance@`, `servicedesk`), Ben, Cara; all-staff test | 2026-12-16 | Passed |

### D1. Pre-checks on TW-CL00 (read-only)

**▶ Run on:** TW-CL00, Windows PowerShell, signed in as `amy.fin`.

```
Get-ChildItem Cert:\LocalMachine\Root | Where-Object Subject -like '*Techworks Root CA*' | Select-Object Subject,NotAfter
```

```
Test-NetConnection twmail.techworks.local -Port 993
```

```
Test-NetConnection twmail.techworks.local -Port 465
```

**Expected result:** the root CA is listed (valid to 2036); `TcpTestSucceeded : True` for both ports. 993 passed on 2026-12-08; 465 passed on 2026-12-16.

### D2. Thunderbird MSI into `Software$`

**▶ Run on:** TWMGMT (domain-joined, signed in as `<domain-admin>`, so the copy to `Software$` needs no extra credentials), browser then Windows PowerShell.

1. Download the MSI, not the default installer:

```
> https://www.thunderbird.net/en-US/thunderbird/all
> Release channel: Extended Support Release (ESR) (this lab: the monthly release was taken, see the roadblock)
> Operating system: Windows MSI 64-bit
> Language: English (US)
> Download
```

2. Check the signature (paste as one line):

```
Get-AuthenticodeSignature "$env:USERPROFILE\Downloads\<msi-file-name>" | Select-Object Status, @{n='Signer';e={$_.SignerCertificate.Subject}}
```

**Expected result (passed):** `Valid`, `CN=Mozilla Corporation, OU=Firefox Engineering Operations, O=Mozilla Corporation, ...`.

3. Copy it to the hidden share and check:

```
Copy-Item "$env:USERPROFILE\Downloads\<msi-file-name>" '\\tw-fs01.techworks.local\Software$\Thunderbird\'
```

```
Get-ChildItem '\\tw-fs01.techworks.local\Software$\Thunderbird'
```

**Expected result (passed 2026-12-09):** one file, `Thunderbird Setup 162.0.msi` (90,136,576 bytes). The signature was checked again on the share copy: `Valid`, Mozilla Corporation.

> **Roadblock:** `Software$` did not appear when browsing `\\tw-fs01.techworks.local`. **Cause:** a share name ending in `$` is hidden from browsing by design. **Fix:** type the full path in the Explorer address bar; in PowerShell use single quotes (`'...\Software$\...'`) so `$` is not read as a variable. **Lesson:** hidden admin shares are opened by name, never found by browsing.

> **Roadblock:** the first download was `Thunderbird Setup 162.0.exe`. **Cause:** the default download button gives the per-user `.exe`; GPO Software Installation accepts only `.msi`. **Fix:** the "all downloads" page with **Windows MSI 64-bit**. The MSI taken was the monthly release (162.0), not ESR; kept for the lab, ESR swap planned as a package-upgrade exercise.

### D3a. The GPO, piloted on TW-CL00

**▶ Run on:** TWMGMT, Group Policy Management, as `<domain-admin>`.

1. Create and link:

```
> Group Policy Management
> Forest: techworks.local > Domains > techworks.local
> right-click Workstations
> Create a GPO in this domain, and Link it here...
> Name: Workstations - Thunderbird
> OK
> Workstations - Thunderbird > Details tab
> GPO Status: User configuration settings disabled
```

2. Pilot scope:

```
> Workstations - Thunderbird > Scope tab
> Security Filtering: Authenticated Users > Remove > OK
> Add... > Object Types... > tick Computers > OK
> TW-CL00 > Check Names > OK
```

3. The package:

```
> right-click Workstations - Thunderbird > Edit
> Computer Configuration > Policies > Software Settings
> right-click Software installation > New > Package...
> File name: \\tw-fs01.techworks.local\Software$\Thunderbird\Thunderbird Setup 162.0.msi
> Open
> Deploy Software: Assigned > OK
> right-click the package > Properties > Deployment tab
> tick: Uninstall this application when it falls out of the scope of management
> OK
```

**Expected result (passed):** the package shows `Mozilla Thunderbird 162.0`, Deployment state `Assigned`, Source `\\tw-fs01.techworks.local\Software$\Thunderbird\Thunderbird Setup 162.0.msi` (a UNC path, never `C:\` or a drive letter).

4. Apply and verify. **▶ Run on:** TW-CL00, elevated Windows PowerShell (check `hostname`).

```
gpupdate /force
```

Answer **Y** to the restart. After the restart:

```
gpresult /r /scope computer
```

```
Get-WinEvent -FilterHashtable @{LogName='System';ProviderName='Application Management Group Policy'} -MaxEvents 10 | Select-Object TimeCreated, Id, Message | Format-List
```

```
Test-Path 'C:\Program Files\Mozilla Thunderbird\thunderbird.exe'
```

```
Get-Package -Name '*Thunderbird*' | Select-Object Name, Version, ProviderName
```

**Expected result (passed 2026-12-09):**

| Time | Source / ID | Meaning |
| --- | --- | --- |
| 18:37:31 | 101, 103, 108, error **1274** | `gpupdate` in a live session: software installation must run before sign-in, so it waited for the restart. Expected, not a fault |
| 18:38:43 | 301 | Assignment succeeded at startup |
| 18:39:04 | **302** | Install of Mozilla Thunderbird 162.0 from `Workstations - Thunderbird` succeeded |
| 18:39:04 | 308 | Software installation settings applied |

`gpresult` listed `Workstations - Thunderbird` under Applied; `thunderbird.exe` present; `Get-Package` showed `Mozilla Thunderbird (x64 en-US) 162.0`, provider `Programs`. A second restart created no new MsiInstaller events: no install loop.

> **Roadblock (my command, wrong log):** the first event-log check searched the **Application** log for `Application Management Group Policy` and failed with *The specified providers do not write events to any of the specified logs*. **Cause:** Software Installation writes to the **System** log. **Lesson:** Software Installation events (101 to 308) are in System; Windows Installer's own events (`MsiInstaller`) are in Application.

> **Roadblock (wrapper MSI):** MsiInstaller logged event **1034** *Windows Installer removed the product ... Mozilla Thunderbird 162.0*, with no install event, and `Get-Package` shows the provider `Programs`, not `msi`. **Cause:** Mozilla's MSI is a wrapper: it runs the normal installer, then drops its own MSI registration. Thunderbird is installed; Windows Installer no longer tracks it. **Impact:** deployment works, but "uninstall when out of scope" and GPO package upgrades probably will not behave like a native MSI (to be tested in a scope-removal drill). **Lesson:** check how a vendor's MSI registers before relying on GPO removal or upgrade.

### D3b. Roll out by deployment group

**Why a group:** the pilot filtered the GPO on one computer object. Adding machines one by one in the GPO is slow and easy to get wrong; a group means "deploy to another PC" is one group membership.

> **Roadblock:** adding TW-CL01 and TW-CL02 in Security Filtering "did not find the device". **Investigation:** `Get-ADComputer -SearchBase 'OU=Workstations,...'` showed the names exactly as expected, so the object picker's search settings (Object Types without Computers, or Locations) were the likely cause. **Fix:** switched to a deployment group. The same check showed two objects that do not belong in `Workstations` (CHG-20261214-01 below) and that `Techworks00` has no computer object (stale DNS record).

1. **OU for infrastructure groups.** **▶ Run on:** TWMGMT, Active Directory Users and Computers.

```
> right-click techworks.local > New > Organizational Unit
> Name: IT Groups
> leave "Protect container from accidental deletion" ticked > OK
```

2. **The group:**

```
> right-click IT Groups > New > Group
> Group name: GG_SW_Thunderbird
> Group scope: Global, Group type: Security > OK
> GG_SW_Thunderbird > Members > Add...
> Object Types... > tick Computers > OK
> TW-CL00; TW-CL01; TW-CL02 > Check Names > OK
```

```
Get-ADGroupMember GG_SW_Thunderbird | Select-Object Name
```

**Expected result (passed 2026-12-14):** TW-CL00, TW-CL01, TW-CL02, all `computer`.

3. **Filter the GPO on the group.** **▶ Run on:** TWMGMT, Group Policy Management. Add the group **before** removing TW-CL00, so the pilot machine is never out of scope (the package has "uninstall when out of scope" ticked).

```
> Forest: techworks.local > Domains > techworks.local > Workstations
> Workstations - Thunderbird > Scope tab
> Security Filtering: Add... > GG_SW_Thunderbird > Check Names > OK
> TW-CL00$ > Remove > OK
```

**Verify** (**▶ Run on:** TWMGMT, Windows PowerShell, GroupPolicy module from RSAT):

```
Get-GPPermission -Name 'Workstations - Thunderbird' -All | Where-Object Permission -eq 'GpoApply' | Select-Object @{n='Trustee';e={$_.Trustee.Name}}, Permission
```

```
Get-GPPermission -Name 'Workstations - Thunderbird' -TargetName 'Authenticated Users' -TargetType Group
```

**Expected result (passed):** one `GpoApply` line, for `GG_SW_Thunderbird` (that is what Security Filtering shows); `Authenticated Users` keeps `GpoRead` on the Delegation tab, which computers need to read the GPO at all.

4. **On each new client** (TW-CL01, then TW-CL02; elevated **Windows PowerShell**, check `hostname`). A computer reads its group memberships at startup; purging the computer's Kerberos tickets saves one restart:

```
klist purge -li 0x3e7
```

```
gpupdate /force
```

Answer **Y** to the restart (error 1274 before it is expected, as on the pilot). After the restart:

```
gpresult /r /scope computer
```

```
Get-WinEvent -FilterHashtable @{LogName='System';ProviderName='Application Management Group Policy'} -MaxEvents 6 | Select-Object TimeCreated, Id, Message | Format-List
```

```
Test-Path 'C:\Program Files\Mozilla Thunderbird\thunderbird.exe'
```

**Expected result (passed 2026-12-14 on TW-CL01 and TW-CL02):** `gpresult` lists `Workstations - Thunderbird` under Applied and `GG_SW_Thunderbird` under *The computer is a part of the following security groups*; events 301 and 302 in the System log; `Test-Path` returns `True`.

5. **Check the pilot survived the swap.** **▶ Run on:** TW-CL00, elevated Windows PowerShell, after one restart: the same three commands.

**Expected result (passed 2026-12-14 16:37):** `GG_SW_Thunderbird` in the computer's groups (next to `TW-CL00$` and `Domain Computers`); newest event **308** *Changes to software installation settings were applied successfully*, with no removal and no new 302 (the 302 is still the 2026-12-09 pilot install); `Test-Path` `True`. Changing the filter from the computer to a group that contains it does not take the machine out of scope.

> **Roadblock (wrong shell):** `Get-WinEvent` returned *'Get-WinEvent' is not recognized as an internal or external command*. **Cause:** the elevated window was **Command Prompt** (`C:\Windows\System32>` with no `PS`), not PowerShell; `gpresult`, `gpupdate` and `klist` work in both, which hid it. **Fix:** type `powershell` in that window, then re-run. **Lesson:** a PowerShell prompt starts with `PS`; check the prompt before cmdlets.

**Automation equivalent** (not run in this lab):

```
New-ADOrganizationalUnit -Name 'IT Groups' -Path 'DC=techworks,DC=local'
New-ADGroup -Name GG_SW_Thunderbird -GroupScope Global -GroupCategory Security -Path 'OU=IT Groups,DC=techworks,DC=local'
Add-ADGroupMember GG_SW_Thunderbird -Members 'TW-CL00$','TW-CL01$','TW-CL02$'
```

(Computer accounts take a trailing `$` in PowerShell.)

**macOS note:** the MacBook (`4techworkss-mac`) is bound to AD but **does not process Group Policy**, and Software Installation relies on Windows Installer. It is not in the group. Thunderbird 128 and later need macOS 10.15 or later; on High Sierra (10.13) the last version that runs is 115 ESR, which no longer gets security updates. If installed, do it by hand from the DMG and record it as a known exception. Managed Mac deployment (MDM such as Intune or Jamf, or Munki) belongs in SAM-ADM-018 / SAM-ADM-032.

### D4. Central Store, Thunderbird policy templates and Import Enterprise Roots

**Why:** twmail's certificate comes from `Techworks Root CA`. Windows trusts it, but Thunderbird keeps its own list of trusted authorities. This setting makes Thunderbird trust what Windows trusts. Set it before anyone opens Thunderbird.

**Central Store:** a folder in SYSVOL holding the Group Policy templates for the whole domain. Once it exists, the Group Policy editor reads templates **only** from there, so it must hold the full Windows set, not just the added files. The same method is used to add other vendors' templates.

1. **Download the templates.** **▶ Run on:** TWMGMT, browser and File Explorer, normal account.

```
> https://github.com/thunderbird/policy-templates
> Code > Download ZIP
> Downloads > right-click policy-templates-master > Properties > tick Unblock (if shown) > OK
> right-click policy-templates-master > Extract All...
> C:\LabFiles > Extract
```

**Expected result (passed):** `C:\LabFiles\policy-templates-master\docs\policies\release\admx` holds `mozilla.admx`, `thunderbird.admx` and the folder `en-US` (`mozilla.adml`, `thunderbird.adml`). Use the `release` folder for the monthly version, or the matching `esr` folder for ESR.

2. **Open an admin PowerShell window without signing out.** **▶ Run on:** TWMGMT, Windows PowerShell.

```
runas /user:TECHWORKS\<domain-admin> powershell
```

**Expected result (passed):** a new window titled *running as TECHWORKS\...*; `whoami` shows the admin account.

3. **Create the Central Store from the local Windows templates.** **▶ Run on:** TWMGMT, the admin window. Run once.

```
Copy-Item 'C:\Windows\PolicyDefinitions' '\\techworks.local\SYSVOL\techworks.local\Policies\' -Recurse
```

```
Get-ChildItem '\\techworks.local\SYSVOL\techworks.local\Policies\PolicyDefinitions' -Recurse -File | Group-Object Extension | Select-Object Name, Count
```

**Expected result (passed):** 226 `.admx` and 226 `.adml`.

4. **Add the Thunderbird templates.** **▶ Run on:** TWMGMT, the admin window.

```
Copy-Item 'C:\LabFiles\policy-templates-master\docs\policies\release\admx\*.admx' '\\techworks.local\SYSVOL\techworks.local\Policies\PolicyDefinitions\'
```

```
Copy-Item 'C:\LabFiles\policy-templates-master\docs\policies\release\admx\en-US\*.adml' '\\techworks.local\SYSVOL\techworks.local\Policies\PolicyDefinitions\en-US\'
```

```
Get-ChildItem '\\techworks.local\SYSVOL\techworks.local\Policies\PolicyDefinitions' -Recurse -File -Include mozilla.*, thunderbird.* | Select-Object Name, Length
```

**Expected result (passed):** four files: `mozilla.admx`, `thunderbird.admx`, `mozilla.adml`, `thunderbird.adml`.

5. **Turn the setting on.** **▶ Run on:** TWMGMT, the admin window:

```
Start-Process mmc -ArgumentList gpmc.msc -Verb RunAs
```

```
> Forest: techworks.local > Domains > techworks.local > Workstations
> right-click Workstations - Thunderbird > Edit...
> Computer Configuration > Policies > Administrative Templates
> Mozilla > Mozilla Thunderbird > Certificates
> Certificates of the operating system > Enabled > OK
```

**Expected result (passed):** State `Enabled`; the Administrative Templates heading says the definitions were retrieved from the central store. In these templates the policy `ImportEnterpriseRoots` is displayed as **Certificates of the operating system**.

6. **Check it on a client.** **▶ Run on:** TW-CL00, Windows PowerShell.

```
gpupdate /force
```

```
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Mozilla\Thunderbird\Certificates' | Select-Object ImportEnterpriseRoots
```

**Expected result (passed 2026-12-16 on TW-CL00):** `ImportEnterpriseRoots` = `1`.

> **Roadblock:** the Central Store did not exist (*Cannot find path ... PolicyDefinitions*). **Cause:** Windows does not create it with the domain; an admin adds it. **Fix:** step 3. **Lesson:** fill it with the full Windows set first, or the built-in settings disappear from the editor.

> **Roadblock:** `Unblock-File "$env:USERPROFILE\Downloads\..."` could not find the zip. **Cause:** it was run in the `runas` window, where `$env:USERPROFILE` is the admin's profile, not the one that downloaded the file. **Fix:** extract to `C:\LabFiles`, which both accounts can read. **Lesson:** a `runas` window has its own user profile; use a neutral folder for shared files.

> **Roadblock:** the first plan said to download a release zip, but the templates repo has no Releases. **Fix:** Code > Download ZIP, then `docs\policies\release\admx`.

### D5. Accounts in Thunderbird

Thunderbird keeps a separate profile for each Windows user, so each account is set up while signed in to Windows as that user.

1. **Amy's own mailbox.** **▶ Run on:** TW-CL00, signed in as `amy.fin`.

```
> Start > Thunderbird
> Full name, Email address: amy.fin@techworks.local > Continue
> IMAP > Set up account
> fill in both server sections (scroll down for Outgoing server) > Connect
> Review updated settings > Connect
> password > tick Remember password > Continue
```

| Box | Incoming server | Outgoing server |
| --- | --- | --- |
| Hostname | `twmail.techworks.local` | `twmail.techworks.local` |
| Username | `amy.fin@techworks.local` (the UPN) | Same username as incoming server |
| Authentication method | Normal password | Normal password |
| Connection security | SSL/TLS | SSL/TLS |
| Port | 993 | 465 |

**Expected result (passed):** Amy's folders load and the Inbox holds *C3 distribution list test*. This also closes the C4 result for `amy.fin` that was cut off in the screenshot. A test message from Amy to herself arrived in her Inbox.

2. **The shared mailbox.** Same machine and user.

```
> right-click amy.fin@techworks.local > Subscribe...
> Shared Folders > finance@techworks.local > tick the folders > OK
> Shared Folders > finance@techworks.local > INBOX
```

**Expected result (passed):** *B2 shared mailbox test* from `ben.gis` opens with Amy's own sign-in. Names in italics are containers and hold no messages.

3. **The service desk mailbox.** Same machine and user.

```
> click amy.fin@techworks.local > Set Up Another Account > Email
> Techworks ServiceDesk, servicedesk@techworks.local > Continue
> the same server values, username servicedesk@techworks.local
> password from KeePass "servicedesk mailbox"
```

**Expected result (passed):** a second account; its Inbox holds *A4 test before first sign-in*. In production this account belongs on a technician's PC; here it proves the mailbox in a mail client.

4. **Ben and Cara (added to the plan).** Signed in to Windows as `ben.gis` (TW-CL01) and as `cara.ops`: the same steps as Amy's own mailbox. No Finance folders, because neither is in `GG_Finance`.

**Expected result (passed):** both mailboxes load.

5. **All-staff test.** Cara sent *D5 all-staff test* to `all-staff@techworks.local` from Thunderbird.

**Expected result (passed 2026-12-16 14:49):** a copy in the Inbox of Amy, Ben and Cara.

> **Roadblock:** *Please resolve the following errors: Hostname*, although the incoming Hostname had a green tick. **Investigation:** `Test-NetConnection` to port 993 succeeded, and a TLS test from PowerShell returned the issuer `Techworks Root CA`, so the server and certificate were good. **Cause:** the form is longer than the window, and the outgoing Hostname further down was empty. **Fix:** scroll down and fill in Outgoing server. **Lesson:** test the server and the certificate separately, then look for what the form is not showing.

> **Roadblock:** `Test-NetConnection -Port 993` returned `False`. **Cause:** the server name was left out, so Windows tested `internetbeacon.msedge.net`. **Lesson:** read `ComputerName` in the output before trusting the result.

> **Roadblock:** Amy's setup hung on *Account created. Discovering address books and calendars...*, then showed *Error Creating Account*. **Likely cause (not confirmed):** the account already existed and setup tried to create it again. **Result:** the account worked.

> **Roadblock:** TW-CL01 would not start in VMware Workstation: *another process has locked a portion of the file*. **Investigation:** `vmware-vmx.exe` processes showed only the other two VMs; the lock file in `C:\clones\Windows 11 x64-cl1.vmdk.lck` was from 2026-12-14 and named process 24124, which was now an unrelated `svchost`. **Cause:** a stale lock; Windows had reused the process number, so VMware probably took the owner to be still running. **Fix:** rename the `.lck` folder to `.lck.old`, then power on. **Lesson:** check who owns a lock before removing it, and rename instead of deleting. Never do this while the VM is running.

Messages made by hand with `curl` show the current time in Thunderbird because they have no `Date:` header.

---

## Part E: Email from the activity script

**Outcome:** the SAM-ADM-001 activity script (`\\TECHWORKS\NETLOGON\Sim\Invoke-SimTyping.ps1`, started at sign-in by the task `Sim Typing`) also sends email as each simulated user, and its file activity uses the DFS shares again.

| Step | What | Date | Result |
| --- | --- | --- | --- |
| E1 | Repair the file server path in the script | 2026-12-16 | Passed |
| E2 | Send a message with `curl.exe` from Windows | 2026-12-16 | Passed |
| E3 | Save each user's mail sign-in, encrypted | 2026-12-16 | Passed (TW-CL01 done remotely) |
| E4 | Install the new script | 2026-12-16 | Passed |
| E5 | Test all three users from TWMGMT | 2026-12-16 | Passed |

### E1. Repair the file server path

The script still used `\\Techworks-DC01\<department>`. That name went away with the DC rename (INC-20261208-01, SAM-ADM-008), so its file actions failed. **▶ Run on:** TWMGMT, PowerShell as `<domain-admin>`. Back up first:

```
Copy-Item '\\techworks.local\NETLOGON\Sim\Invoke-SimTyping.ps1' 'C:\LabFiles\Invoke-SimTyping-backup-2026-12-16.ps1'
```

```
(Get-Content '\\techworks.local\NETLOGON\Sim\Invoke-SimTyping.ps1' -Raw).Replace('\\Techworks-DC01\','\\techworks.local\shares\') | Set-Content '\\techworks.local\NETLOGON\Sim\Invoke-SimTyping.ps1' -NoNewline
```

**Expected result (passed):** lines 5 and 21 use `\\techworks.local\shares\`. The shares were rebuilt empty, so a file `sim-start.txt` was added to Finance, GIS and Operations for the script to read and change.

### E2. Send a message from Windows

**▶ Run on:** TW-CL00, Windows PowerShell, signed in as `amy.fin`. Use `curl.exe`; plain `curl` is another command in Windows PowerShell.

```
"From: amy.fin@techworks.local`r`nTo: ben.gis@techworks.local`r`nDate: $((Get-Date).ToUniversalTime().ToString('r'))`r`nSubject: E1 test from PowerShell`r`n`r`nHi Ben, please send me the parcel report.`r`n" | Set-Content "$env:TEMP\sim-mail.eml" -Encoding ascii
```

```
curl.exe --ssl-reqd smtps://twmail.techworks.local:465 --mail-from amy.fin@techworks.local --mail-rcpt ben.gis@techworks.local --user amy.fin@techworks.local --upload-file "$env:TEMP\sim-mail.eml"
```

**Expected result (passed 15:18):** the progress table, no `curl: (` line, and the message in Ben's Inbox.

### E3. Save each user's mail sign-in

**▶ Run on:** each client, Windows PowerShell (not elevated), signed in as that client's user.

```
Get-Credential -UserName "${env:USERNAME}@techworks.local" -Message 'Mail password for the simulation' | Export-Clixml "$env:LOCALAPPDATA\sim-mail.xml"
```

```
(Import-Clixml "$env:LOCALAPPDATA\sim-mail.xml").UserName
```

**Expected result:** the user's own address. Only that user on that PC can open the file. Repeat after a password change.

### E4. Install the new script

The new version adds `Invoke-MailActivity` (about every second round: one message to a random colleague or to `servicedesk`) and a `-Test` switch (one file action and one email, no typing). Results go to `Documents\simulation.log`.

```
> Downloads > right-click Invoke-SimTyping.ps1 > Properties > tick Unblock > OK
> copy it to C:\LabFiles
```

**▶ Run on:** TWMGMT, PowerShell as `<domain-admin>`.

```
Copy-Item 'C:\LabFiles\Invoke-SimTyping.ps1' '\\techworks.local\NETLOGON\Sim\Invoke-SimTyping.ps1'
```

```
Get-Item '\\techworks.local\NETLOGON\Sim\Invoke-SimTyping.ps1' -Stream * | Select-Object Stream, Length
```

**Expected result (passed after the roadblock below):** no `Zone.Identifier` stream.

### E5. Test all three users from TWMGMT

**Why a scheduled task:** a remote command runs as the admin, but the script only runs for the simulated users and only they can open their `sim-mail.xml`. A temporary task with `-LogonType Interactive` runs inside the session of the user who is already signed in, with no password and no sign-out.

**▶ Run on:** TWMGMT, PowerShell as `<domain-admin>` (change the computer and the user name for each client).

```
Invoke-Command -ComputerName TW-CL00 -ScriptBlock {
    $a = New-ScheduledTaskAction -Execute 'powershell.exe' -Argument '-File \\TECHWORKS\NETLOGON\Sim\Invoke-SimTyping.ps1 -Test'
    $p = New-ScheduledTaskPrincipal -UserId 'TECHWORKS\amy.fin' -LogonType Interactive
    $s = New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries
    Register-ScheduledTask -TaskName 'Sim Test' -Action $a -Principal $p -Settings $s -Force | Out-Null
    Start-ScheduledTask -TaskName 'Sim Test'; Start-Sleep -Seconds 15
    Unregister-ScheduledTask -TaskName 'Sim Test' -Confirm:$false
    Get-Content 'C:\Users\amy.fin*\Documents\simulation.log' -Tail 2
}
```

**Expected result (passed 20:06 to 20:56):** `MAIL_SEND` and the file actions `SUCCESS` for all three users. `OTHER_DEPT_ATTEMPT` is `FAILED: Access ... is denied`, which is correct: the permissions hold. (Exception: `cara.ops` may read GIS.) The same run confirmed `ImportEnterpriseRoots` = `1` on TW-CL01 and TW-CL02 (D4).

> **Roadblock:** the file activity had been failing unnoticed. **Cause:** the old server name was written into the script, and the script only records errors in its own log. SAM-ADM-008 had corrected the drive maps but not the script. **Lesson:** after a server rename, search scripts and scheduled tasks for the old name, and have someone read the logs.

> **Roadblock:** *The file ... is not digitally signed*, although the command had `-ExecutionPolicy Bypass`. **Cause:** a workstation GPO sets `RemoteSigned`, which overrides the command line, and Windows treats a name with dots (`\\techworks.local\...`) as the internet zone. **Fix:** the short name `\\TECHWORKS\NETLOGON\...`. The policy was not loosened.

> **Roadblock:** the same message came back with the short name after E4. **Cause:** the script still carried the `Zone.Identifier` mark of a downloaded file, and copying keeps it. **Fix:** check that the file is the expected one (size 5,053 bytes), then `Unblock-File` on the NETLOGON copy. **Lesson:** check the streams after installing a downloaded script.

> **Roadblock:** Ben's email failed: *Could not find file ... sim-mail.xml*. **Cause (likely):** E3 was run as another user on TW-CL01. RDP as `ben.gis` was refused, which is correct for a standard user. **Fix:** from TWMGMT, a temporary task in Ben's session created the file. This put his password in a plain text file in his own profile for about 20 seconds, then deleted it. Acceptable for a simulated lab user only; do not do this with a real person's password.

**Part E result:** the three simulated users exchange mail and write to `servicedesk`, which gives GLPI (SAM-ADM-010) ticket-like messages to collect.

---

## Related change CHG-20261214-01: non-lab devices out of the lab GPOs

| Field | Value |
| --- | --- |
| Change | Move the household PC `4TECHWORKS` (domain-joined, used only to RDP in and print shipping labels) out of `Workstations` into new OU `Unmanaged Devices` with Block Inheritance; disable the stale computer object `TESTBENCH` |
| Reason | Found during D3b: `4TECHWORKS` received nine domain GPOs, including both **Sim** policies (user-activity simulation) and the Workstations policies. `TESTBENCH` is an old object; the hardware is now the Proxmox host `pve02` |
| Risk | Medium for the household PC: removing GPOs could remove RDP access or a printer. Checked first (below) |
| Implementation | Steps 1 to 4 below, outside the PC's working hours |
| Validation | RDP by the household user and by the admin account; one test label printed; `gpresult` shows only Local Group Policy |
| Communication | Told the PC's user before and after; asked her to test RDP and a label |
| Rollback | Move `4TECHWORKS` back to `Workstations` and run `gpupdate /force`; re-enable `TESTBENCH` |

### 1. What the PC depended on (read-only)

**▶ Run on:** 4TECHWORKS, elevated Windows PowerShell.

```
gpresult /r /scope computer
```

**Result:** Default Domain Policy, GPO-Workstation-Remote-Administration, Workstations - Power Management, GPO-Workstation-Remote-Management, GPO-Workstation-Powershell-Policy, Allow ICMPv4, Sim - Audit Policy, Sim - Client Settings, Workstations - Wait for network.

```
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services' -Name fDenyTSConnections
```

```
Get-ItemProperty 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name fDenyTSConnections
```

**Result:** the policy value does not exist; the local value is `0`. **RDP is enabled locally, not by GPO** (it was set up before the domain had an RDP policy).

```
Get-LocalGroupMember 'Remote Desktop Users'
```

**Result:** the household user's **local** account, and `NT AUTHORITY\Authenticated Users` (see the finding below).

```
Get-LocalGroupMember Administrators
```

**Result:** local Administrator, two local accounts, `TECHWORKS\Domain Admins`, `TECHWORKS\Workstation-Admins`. Domain Admins was added locally at domain join, so the admin account keeps RDP access without any GPO.

```
Get-Printer | Select-Object Name, Type, PortName, DriverName
```

**Result:** the label printer `POLONO PL60` is `Local` on `USB001`: installed on the PC, not by policy. (Printers marked "(redirected)" belong to the open RDP session.)

### 2. Create the OU and block inheritance

**▶ Run on:** TWMGMT.

```
> Active Directory Users and Computers
> right-click techworks.local > New > Organizational Unit
> Name: Unmanaged Devices (protected from accidental deletion) > OK
> Group Policy Management
> right-click Unmanaged Devices > Block Inheritance
```

**Expected result:** a blue **!** on the OU in GPMC.

### 3. Move the PC

```
> Active Directory Users and Computers
> Workstations > right-click 4TECHWORKS > Move...
> Unmanaged Devices > OK
```

**▶ Run on:** 4TECHWORKS: `gpupdate /force`, then `gpresult /r /scope computer`.

**Expected result:** `Default Domain Policy` and `Local Group Policy` only. (Block Inheritance stops every inherited link except **Enforced** ones; the Default Domain Policy link at the domain root is Enforced, padlock icon in GPMC, so it still applies. It carries the domain's password and account rules.)

**Result (passed 2026-12-14 16:25):** `CN=4TECHWORKS,OU=Unmanaged Devices,...`; applied: Default Domain Policy, Local Group Policy. The Sim and Workstations GPOs are gone.

```
Get-NetFirewallRule -PolicyStore ActiveStore -DisplayGroup 'Remote Desktop' | Select-Object DisplayName, Enabled, PolicyStoreSourceType
```

**Result (passed):** Remote Desktop Shadow (TCP-In), User Mode (UDP-In) and User Mode (TCP-In), all `True`, all `Local`. RDP does not depend on any GPO.

> **Roadblock:** the first `gpupdate /force` failed: *Windows could not apply the registry-based policy settings for the Group Policy object LocalGPO* (System log, Group Policy event **1096**). **Cause:** a damaged local policy file, `C:\Windows\System32\GroupPolicy\Machine\Registry.pol`. While it is damaged, policy processing stops and the PC keeps its old results. **Fix:** `Rename-Item 'C:\Windows\System32\GroupPolicy\Machine\Registry.pol' 'Registry.pol.bak'`, then `gpupdate /force`: both Computer and User policy updated. (Rollback: rename it back.) **Lesson:** event 1096 naming LocalGPO points at the machine's own `Registry.pol`, not at a domain GPO.

> **Roadblock:** after "moving" the PC, `gpresult` and `Get-ADComputer` on **both** DCs still showed `OU=Workstations`. **Cause:** ADUC showed the `Workstations` OU as empty (*There are no items to show in this view*) although AD held six computers there: a view filter hid them, so the move had never been made. **Fix:** moved it with PowerShell, then cleared View > Filter Options > Show all types of objects:

```
Get-ADComputer 4TECHWORKS | Move-ADObject -TargetPath 'OU=Unmanaged Devices,DC=techworks,DC=local'
```

**Lesson:** when ADUC and PowerShell disagree, trust `Get-ADComputer`; check each DC with `-Server` to tell a missing change from slow replication.

### 4. TESTBENCH

```
> Workstations > right-click TESTBENCH > Disable Account
> Properties > Description: Disabled 2026-12-14, hardware now pve02 (Proxmox); delete after 2026-12-21
```

```
Get-ADComputer TESTBENCH | Select-Object Name, Enabled
```

**Result (passed 2026-12-14):** `Enabled False`. Disable first, delete a week later: if anything depended on it, re-enabling is instant.

### Findings

- **`Authenticated Users` in Remote Desktop Users** on the household PC: any domain account (including the simulated users) could RDP in. Planned fix, after the move:

```
Remove-LocalGroupMember -Group 'Remote Desktop Users' -Member 'NT AUTHORITY\Authenticated Users'
```

  **Result (done 2026-12-14 16:29):** `Get-LocalGroupMember 'Remote Desktop Users'` lists only the household user's local account. The admin account still gets in through local Administrators (`TECHWORKS\Domain Admins`).
- **Domain Admin sign-ins on a less-trusted PC** leave those credentials cached there. Better practice: a separate workstation-admin account, or LAPS for the local Administrator password (SAM-ADM-015 / 031).

---

## Open items

- [x] Part A: service desk mailbox (2026-12-08).
- [x] Part B: shared mailbox `finance@` on `GG_Finance` (2026-12-08).
- [x] Part C: distribution list `all-staff@` as a Stalwart mailing list (2026-12-08).
- [x] D2, D3a: Thunderbird MSI on `Software$`; GPO pilot on TW-CL00 (2026-12-09).
- [x] D3b: `IT Groups` OU, `GG_SW_Thunderbird`, filter swap, TW-CL01 and TW-CL02 installed, TW-CL00 unaffected (2026-12-14).
- [x] D1: port 465 from TW-CL00 (2026-12-16).
- [x] D4: Central Store created, Thunderbird templates added, Import Enterprise Roots on and confirmed on TW-CL00 (2026-12-16).
- [x] D4: `ImportEnterpriseRoots` = 1 on TW-CL01 and TW-CL02 (2026-12-16).
- [x] D5: Thunderbird accounts for Amy (own, `finance@`, `servicedesk`), Ben and Cara; all-staff test (2026-12-16).
- [ ] TW-CL01 host: delete `C:\clones\Windows 11 x64-cl1.vmdk.lck.old` once the VM has run normally for a few days.
- [ ] Scope-removal drill: take a client out of `GG_SW_Thunderbird` and see whether the wrapper MSI is uninstalled.
- [ ] Swap to the ESR MSI (GPO package upgrade exercise).
- [x] CHG-20261214-01: 4TECHWORKS in `Unmanaged Devices`; only Default Domain Policy and Local Group Policy apply; RDP firewall rules Local; `Authenticated Users` removed from Remote Desktop Users (2026-12-14).
- [ ] CHG-20261214-01 validation: household user RDPs in and prints one test label; then close the change.
- [ ] Delete the `TESTBENCH` object after 2026-12-21 (and any DNS record).
- [ ] SAM-ADM-015: move admin groups (`DL_twmail_admins`, `GG_Linux_admins` etc.) into `IT Groups`; find which GPO added `Authenticated Users` to Remote Desktop Users; stale `Techworks00` DNS record; workstation admin account / LAPS.
- [ ] SAM-ADM-018 / 032: macOS software deployment (MDM or Munki); the MacBook on High Sierra is unsupported by current Thunderbird.
- [ ] Optional: shared mailboxes for `GG_GIS` and `GG_Operations` the same way.
- [x] Part E: email from the SAM-ADM-001 activity script; tested for all three users (2026-12-16).
- [ ] Part E: check `simulation.log` after the first scheduled morning run (until 11:50).
- [ ] SAM-ADM-001: its script listing (Appendix A) is the old version; replace it or point here.
- [ ] Later (SAM-ADM-023, Ansible): sync mailing-list recipients from AD group membership.

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `curl: (55) RCPT failed: 550` sending to a new AD user | `mail` attribute empty, or AD replication not caught up | Set **E-mail** in ADUC; wait about 3 minutes; retry |
| AD group looks empty in ADUC | Members are not shown in the folder view | Members tab, or `Get-ADGroupMember <group>` |
| `echo $?` gives 127 after a working command | A command between them failed (e.g. a typo) | Check `$?` immediately after the command under test |
| A shared mailbox does not appear for a member | Membership is refreshed at sign-in; or the user is in the group only through nesting | Sign in again; make the user a **direct** member of the mail-enabled group |
| Mail to a mailing list address rejected with `550 5.1.1` | An AD object has the same `mail` value (AD answers first), or the list is empty or disabled | `Get-ADObject -Filter 'mail -eq "<address>"'`; check the list's recipients |
| Someone missing from a distribution list | Lists do not follow AD groups | Edit the list's recipients (Management > Directory > Mailing Lists) |
| AD user missing from Stalwart's account list | Accounts are created at first mail or sign-in | Send a message to the user, or sign in once |
| `Software$` not visible on the server | Hidden share (`$`) | Type the full UNC path; single quotes in PowerShell |
| Software Installation refuses the file | It is an `.exe` | Download the vendor's MSI |
| Events 101/108 with error 1274 after `gpupdate` | Software installation only runs at startup | Restart; check for 301 and 302 |
| `Get-WinEvent` "providers do not write events to any of the specified logs" | Wrong log for that provider | Application Management Group Policy is in **System**; MsiInstaller in **Application** |
| MsiInstaller 1034 "removed the product" right after a GPO install | Vendor wrapper MSI drops its registration | Check the program is present (`Test-Path`, `Get-Package`); expect GPO removal/upgrade to behave differently |
| A computer is not found when adding it to a GPO or group | Object Types excludes Computers, or Locations is not the domain | Object Types > Computers; Locations > techworks.local; confirm the name with `Get-ADComputer` |
| New group membership not applied to a computer | Computer reads its groups at startup | `klist purge -li 0x3e7`, `gpupdate /force`, restart |
| A personal or non-lab PC gets lab GPOs | It sits in `Workstations` | Move it to `Unmanaged Devices` (Block Inheritance) |
| Default Domain Policy still applies under Block Inheritance | Its link is Enforced | Expected; Enforced links override Block Inheritance |
| `gpupdate` fails: "could not apply the registry-based policy settings for ... LocalGPO" (event 1096) | Damaged `C:\Windows\System32\GroupPolicy\Machine\Registry.pol` | Rename it to `Registry.pol.bak`; `gpupdate /force` |
| An OU looks empty in ADUC but PowerShell finds objects | ADUC view filter | View > Filter Options > Show all types of objects; F5 |
| A computer still shows the old OU after a move | Move not made, or replication | `Get-ADComputer <name> -Server <each DC>`; `Move-ADObject` |
| A Mac does not get a GPO | macOS does not process Group Policy | Use an MDM or Munki |
| `'Get-WinEvent' is not recognized as an internal or external command` | The window is Command Prompt, not PowerShell | Type `powershell`, or open Windows PowerShell; the prompt must start with `PS` |
| Not sure which group a GPO is filtered on | Security Filtering = trustees with **Apply** | `Get-GPPermission -Name '<GPO>' -All`, look for `GpoApply` |
| *Cannot find path ... PolicyDefinitions* in SYSVOL | No Central Store yet | Copy `C:\Windows\PolicyDefinitions` into the SYSVOL `Policies` folder (D4) |
| A file in Downloads is not found in a `runas` window | `$env:USERPROFILE` is the admin's profile there | Use a neutral folder such as `C:\LabFiles` |
| Thunderbird setup: error on Hostname, but it has a green tick | The outgoing Hostname further down the form is empty | Scroll down; fill in Outgoing server |
| `Test-NetConnection` shows `internetbeacon.msedge.net` | No server name in the command | `Test-NetConnection <server> -Port <port>` |
| A shared mailbox is missing in Thunderbird | Not subscribed | Right-click the account > Subscribe... > Shared Folders |
| VMware: *another process has locked a portion of the file* | VM already running, or a stale `.lck` folder | Check `vmware-vmx.exe` processes; if the VM is not running, rename the disk's `.lck` folder |
| A script on NETLOGON *is not digitally signed* | `RemoteSigned` GPO, plus a path with dots or a `Zone.Identifier` mark | Use `\\TECHWORKS\...`; check the file, then `Unblock-File` |
| `MAIL_SEND` failed: *Could not find file ... sim-mail.xml* | Sign-in not saved for this user on this PC | Repeat E3 as that user |
| `MAIL_SEND` failed: `curl error 67` | Sign-in refused: wrong or changed password | Repeat E3 as that user |

## Command reference

| Task | Command |
| --- | --- |
| AD users and their `mail` values | `Get-ADUser -Filter 'Enabled -eq $true' -Properties mail \| Select-Object SamAccountName,UserPrincipalName,mail` |
| Members of a group | `Get-ADGroupMember <group> \| Select-Object SamAccountName` |
| Set a user's mail address | `Set-ADUser <user> -EmailAddress <user>@techworks.local` |
| Check one account's mail fields | `Get-ADUser <user> -Properties mail,PasswordNeverExpires \| Select-Object SamAccountName,UserPrincipalName,mail,PasswordNeverExpires,DistinguishedName` |
| Send a test message over SMTPS | `curl --ssl-reqd smtps://twmail.techworks.local:465 --mail-from <from> --mail-rcpt <to> --user <from> --upload-file <file>.eml` |
| Exit code of the last command | `echo $?` |
| Give an AD group a mail address | `Set-ADGroup <group> -Replace @{mail="<name>@techworks.local"}` |
| Does any AD object use an address | `Get-ADObject -Filter 'mail -eq "<address>"' -Properties mail` |
| Open a shared mailbox's Inbox read-only | `curl --user <user>@techworks.local imaps://twmail.techworks.local/ -X 'EXAMINE "Shared Folders/<group address>/INBOX"'` |
| Count messages in an inbox | `curl --user <user>@techworks.local imaps://twmail.techworks.local/INBOX -X 'SEARCH ALL'` |
| Check a file's digital signature | `Get-AuthenticodeSignature <file> \| Select-Object Status, @{n='Signer';e={$_.SignerCertificate.Subject}}` |
| List a hidden share | `Get-ChildItem '\\<server>\<share>$'` |
| GPOs applied to the computer | `gpresult /r /scope computer` |
| Software Installation events | `Get-WinEvent -FilterHashtable @{LogName='System';ProviderName='Application Management Group Policy'} -MaxEvents 10` |
| Windows Installer events | `Get-WinEvent -FilterHashtable @{LogName='Application';ProviderName='MsiInstaller'} -MaxEvents 5` |
| Installed program and its provider | `Get-Package -Name '*<name>*' \| Select-Object Name, Version, ProviderName` |
| Computers in an OU | `Get-ADComputer -Filter * -SearchBase '<OU DN>' \| Select-Object Name, Enabled` |
| Who a GPO applies to (Security Filtering) | `Get-GPPermission -Name '<GPO>' -All \| Where-Object Permission -eq 'GpoApply'` |
| Add computers to a group | `Add-ADGroupMember <group> -Members '<computer>$','<computer>$'` |
| Refresh a computer's group memberships | `klist purge -li 0x3e7` then `gpupdate /force` |
| Disable a computer object | `Disable-ADAccount -Identity '<computer>$'` |
| Move a computer to another OU | `Get-ADComputer <name> \| Move-ADObject -TargetPath '<OU DN>'` |
| Where is an object, on a given DC | `Get-ADComputer <name> -Server <dc>.techworks.local \| Select-Object DistinguishedName` |
| RDP firewall rules and their source | `Get-NetFirewallRule -PolicyStore ActiveStore -DisplayGroup 'Remote Desktop' \| Select-Object DisplayName, Enabled, PolicyStoreSourceType` |
| Last Group Policy processing failure | `Get-WinEvent -FilterHashtable @{LogName='System';ProviderName='Microsoft-Windows-GroupPolicy';Id=1096} -MaxEvents 1` |
| Who may RDP in / who is local admin | `Get-LocalGroupMember 'Remote Desktop Users'` / `Get-LocalGroupMember Administrators` |
| Is RDP set by policy or locally | `Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services' -Name fDenyTSConnections` / `Get-ItemProperty 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name fDenyTSConnections` |
| Installed printers | `Get-Printer \| Select-Object Name, Type, PortName, DriverName` |
| Open PowerShell as another account | `runas /user:TECHWORKS\<domain-admin> powershell` |
| Open Group Policy Management from a `runas` window | `Start-Process mmc -ArgumentList gpmc.msc -Verb RunAs` |
| Count the templates in the Central Store | `Get-ChildItem '\\techworks.local\SYSVOL\techworks.local\Policies\PolicyDefinitions' -Recurse -File \| Group-Object Extension \| Select-Object Name, Count` |
| Does Windows trust a mail server's certificate (one line) | `$c = New-Object Net.Sockets.TcpClient('<server>',993); $s = New-Object Net.Security.SslStream($c.GetStream()); $s.AuthenticateAsClient('<server>',$null,'Tls12',$false); $s.RemoteCertificate.Issuer; $c.Close()` |
| Who is signed in on a remote PC | `Invoke-Command -ComputerName <pc> -ScriptBlock { quser }` |
| Which execution policy applies, and from where | `Get-ExecutionPolicy -List` |
| Is a file marked as downloaded | `Get-Item <file> -Stream *` (look for `Zone.Identifier`) |
| Quick test of the activity script | `powershell -File \\TECHWORKS\NETLOGON\Sim\Invoke-SimTyping.ps1 -Test` |
| Read the activity log | `Get-Content "$env:USERPROFILE\Documents\simulation.log" -Tail 8` |
| Running VMware VMs, hidden ones included | `Get-CimInstance Win32_Process -Filter "Name='vmware-vmx.exe'" \| Select-Object ProcessId, CreationDate, CommandLine \| Format-List` |
| Does Thunderbird trust the Windows store (policy) | `Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Mozilla\Thunderbird\Certificates' \| Select-Object ImportEnterpriseRoots` |

## Document history

| Date | Change | By |
| --- | --- | --- |
| 2026-12-08 | First issue: purpose, design decisions (three recipient types, Stalwart group vs mailing list), change record, Part A (recipient filter check, users and groups, `Mailboxes` OU, `servicedesk` user, mail before first sign-in) | Techworks |
| 2026-12-08 | Added Part B (shared mailbox `finance@` on `GG_Finance`; direct-membership design note; one-copy test) | Techworks |
| 2026-12-08 | Added Part C (mailing list `all-staff@`, AD address check, fan-out test, comparison of the three recipient types); A4 password test closed by C3 | Techworks |
| 2026-12-14 | Added Part D so far: MSI to `Software$`, GPO Software Installation pilot on TW-CL00, deployment group rollout; roadblocks (hidden share, .exe vs .msi, wrong event log, wrapper MSI, object picker); macOS note. Added CHG-20261214-01 (household PC to `Unmanaged Devices`, TESTBENCH disabled). Phase numbers updated to the 2026-12-08 renumbering (GLPI 010, Ansible 023) | Techworks |
| 2026-12-14 | CHG-20261214-01 implemented: move done by PowerShell; roadblocks added (damaged local Registry.pol, event 1096; ADUC view filter); Default Domain Policy explained (Enforced); RDP firewall rules Local; `Authenticated Users` removed from Remote Desktop Users | Techworks |
| 2026-12-14 | D3b complete: `GG_SW_Thunderbird` (TW-CL00, 01, 02), Security Filtering swapped to the group (verified with `Get-GPPermission`), Thunderbird installed on TW-CL01 and TW-CL02, TW-CL00 unaffected by the swap; roadblock added (cmdlet run in Command Prompt) | Techworks |
| 2026-12-16 | D1 complete (port 465). D4 complete: Central Store created, Thunderbird templates added, Certificates of the operating system enabled and confirmed on TW-CL00; three roadblocks added | Techworks |
| 2026-12-16 | D5 complete: Thunderbird accounts for Amy (own, shared, `servicedesk`), Ben and Cara; all-staff test from a mail client; four roadblocks added, including the stale VMware lock on TW-CL01 | Techworks |
| 2026-12-16 | Part E complete: activity script repaired (old server name), email and `-Test` added, tested for all three users from TWMGMT; D4 confirmed on TW-CL01 and TW-CL02; four roadblocks added | Techworks |