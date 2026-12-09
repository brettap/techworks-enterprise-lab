# SAM-ADM-008: File server TW-FS01, DFS namespace and the missing-shares incident

| Field | Value |
| --- | --- |
| Document ID | SAM-ADM-008 |
| Title | Move the department shares off the domain controller to a dedicated file server, behind a DFS namespace |
| Owner / Author | Techworks |
| Status | **Complete** (2026-12-09) |
| Last updated | 2026-12-09 |
| Depends on | SAM-ADM-001 (simulated users, AGDLP groups, drive-mapping GPO, audit policy) |
| Unblocks | SAM-ADM-007 Part D (Thunderbird installs from `Software$`); BGInfo by GPO (SAM-ADM-015) |

**Search keywords:** `incident`, `drive map disconnected`, `red X`, `Techworks-DC01`, `DC rename`, `TW-FS01`, `pve04`, `LVM-Thin`, `Move Storage`, `VirtIO drivers`, `NetKVM`, `vioserial`, `QEMU guest agent`, `Other devices`, `AGDLP`, `icacls`, `inheritance:r`, `access-based enumeration`, `New-SmbShare`, `Software$`, `DFS namespace`, `New-DfsnFolder`, `Drive Maps Replace`, `Always wait for the network`, `Advanced Audit Policy`, `4663`, `SACL`, `Test-Path false positive`

## How to read this document

| If you are | Read |
| --- | --- |
| Level 1 / Level 2 technician | Incident record, the **Steps** and **Expected result** in each Part, Troubleshooting, Command reference |
| Systems administrator / engineer | All of the above, plus the **Why** notes, roadblocks and **Automation equivalent** |
| Architect / reviewer | Incident record, Design decisions, Change record, Open items |

Conventions as in SAM-ADM-005 to 007: click paths one click per line starting with `>`; every step has an **Expected result**; **Roadblock** notes record real problems; **▶ Run on** says which machine and shell each block runs on. Placeholders: `<domain-admin>`, `<your-admin-account>`, `<fs01-address>`, `<network>`. Angle brackets only mark the part to replace; never type them.

---

## 1. Incident record

| Field | Value |
| --- | --- |
| Ticket | INC-20261208-01 (incident). Logged in this doc until GLPI exists (SAM-ADM-010) |
| Summary | Department drives F: (Finance), M: (GIS) and O: (Operations) unavailable |
| Priority | P3: three users, lab only |
| Found | 2026-12-08, during SAM-ADM-007 Part D, while choosing a share for the Thunderbird installer |
| Symptoms | `net use` on TW-CL00 showed `Disconnected F: \\Techworks-DC01\Finance`; File Explorer showed a red X on Finance (F:). Reconnecting by hand had "fixed" it before |
| Investigation | `Resolve-DnsName Techworks-DC01` returned *DNS name does not exist*; DC-01 resolved. `net share` on DC-02 and Server Manager on DC-01 showed only `NETLOGON` and `SYSVOL`; `C:\Shares` did not exist on either DC |
| Root cause | The shares were created in SAM-ADM-001 on the DC while it was named `Techworks-DC01`. The DC was later renamed (done incorrectly, which broke access) and recovered; the shares did not survive, and the drive-mapping GPO still pointed at the old name. Nothing linked the GPO to the server it depended on |
| Data | Simulated files written by the activity script; not restored. Shares rebuilt empty |
| Resolution | Change below: new file server TW-FS01, shares recreated with AGDLP permissions and auditing, DFS namespace in front, drive maps repointed |
| Resolved | 2026-12-09: F: maps `\\techworks.local\shares\Finance` for Amy; write and audit tested |
| Customer communication | "Your department drive is unavailable while we move it to a new file server. Expected back by 12-13. We'll confirm when it's restored." Then: "Your drive is back at the same letter. Files saved before 12-08 were test data and were not carried over." |
| Lessons | (1) A domain controller should not be a file server. (2) Before renaming or rebuilding a server, list what depends on it (GPOs, drive maps, scripts, DNS). (3) Map drives to a DFS name, not a server name, so the next move needs no GPO change |

## 2. Design decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the shares live | New member server `TW-FS01`, not a DC | Domain controllers are Tier 0; file serving adds attack surface and ties data to the DC's fate (this incident) |
| Operating system | Windows Server 2025 Standard Evaluation, Desktop Experience | AD clients, NTFS/AGDLP, ABE, FSRM and DFS are what MSPs support daily. GUI first; Server Core later. Evaluation runs 180 days (`slmgr /dlv`, extend with `slmgr /rearm`) |
| File server and WSUS together? | No: separate VMs | WSUS brings IIS, its own database and a large content store; separate roles keep patching and reboots independent |
| Host and storage | VM 601 on `pve04` (OptiPlex 7070, 48 GB). OS disk on `local-lvm`; data disk on `fs-data`, a thin pool on the 256 GB SSD | Data and OS on separate disks and storage; thin pools use only written space and allow snapshots |
| Data disk size | 200 GB of the ~238 GiB pool | A full thin pool stops every disk in it; leave headroom |
| VM ID scheme | 6xx for VMs on `pve04` | Host is visible from the ID |
| Permissions | AGDLP: user → `GG_` role group → `DL_` resource group → NTFS. `DL_<Dept>_RW` Modify, `DL_<Dept>_RO` Read & execute, `DL_Shares_Admin` Full control. No user accounts on folders | Access follows group membership; reviewable with one `icacls` |
| Share permissions | Authenticated Users Full Control; NTFS is the real control | One place to manage access; avoids share-vs-NTFS conflicts (Microsoft practice) |
| Access-based enumeration | On for department shares | Users only see folders they can open |
| `Software$` | Hidden share on `D:\Software`; Authenticated Users read (includes computer accounts), admins full | GPO software installs run as the computer account; BGInfo runs at user sign-in |
| Namespace | Domain-based DFS `\\techworks.local\shares` (Windows Server 2008 mode), root on TW-FS01 | Drive maps no longer name a server; moving data to a NAS later means changing a DFS target only |
| Drive maps | Same GPO (`Sim - User Activity`), Action **Replace**, DFS paths | Replace deletes and recreates the mapping at each sign-in, so stale mappings cannot survive |
| Network at sign-in | New GPO `Workstations - Wait for network` on OU `Workstations` | Stops sign-in before the network is up (classic red-X cause) |
| Auditing | New GPO `Servers - File auditing` on OU `Servers` (File Share, Detailed File Share, File System: Success and Failure) plus a SACL on each share folder | The SAM-ADM-001 audit policy applied to DCs and workstations, not member servers. Only three subcategories, to keep the Security log readable |

## Change record

| Field | Value |
| --- | --- |
| Change | Build TW-FS01; recreate department shares with AGDLP and auditing; add `Software$`; DFS namespace; repoint drive maps; wait-for-network GPO |
| Risk | Low to medium. Changes the drive maps every simulated user receives. Mitigation: GPO edits tested on TW-CL00 first; snapshots before roles and after shares |
| Implementation | Parts A to F below |
| Validation | Each step's Expected result; end-to-end test in Part F (write allowed, read denied, audit event logged) |
| Communication | See the incident record |
| Rollback | Drive maps: set the four entries back (they were broken anyway; the useful rollback is to the previous DFS target). Namespace: delete `\\techworks.local\shares`. GPOs: unlink `Workstations - Wait for network` and `Servers - File auditing`. Server: roll back to snapshot `shares-done` or `roles-baseline`, or remove the computer from the domain and delete VM 601 (Purge from job configurations) |

---

## Part A: Storage on pve04

**Outcome:** the 256 GB SSD is a Proxmox thin pool for file-server data.

| Step | What | Date | Result |
| --- | --- | --- | --- |
| A1 | Identify the disk | 2026-12-08 | Passed |
| A2 | Wipe it | 2026-12-08 | Passed |
| A3 | Create the thin pool `fs-data` | 2026-12-08 | Passed |

### A1. Identify the disk

**▶ Run on:** desktop browser, `pve04` web UI.

```
> pve04
> Disks
```

**Expected result:** `/dev/nvme0n1` (512 GB) holds the Proxmox partitions (BIOS boot, EFI, LVM). `/dev/sda` (256 GB SSD) shows EFI, a 16 MB Microsoft reserved partition, a 236 GB NTFS partition and a 530 MB NTFS recovery partition: an old Windows 10 install, not needed.

### A2. Wipe it

```
> pve04
> Disks
> /dev/sda
> Wipe Disk
> Yes
```

**Expected result:** the confirmation names `/dev/sda`, type SSD, the serial of the SSD; afterwards Usage shows **No** and no partitions. Check the device name before clicking Yes: wiping the NVMe disk would destroy the host.

### A3. Create the thin pool

```
> pve04
> Disks
> LVM-Thin
> Create: Thinpool
> Disk: /dev/sda
> Name: fs-data
> Add Storage: ticked
> Create
```

**Expected result:** `fs-data (pve04)` appears in the tree, type `lvmthin`, about 248 GB; `local-lvm` (about 374 GB, on the NVMe) also exists for OS disks.

---

## Part B: Build TW-FS01

**Outcome:** VM 601 runs Windows Server 2025 with all VirtIO drivers, is joined, and sits in OU `Servers`.

| Step | What | Date | Result |
| --- | --- | --- | --- |
| B1 | ISOs on pve04 | 2026-12-08 | Passed |
| B2 | Create the VM | 2026-12-08 | Passed after fix (roadblock) |
| B3 | Install Windows; VirtIO drivers | 2026-12-09 | Passed after fixes (roadblocks) |
| B4 | Disks on the right storage | 2026-12-09 | Passed after fix (roadblock) |
| B5 | Address, name, domain, OU | 2026-12-09 | Passed |
| B6 | Baseline snapshot | 2026-12-09 | Passed |

### B1. ISOs

**▶ Run on:** desktop browser, `pve04` > `local (pve04)` > ISO Images.

- Windows Server 2025 evaluation ISO: **Upload**.
- virtio-win: **Download from URL** `https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso` > Query URL > Download.

**Expected result:** both listed (here `virtio-win-0.1.302.iso` and the `SERVER_EVAL_x64FRE_en-us` ISO).

### B2. Create the VM

```
> Create VM
```

| Tab | Setting |
| --- | --- |
| General | Node `pve04`, VM ID `601`, Name `TW-FS01` |
| OS | Server 2025 ISO; Guest OS Microsoft Windows, version 11/2022/2025; **Add additional drive for VirtIO drivers**: `virtio-win.iso` |
| System | Machine q35; BIOS OVMF (UEFI); EFI disk on `local-lvm`, pre-enrolled keys; TPM v2.0 on `local-lvm`; SCSI controller VirtIO SCSI single; QEMU Agent ticked |
| Disks | OS disk `local-lvm` 60 GB (Discard, SSD emulation, IO thread). Data disk: add **after** Windows is installed (see roadblock B4) |
| CPU | 1 socket, 2 cores, type `x86-64-v3` |
| Memory | 4096 MiB |
| Network | `vmbr0`, VirtIO (paravirtualized) |
| Confirm | Start after created: unticked |

**Expected result:** Hardware lists the disks on the intended storage, EFI and TPM on `local-lvm`, two CD drives, `net0` VirtIO.

> **Roadblock:** the first build had the OS disk at 200 GB on `local-lvm`, no data disk, and the TPM state on `fs-data`. **Fix (VM empty):** Hard Disk > Detach > Unused Disk > Remove; add the disks again; TPM State > Disk Action > Move Storage to `local-lvm`. **Lesson:** read the Hardware tab against the plan before the first start.

### B3. Install Windows and the VirtIO drivers

**▶ Run on:** Proxmox Console for VM 601 (no network yet).

1. Start; press a key at "Press any key to boot from CD or DVD" (missed it: **Reset** and try again).
2. Windows Server 2025 Standard Evaluation (Desktop Experience) > Custom.
3. No disks listed (expected):

```
> Load driver
> Browse
> CD Drive (virtio-win)
> vioscsi
> 2k25
> amd64
> OK
> Red Hat VirtIO SCSI pass-through controller
> Next
```

4. Install to the disk you intend for the OS: **check the size**.
5. Local Administrator password into the password manager ("TW-FS01 local admin").
6. Run `virtio-win-guest-tools.exe` from the virtio CD.
7. **Device Manager > Other devices must be empty.** For any device left there:

```
> right-click the device
> Update driver
> Browse my computer for drivers
> Browse
> CD Drive (virtio-win)   (the drive itself)
> OK
> tick Include subfolders
> Next
```

**Expected result:** Network adapters shows **Red Hat VirtIO Ethernet Adapter**; System devices shows **VirtIO Serial Driver** and **VirtIO Balloon Driver**; `Get-Service QEMU-GA` is Running; on pve04, `qm agent 601 ping` returns nothing (success) and the VM's Summary shows its IP addresses.

> **Roadblock 1 (no network):** after the guest tools, Windows had no network adapter; Device Manager showed an **Ethernet Controller** under Other devices. **Cause:** the installer did not bind the NetKVM driver. **Fix:** Update driver from `NetKVM\2k25\amd64` on the virtio CD.
>
> **Roadblock 2 (guest agent silent):** Proxmox showed no IP. **Cause:** **PCI Simple Communications Controller** (VirtIO Serial, the agent's channel) and **PCI Device** (VirtIO Balloon) had no drivers. **Fix:** Update driver with the CD root and *Include subfolders*. **Lesson:** after any Windows install on Proxmox, check that Device Manager > Other devices is empty; each VirtIO device needs its own driver.

### B4. Put each disk on the right storage

> **Roadblock 3 (Windows on the data disk):** with both disks attached during setup, Windows was installed to the 200 GB disk on `fs-data`; the 60 GB disk on `local-lvm` stayed empty. **Fix without reinstalling:** live storage migration.

**▶ Run on:** desktop browser, `pve04` > `601 (TW-FS01)`.

1. Delete any snapshot (Proxmox will not move a disk that has snapshots):

```
> Snapshots
> <snapshot>
> Remove
> Yes
```

2. Move the Windows disk (VM may keep running):

```
> Hardware
> Hard Disk (scsi1)   (200G on fs-data)
> Disk Action
> Move Storage
> Target Storage: local-lvm
> tick Delete source
> Move disk
```

3. Shut down; Hard Disk (scsi0, empty 60 GB) > Detach > Unused Disk > Remove (remove every Unused Disk line).
4. Add > Hard Disk > SCSI 2, `fs-data`, 200 GB, Discard, SSD emulation, IO thread.
5. Options > Boot Order: `scsi1` ticked and first.

**Expected result:** `scsi1` on `local-lvm` (200G, Windows; thin, so only written space is used), `scsi2` on `fs-data` (200G, data); no unused disks; the VM boots normally.

6. **▶ Run on:** TW-FS01, Disk Management. New disk (Offline is the server default) > Online > Initialize Disk (GPT) > New Simple Volume > **D:**, NTFS, label `Data`, quick format. CD drives moved to `Y:` (virtio) and `Z:` (Server ISO) first.

```
Get-Volume -DriveLetter D
```

**Expected result:** `Data`, NTFS, about 200 GB, Healthy.

**Lesson:** attach the data disk after Windows is installed, or pick the install disk by size.

### B5. Address, name, domain, OU (task list)

**▶ Run on:** TW-FS01, then DC-02.

1. Static `<fs01-address>` (first free in the servers range), mask of `<network>`, gateway as the other servers, DNS DC-02 then DC-01. Check: `Resolve-DnsName dc-01.techworks.local`.
2. `sysdm.cpl` > Change: name `TW-FS01`, domain `techworks.local`, restart. Check: `(Get-CimInstance Win32_ComputerSystem).Domain` returns `techworks.local`.
3. ADUC: `Computers` > `TW-FS01` > Move > `Servers`; `gpupdate /force`. Check: `Get-ADComputer TW-FS01 | Select-Object DistinguishedName` shows `OU=Servers`.
4. From a client: `Resolve-DnsName tw-fs01.techworks.local` returns `<fs01-address>`.
5. Time: `w32tm /query /source` returns a DC (`DC-02.techworks.local`).

**Events seen after the join (for the record):** 8198 Security-SPP (activation, evaluation build: ignore), 36 Time-Service (before the domain time source applied), 6038 LSA (NTLM audit notice, Server 2025 default), 86 CertEnroll (enrolment attempted before policy applied; `certutil -pulse` completed), 10154 WinRM (SPN could not be registered: common, harmless).

### B6. Snapshots

Proxmox > 601 > Snapshots > Take Snapshot: `roles-baseline` after Part C (Include RAM unticked, faster), `shares-done` after Part F; delete the older one. One clean restore point is enough.

---

## Part C: Roles

**▶ Run on:** TW-FS01 as `<domain-admin>`.

```
> Server Manager
> Manage
> Add Roles and Features
> Role-based or feature-based installation
> TW-FS01
> File and Storage Services > File and iSCSI Services
> tick File Server
> tick DFS Namespaces (Add Features)
> tick File Server Resource Manager (Add Features)
> Next
> Next
> Install
```

```
Get-WindowsFeature FS-FileServer,FS-DFS-Namespace,FS-Resource-Manager | Select-Object Name,InstallState
```

**Expected result (passed 2026-12-09):** all three `Installed`.

**Automation equivalent** (not run in this lab):

```
Install-WindowsFeature FS-FileServer,FS-DFS-Namespace,FS-Resource-Manager -IncludeManagementTools
```

---

## Part D: Folders, NTFS permissions and shares

**Outcome:** three department shares and `Software$`, permissions only through groups.

### D1. Confirm the groups still exist

**▶ Run on:** DC-02, PowerShell.

```
Get-ADGroup -Filter 'Name -like "DL_*"' | Select-Object Name
```

**Expected result (passed):** `DL_Finance_RO`, `DL_Finance_RW`, `DL_GIS_RO`, `DL_GIS_RW`, `DL_Operations_RO`, `DL_Operations_RW`, `DL_Shares_Admin` (plus the Linux admin groups from SAM-ADM-004/005).

### D2. Folders

**▶ Run on:** TW-FS01, PowerShell as administrator.

```
New-Item -ItemType Directory -Path D:\Shares\Finance,D:\Shares\GIS,D:\Shares\Operations,D:\Software\Thunderbird
```

`Software` sits outside `Shares`: IT-only, different permissions.

### D3. NTFS permissions (Finance by hand)

```
> right-click D:\Shares\Finance
> Properties
> Security
> Advanced
> Disable inheritance
> Convert inherited permissions into explicit permissions on this object
> remove each Users (TW-FS01\Users) line
> Add: DL_Shares_Admin, Full control, This folder, subfolders and files
> Add: DL_Finance_RW, Modify, This folder, subfolders and files
> Add: DL_Finance_RO, Read & execute, This folder, subfolders and files
> OK
```

```
icacls D:\Shares\Finance
```

**Expected result:** exactly six entries, each `(OI)(CI)`: `BUILTIN\Administrators (F)`, `NT AUTHORITY\SYSTEM (F)`, `CREATOR OWNER (IO)(F)`, `TECHWORKS\DL_Shares_Admin (F)`, `TECHWORKS\DL_Finance_RW (M)`, `TECHWORKS\DL_Finance_RO (RX)`. No user accounts.

> **Roadblock:** after the GUI pass, `icacls` showed the creating admin account with its own Full control entry (Windows grants the folder's creator this through `CREATOR OWNER`; converting inheritance made it explicit), and `DL_Finance_RO` was missing. Removing the account in the GUI did not take. **Fix:** add `DL_Finance_RO`, then `icacls D:\Shares\Finance /remove "TECHWORKS\<your-admin-account>"`. **Lesson:** always read the result with `icacls`; AGDLP means no user accounts on folders.

### D4. NTFS permissions (GIS and Operations by command)

`/inheritance:r` removes inherited entries; `/grant:r` sets exactly the listed ones. One line each:

```
icacls D:\Shares\GIS /inheritance:r /grant:r "SYSTEM:(OI)(CI)F" "Administrators:(OI)(CI)F" "CREATOR OWNER:(OI)(CI)(IO)F" "TECHWORKS\DL_Shares_Admin:(OI)(CI)F" "TECHWORKS\DL_GIS_RW:(OI)(CI)M" "TECHWORKS\DL_GIS_RO:(OI)(CI)RX"
```

```
icacls D:\Shares\Operations /inheritance:r /grant:r "SYSTEM:(OI)(CI)F" "Administrators:(OI)(CI)F" "CREATOR OWNER:(OI)(CI)(IO)F" "TECHWORKS\DL_Shares_Admin:(OI)(CI)F" "TECHWORKS\DL_Operations_RW:(OI)(CI)M" "TECHWORKS\DL_Operations_RO:(OI)(CI)RX"
```

```
icacls D:\Shares\*
```

**Expected result (passed):** each folder has the same six entries with its own department groups.

### D5. Shares with access-based enumeration

Finance through the GUI:

```
> Server Manager
> File and Storage Services
> Shares
> Tasks
> New Share
> SMB Share - Quick
> Type a custom path: D:\Shares\Finance
> Share name: Finance
> tick Enable access-based enumeration
> Customize permissions
> Share tab: remove Everyone; Add Authenticated Users, Full Control
> Create
```

GIS and Operations by command:

```
New-SmbShare -Name GIS -Path D:\Shares\GIS -FullAccess "Authenticated Users" -FolderEnumerationMode AccessBased
```

```
New-SmbShare -Name Operations -Path D:\Shares\Operations -FullAccess "Authenticated Users" -FolderEnumerationMode AccessBased
```

```
Get-SmbShare -Name Finance,GIS,Operations | Select-Object Name,Path,FolderEnumerationMode
```

**Expected result (passed):** three rows, `D:\Shares\...`, `AccessBased`.

### D6. `Software$`

```
icacls D:\Software /inheritance:r /grant:r "SYSTEM:(OI)(CI)F" "Administrators:(OI)(CI)F" "TECHWORKS\DL_Shares_Admin:(OI)(CI)F" "Authenticated Users:(OI)(CI)RX"
```

```
New-SmbShare -Name 'Software$' -Path D:\Software -ReadAccess "Authenticated Users" -FullAccess "Administrators","TECHWORKS\DL_Shares_Admin"
```

Single quotes around `Software$`: in PowerShell, `$` inside double quotes starts a variable.

**▶ Run on:** TW-CL00 as `amy.fin`.

```
Test-Path '\\tw-fs01.techworks.local\Software$\Thunderbird'
```

**Expected result (passed):** `True`.

---

## Part E: DFS namespace and drive maps

### E1. Namespace

**▶ Run on:** TW-FS01, DFS Management.

```
> Server Manager
> Tools
> DFS Management
> right-click Namespaces
> New Namespace
> Server: TW-FS01
> Name: shares
> Edit Settings: All users have read-only permissions
> Domain-based namespace (Windows Server 2008 mode ticked)
> Create
```

Finance folder through the GUI (right-click `\\techworks.local\shares` > New Folder > `Finance` > Add target `\\tw-fs01.techworks.local\Finance`), the others by command:

```
New-DfsnFolder -Path '\\techworks.local\shares\GIS' -TargetPath '\\tw-fs01.techworks.local\GIS'
```

```
New-DfsnFolder -Path '\\techworks.local\shares\Operations' -TargetPath '\\tw-fs01.techworks.local\Operations'
```

**Expected result:** Server Manager > Shares lists five shares on TW-FS01: Finance, GIS, Operations, `shares` (`C:\DFSRoots\shares`, the namespace root) and `Software$`.

### E2. Drive maps

**▶ Run on:** DC-02, Group Policy Management.

```
> Sim
> Users
> right-click Sim - User Activity
> Edit
> User Configuration
> Preferences
> Windows Settings
> Drive Maps
```

| Entry | Action | Location | Targeting (unchanged) |
| --- | --- | --- | --- |
| `F:` | Replace | `\\techworks.local\shares\Finance` | `GG_Finance` |
| `M:` (order 2) | Replace | `\\techworks.local\shares\GIS` | `GG_GIS` |
| `M:` (order 4) | Replace | `\\techworks.local\shares\GIS` | `GG_Operations` (read-only via `DL_GIS_RO`) |
| `O:` | Replace | `\\techworks.local\shares\Operations` | `GG_Operations` |

**Expected result (passed):** after F5 all four show **Replace** and the DFS paths; on TW-CL00 after `gpupdate /force` and a new sign-in, `net use` shows only `F:` → `\\techworks.local\shares\Finance` (Amy is only in Finance), and File Explorer shows Finance (F:) with no red X.

> **Roadblock:** the first test showed `F:` mapped to `\\techworks.local\shares` (the namespace root, without `\Finance`), and the GPO view still showed the old entries. **Fix:** edit all four entries, press F5 and confirm before testing.

### E3. Wait for the network

```
> right-click Workstations
> Create a GPO in this domain, and Link it here
> Name: Workstations - Wait for network
> Edit
> Computer Configuration > Policies > Administrative Templates > System > Logon
> Always wait for the network at computer startup and logon
> Enabled
```

**▶ Run on:** TW-CL00, PowerShell as administrator.

```
gpresult /r /scope computer
```

**Expected result (passed):** `Workstations - Wait for network` under Applied Group Policy Objects (with `Sim - Audit Policy`, `Sim - Client Settings` and the other workstation GPOs).

---

## Part F: Auditing and end-to-end test

### F1. Audit policy for servers

```
> right-click Servers
> Create a GPO in this domain, and Link it here
> Name: Servers - File auditing
> Edit
> Computer Configuration > Policies > Windows Settings > Security Settings
> Advanced Audit Policy Configuration > Audit Policies > Object Access
> Audit File Share: Configure, Success, Failure
> Audit Detailed File Share: Configure, Success, Failure
> Audit File System: Configure, Success, Failure
```

Leave every other subcategory Not Configured.

**▶ Run on:** TW-FS01.

```
gpupdate /force
```

```
auditpol /get /subcategory:"File System","Detailed File Share","File Share"
```

**Expected result (passed):** all three `Success and Failure` (before: `No Auditing`).

### F2. SACL on each share folder

Finance through the GUI:

```
> D:\Shares > right-click Finance
> Properties > Security > Advanced
> Auditing tab
> Add
> Select a principal: Authenticated Users
> Type: All
> Applies to: This folder, subfolders and files
> Basic permissions: Modify
> OK
```

GIS and Operations by command:

```
foreach ($f in 'D:\Shares\GIS','D:\Shares\Operations') {
  $acl  = Get-Acl $f -Audit
  $rule = New-Object System.Security.AccessControl.FileSystemAuditRule('Authenticated Users','Modify','ContainerInherit,ObjectInherit','None','Success,Failure')
  $acl.AddAuditRule($rule)
  Set-Acl $f $acl
}
```

```
(Get-Acl D:\Shares\GIS -Audit).Audit | Select-Object IdentityReference,FileSystemRights,AuditFlags
```

### F3. End-to-end test

**▶ Run on:** TW-CL00 as `amy.fin`.

```
Get-ChildItem '\\techworks.local\shares\GIS'
```

**Expected result (passed):** *Access to the path ... is denied*.

```
New-Item '\\techworks.local\shares\Finance\amy-test.txt' -ItemType File
```

**Expected result (passed):** file created.

```
whoami /groups | findstr /i "GIS Finance"
```

**Expected result (passed):** `TECHWORKS\GG_Finance` and `TECHWORKS\DL_Finance_RW`; nothing with GIS.

Then create a file on F: and, on TW-FS01:

```
Get-WinEvent -FilterHashtable @{LogName='Security';Id=4663} -MaxEvents 50 | Where-Object Message -like '*amy.fin*' | Select-Object -First 3 TimeCreated,Id
```

**Expected result (passed 2026-12-09 17:30):** three 4663 events for Amy at the time of the write.

> **Roadblock (test, not setup):** `Test-Path '\\techworks.local\shares\GIS'` returned `True` for Amy. **Cause:** `Test-Path` only asks whether the path exists, and Windows answers that from the parent folder, which Amy may list. **Lesson:** test access by reading inside the folder (`Get-ChildItem`) or writing to it, not with `Test-Path`.

Test files deleted afterwards.

**Result:** the shares are back, on a dedicated server, behind a DFS name, with group-only permissions and auditing proven.

---

## Open items

- [ ] FSRM: quotas and a file screen on the department shares (optional).
- [ ] Shadow copies (Previous Versions) on `D:`.
- [ ] Thunderbird MSI into `D:\Software\Thunderbird` (SAM-ADM-007 Part D).
- [ ] BGInfo files on `Software$`; GPO in SAM-ADM-015 (or earlier).
- [ ] DFS: access-based enumeration on the namespace itself (users currently see all three folder names in `\\techworks.local\shares`).
- [ ] Move data to the NAS later: change DFS targets only.
- [ ] Backups: VM 601 is on `pve04`, which has no backup job yet (SAM-ADM-011).
- [ ] Evaluation licence: check `slmgr /dlv` around May 2027.
- [ ] Stale DNS for `Techworks-DC01` is already gone; stale NS record for the old DC name remains (SAM-ADM-015).

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Mapped drive shows a red X or `Disconnected` | Path names a server that no longer exists or is down; or sign-in ran before the network | `Resolve-DnsName <server>`; map to a DFS path; Drive Maps action Replace; Always wait for the network |
| `net use` shows the namespace root instead of the folder | Drive map Location missing the folder name | `\\techworks.local\shares\<Folder>` |
| Windows setup lists no disks on Proxmox | No VirtIO SCSI driver | Load driver: `vioscsi\2k25\amd64` |
| No network adapter on a new Windows VM | NetKVM not bound | Device Manager > Other devices > Update driver from the virtio CD |
| Proxmox shows no IP / `qm agent` fails | VirtIO Serial driver missing, `QEMU-GA` stopped, or agent disabled in VM Options | Install vioserial; `Start-Service QEMU-GA`; Options > QEMU Guest Agent (full stop/start after changing) |
| Move Storage refused | The VM has snapshots | Remove snapshots, then move |
| A user account appears in `icacls` output | Creator entry from `CREATOR OWNER`, made explicit | `icacls <folder> /remove "TECHWORKS\<account>"` |
| `Test-Path` true but user cannot open the folder | `Test-Path` checks existence only | Test with `Get-ChildItem` or a write |
| No 4663 events | Audit policy not applied to member servers, or no SACL on the folder | `auditpol /get ...`; GPO on `Servers`; Auditing tab on the folder |
| New data disk Offline in Windows | Server default for new disks | Disk Management > Online > Initialize |

## Command reference

| Task | Command |
| --- | --- |
| Does a name resolve | `Resolve-DnsName <name>` |
| List shares on a server | `Get-SmbShare` or `net share` |
| Mapped drives for the current user | `net use` |
| Install the file-server roles | `Install-WindowsFeature FS-FileServer,FS-DFS-Namespace,FS-Resource-Manager -IncludeManagementTools` |
| Check roles | `Get-WindowsFeature FS-FileServer,FS-DFS-Namespace,FS-Resource-Manager` |
| Read NTFS permissions | `icacls <folder>` |
| Replace inherited permissions with an exact set | `icacls <folder> /inheritance:r /grant:r "<principal>:(OI)(CI)<right>" ...` |
| Remove one principal | `icacls <folder> /remove "<principal>"` |
| Share with ABE | `New-SmbShare -Name <name> -Path <path> -FullAccess "Authenticated Users" -FolderEnumerationMode AccessBased` |
| Hidden read-only share | `New-SmbShare -Name '<name>$' -Path <path> -ReadAccess "Authenticated Users" -FullAccess "Administrators"` |
| Add a DFS folder | `New-DfsnFolder -Path '\\techworks.local\shares\<Folder>' -TargetPath '\\<server>\<share>'` |
| Applied computer GPOs | `gpresult /r /scope computer` (as administrator) |
| Audit subcategories | `auditpol /get /subcategory:"File System","Detailed File Share","File Share"` |
| Folder audit entries | `(Get-Acl <folder> -Audit).Audit` |
| Recent file-write audit events | `Get-WinEvent -FilterHashtable @{LogName='Security';Id=4663} -MaxEvents 50` |
| A user's groups | `whoami /groups` |
| Guest agent test (Proxmox shell) | `qm agent <vmid> ping` |
| Time source | `w32tm /query /source` |
| Evaluation time left | `slmgr /dlv` |

## Document history

| Date | Change | By |
| --- | --- | --- |
| 2026-12-09 | First issue: incident INC-20261208-01, design, change record, Parts A to F, roadblocks (disk layout, VirtIO drivers, Windows on the data disk, creator ACE, drive map path, Test-Path) | Techworks |
