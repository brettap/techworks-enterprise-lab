# SAM-ADM-007: Mailboxes, distribution lists and mail clients

| Field | Value |
| --- | --- |
| Document ID | SAM-ADM-007 |
| Title | Mailbox types (user, shared, distribution list), mail clients and simulated email on the Stalwart server |
| Owner / Author | Techworks |
| Status | **In progress.** Parts A, B and C done 2026-12-08 |
| Last updated | 2026-12-08 |
| Depends on | SAM-ADM-005 (Stalwart on `twmail`, AD over LDAPS); SAM-ADM-006 (`Techworks Root CA`, twmail certificate); SAM-ADM-001 (simulated users, AGDLP groups, activity script) |

**Search keywords:** `servicedesk`, `Mailboxes OU`, `shared mailbox`, `group account`, `distribution list`, `mailing list`, `filterRecipient`, `mail attribute`, `just-in-time provisioning`, `provisioned at mail arrival`, `Get-ADGroupMember`, `Get-ADUser -Properties mail`, `User cannot change password`, `curl smtps`, `SEARCH ALL`, `echo $?`, `exit code 127`, `GG_Finance`, `Shared Folders`, `memberOf direct membership`, `EXAMINE`, `all-staff`, `Mailing Lists`, `RCPT TO`, `fan-out`, `Get-ADObject`

## How to read this document

| If you are | Read |
| --- | --- |
| Level 1 / Level 2 technician | Purpose, the **Steps** and **Expected result** in each Part, Troubleshooting, Command reference |
| Systems administrator / engineer | All of the above, plus the **Why** notes and **Automation equivalent** |
| Architect / reviewer | Purpose, Design decisions, Change record, Open items |

Conventions as in SAM-ADM-005: click paths one click per line starting with `>`; every step has an **Expected result**; **Roadblock** notes record real problems; **▶ Run on** says which machine and shell each block runs on. Placeholders: `<user>`, `<domain-admin>`, `<password>`. Angle brackets only mark the part to replace; never type them.

---

## 1. Purpose and outcome

Give the lab the three kinds of recipient that a service desk meets every day, on the internal Stalwart server, and connect real mail clients and the simulated users to them:

| Type | In this lab | Exchange Online equivalent |
| --- | --- | --- |
| User mailbox | `servicedesk@techworks.local`, an AD user (Part A) | User mailbox |
| Shared mailbox | `finance@techworks.local` on AD group `GG_Finance`, which Stalwart turns into a group account (Part B) | Shared mailbox |
| Distribution list | `all-staff@techworks.local`, a Stalwart mailing list with recipients kept by hand (Part C) | Distribution group |

The service desk mailbox is the intake for tickets: techs read it now, and GLPI polls it from SAM-ADM-009.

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

## Change record

| Field | Value |
| --- | --- |
| Change | Add service desk mailbox, shared mailbox and distribution list; configure mail clients; email from the activity script |
| Risk | Low. New objects only; no change to existing users, groups, GPOs or Stalwart settings in Part A |
| Implementation | Parts A to E below |
| Validation | Each step's Expected result |
| Communication | Lab only; none needed. In production: notify the service desk team of the new address and how to add the mailbox |
| Rollback (Part A) | Delete the `servicedesk` user and the `Mailboxes` OU in AD (untick "Protect from accidental deletion" first); delete the `servicedesk` account in Stalwart (Management > Directory > Accounts) |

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
> Description: Service desk mailbox: ticket intake (GLPI from SAM-ADM-009)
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
| `amy.fin` | `* SEARCH` (empty) | `* SEARCH 1` expected | Result line cut off in the screenshot; Ben and Cara already prove the fan-out |

**What this proves:** one message to one address became one copy per recipient, the opposite of Part B. The list is expanded when Stalwart accepts the address (`RCPT TO`); the sender's address is kept, so a bounce from any recipient goes back to the original sender, not to a list owner, and no `List-Id` headers are added (Stalwart docs, Mailing lists).

**Operational note (real-world support issue):** the list does not follow AD. When someone joins or leaves, the list must be edited by hand, or it goes stale: a classic "I'm not getting the all-staff emails" ticket. Automating the sync from AD group membership is an open item for SAM-ADM-022 (Ansible).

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

## Open items

- [x] Part A: service desk mailbox (2026-12-08).
- [x] Part B: shared mailbox `finance@` on `GG_Finance` (2026-12-08).
- [x] Part C: distribution list `all-staff@` as a Stalwart mailing list (2026-12-08).
- [ ] Optional: shared mailboxes for `GG_GIS` and `GG_Operations` the same way.
- [ ] Part D: Thunderbird on the Windows clients (IMAP 993, SMTP 465, `Techworks Root CA`).
- [ ] Part E: email from the SAM-ADM-001 activity script.
- [ ] Later (SAM-ADM-022, Ansible): sync mailing-list recipients from AD group membership.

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

## Document history

| Date | Change | By |
| --- | --- | --- |
| 2026-12-08 | First issue: purpose, design decisions (three recipient types, Stalwart group vs mailing list), change record, Part A (recipient filter check, users and groups, `Mailboxes` OU, `servicedesk` user, mail before first sign-in) | Techworks |
| 2026-12-08 | Added Part B (shared mailbox `finance@` on `GG_Finance`; direct-membership design note; one-copy test) | Techworks |
| 2026-12-08 | Added Part C (mailing list `all-staff@`, AD address check, fan-out test, comparison of the three recipient types); A4 password test closed by C3 | Techworks |
