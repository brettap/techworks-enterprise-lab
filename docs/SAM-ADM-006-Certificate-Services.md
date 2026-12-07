# SAM-ADM-006: Certificate Services

| Field | Value |
| --- | --- |
| Document ID | SAM-ADM-006 |
| Title | Building an enterprise root certificate authority (AD CS) on Windows Server 2025 |
| Owner / Author | Techworks |
| Status | In progress. Parts A (CA server) and B (AD CS) done 2026-11-28; Parts C (DC certificates, LDAPS) and D (Linux trust) done 2026-11-30 |
| Last updated | 2026-11-30 |
| Depends on | DC-01 and DC-02 (`techworks.local`); SAM-ADM-005 Part F is waiting on this doc (LDAPS) |

**Search keywords:** `AD CS`, `Enterprise Root CA`, `Techworks Root CA`, `TW-CA01`, `certsrv.msc`, `certlm.msc`, `certutil -ping`, `certutil -CATemplates`, `certutil -pulse`, `Auto-Enrollment`, `AEPolicy`, `Set-GPRegistryValue`, `gpresult`, `Kerberos Authentication template`, `Domain Controller Authentication`, `ldp.exe`, `openssl s_client`, `Verify return code: 21`, `update-ca-trust`, `ca-trust/source/anchors`, `trust list`, `scp`, `Export-Certificate`, `certutil -encode`, `Back up CA`, `.p12`, `LDAPS`, `636`, `LDAP signing`, `Strong(er) authentication required`, `vioscsi`, `virtio-win`, `guest tools`, `Remote Desktop`, `netstat`, `w32tm`, `NT5DS`, `PDC emulator`, `pool.ntp.org`, `AnnounceFlags`, `Servers OU`, `RSAT`, `dsa.msc`, `gpmc.msc`, `C$`

## How to read this document

| If you are | Read |
| --- | --- |
| Level 1 / Level 2 technician | Purpose, the **Steps** and **Expected result** in each Part, Troubleshooting, Command reference |
| Systems administrator / engineer | All of the above, plus the **Why** notes and **Automation equivalent** |
| Architect / reviewer | Purpose, Design decisions, Open items |

Conventions as in SAM-ADM-004: click paths one click per line starting with `>`; every step has an **Expected result**; **Roadblock** notes record real problems; **▶ Run on** says which machine and shell each command block runs on. Placeholders: `<tw-ca01-address>`, `<gateway>`, `<dc01-address>`, `<dc02-address>`, `<domain-admin>`. Angle brackets only mark the part to replace; never type them.

---

## 1. Purpose and outcome

Give the domain its own certificate authority, so servers get trusted certificates instead of self-signed ones.

**Why now:** SAM-ADM-005 (email) needs Stalwart to read users from AD. Windows Server 2025 domain controllers **enforce LDAP signing**: a plain LDAP sign-in (simple bind) on port 389 is refused with `Strong(er) authentication required (8)`. Stalwart uses simple binds, so it needs **LDAPS** (LDAP over TLS, port 636), and LDAPS needs a certificate on each DC. Turning LDAP signing off was rejected: it weakens the whole domain to suit one application.

**You know it works when:**

- `certsrv.msc` on TW-CA01 shows `Techworks Root CA` with a green tick.
- Domain computers list `Techworks Root CA` under Trusted Root Certification Authorities, without anyone installing it.
- Each DC holds a certificate from `Techworks Root CA`, and LDAPS answers on 636 (Part C).
- Linux servers trust the CA (Part D).

## 2. Design decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Fix for LDAP signing | **AD CS**, not a self-signed DC certificate, not turning signing off | Proper fix: renews itself, trusted domain-wide, and also serves mail, Cockpit, WSUS and Proxmox later |
| Where the CA lives | **Dedicated server `TW-CA01`**, not a DC | A server with AD CS cannot be renamed or removed from the domain without breaking the CA. DCs here have been rebuilt before |
| CA hierarchy | **Single-tier enterprise root** | Two-tier (offline root + issuing CA) is the enterprise standard; kept for a later doc |
| CA name | **`Techworks Root CA`** | Printed on every certificate; **permanent** |
| Key / hash | RSA **4096**, **SHA256**, Microsoft Software Key Storage Provider | Strong and universally supported; production often uses a hardware security module (HSM) |
| Validity | **10 years** (to 2036-11-28) | Normal for a root; issued certificates are much shorter |
| Role services | Certification Authority **only** | Web enrollment is legacy and adds an IIS site |
| Other roles on TW-CA01 | **None** (WSUS gets its own server in SAM-ADM-007) | The CA is Tier 0: whoever controls it can impersonate any server |
| Management | From the admin workstation `TWMGMT` (RSAT), not on the CA | Fewer tools and sign-ins on a Tier 0 server |
| DC certificate delivery | **Auto-enrollment** through a **new GPO** `DC - Certificate Auto-Enrollment` on the Domain Controllers OU | Certificates request and renew themselves; default GPOs stay at their defaults |

---

## Part A: Build the CA server

### A1. Create the VM

**▶ Run on:** Proxmox web interface, `pve02`. Remote.

```
Create VM
> General: Node pve02, VM ID 220, Name TW-CA01
> OS: local, <Windows Server 2025 evaluation ISO>, Microsoft Windows 11/2022/2025
>   tick Add additional drive for VirtIO drivers: virtio-win-0.1.285.iso
> System: Machine q35, BIOS OVMF (UEFI)
>   tick Add EFI Disk (local-zfs, Pre-Enroll keys); tick Add TPM (local-zfs, v2.0)
>   SCSI Controller: VirtIO SCSI single; tick Qemu Agent
> Disks: SCSI 0, local-zfs, 60 GiB, Discard, IO thread
> CPU: 1 socket, 2 cores
> Memory: 4096 MiB
> Network: vmbr0, VirtIO (paravirtualized), Firewall ticked
> Confirm: Start after created unticked
> Finish
```

**Expected result:** VM 220 with OVMF, q35, EFI disk, TPM v2.0, `scsi0` 60G, VirtIO network and two CD drives (Windows ISO, `virtio-win`).

**Compared with DC-02:** DC-02 uses an **IDE** disk and an **e1000** network card, which work without extra drivers but are the slowest emulated devices. TW-CA01 uses **VirtIO**, the paravirtualized devices Proxmox recommends, which need drivers (A2, A3).

**CPU type:** left at `x86-64-v2-AES`. Windows Server 2025 runs on it (as DC-02 does). Unlike RHEL 10, it does not require `x86-64-v3`.

### A2. Install Windows, loading the VirtIO disk driver

**▶ Run on:** VM 220 Console.

- Press a key at **"Press any key to boot from CD or DVD..."** (about 5 seconds; if missed, More > Reset).
- Install Windows Server > **Windows Server 2025 Standard Evaluation (Desktop Experience)**.
- At **"Select location to install Windows Server"** the list is **empty**:

```
> Load driver
> Browse
> CD Drive (virtio-win-0.1.285)
> vioscsi
> 2k25
> amd64
> OK
> Red Hat VirtIO SCSI pass-through controller
> Install
```

**Expected result:** Disk 0, 60.0 GB unallocated appears; install onto it. Set the local Administrator password (break-glass; password manager).

> **Roadblock (expected, by design):** Windows has no built-in driver for the VirtIO disk, so no disk is listed until `vioscsi` is loaded. This is the most common Proxmox + Windows install question.

### A3. Remaining drivers and the guest agent

**▶ Run on:** the VM, File Explorer > `virtio-win` CD > **`virtio-win-guest-tools.exe`** > Install (all components).

**Expected result:** no unknown devices in Device Manager; `ipconfig` shows an address; Proxmox > 220 > Summary shows the VM's IPs (the QEMU Guest Agent works).

### A4. Static address, DNS, time zone, name

**▶ Run on:** VM console (changing the address drops remote sessions).

1. Check the address is free: `Test-Connection <tw-ca01-address> -Count 2` fails; `arp -a | findstr <tw-ca01-address>` prints nothing.
2. Static IPv4: `<tw-ca01-address>/24`, gateway `<gateway>`, DNS `<dc02-address>` then `<dc01-address>`.
3. Time zone: (UTC-05:00) Eastern Time.
4. Rename to **`TW-CA01`**, restart.

**Automation equivalent (not run in this lab):**

```
New-NetIPAddress -InterfaceAlias Ethernet -IPAddress <tw-ca01-address> -PrefixLength 24 -DefaultGateway <gateway>
Set-DnsClientServerAddress -InterfaceAlias Ethernet -ServerAddresses <dc02-address>,<dc01-address>
Rename-Computer -NewName TW-CA01 -Restart
```

**Expected result (passed):** `ipconfig /all`: `DHCP Enabled: No`, the static address, DNS servers DC-02 then DC-01; `hostname` = `TW-CA01`. The DHCP-era suffix `ourhom3.arpa` is gone.

**Why the name comes first:** the name becomes the AD computer account and the CA host. After AD CS is installed, renaming breaks the CA.

### A5. Join the domain and place the computer object

1. Join `techworks.local`; restart. Check: `Primary Dns Suffix: techworks.local`.
2. DNS: `nslookup tw-ca01.techworks.local` and `nslookup <tw-ca01-address>` both answer (A and PTR, registered by the join).
3. Create OU **`Servers`** at the domain root; move `TW-CA01`, `TWMAIL` and `TWREDHAT` into it (from ADUC on `TWMGMT`). Containers such as `Computers` cannot have GPOs linked; OUs can.

**Managing AD from the admin workstation:** ADUC (`dsa.msc`) is part of RSAT, not of a server role. It was already available on `TWMGMT`; it was **not** installed on the CA.

### A6. Remote Desktop

Enable it: Server Manager > Local Server > **Remote Desktop: Disabled** > Allow remote connections to this computer.

**Expected result (passed):** `Test-NetConnection <tw-ca01-address> -Port 3389` from `TWMGMT`: `TcpTestSucceeded : True` over Wi-Fi.

> **Roadblock:** firewall rules for TCP and UDP 3389 were opened, but the test still failed. **Cause:** Remote Desktop itself was disabled, so nothing was listening on 3389. **Lesson:** a firewall rule only lets traffic reach something that is listening. Check both: `netstat -an | findstr :3389` (is it listening?) and the firewall (can traffic reach it?). The Server Manager setting enables the matching firewall rules too.

### A7. Time

**▶ Run on:** TW-CA01.

```
w32tm /query /source
w32tm /query /configuration | findstr /i "Type NtpServer"
w32tm /resync /rediscover
w32tm /stripchart /computer:dc-02.techworks.local /samples:3 /dataonly
```

**Expected result (passed):** `Type: NT5DS` (follows the domain hierarchy); source a DC (DC-02, then DC-01 after `/rediscover`: either DC can serve members); offset about **0.003 s**.

**The top of the chain:** time flows from the **PDC emulator** to the other DCs and then to members. `(Get-ADDomain).PDCEmulator` = **DC-02**. DC-02 was set to internet time:

```
w32tm /config /manualpeerlist:"0.us.pool.ntp.org,0x8 1.us.pool.ntp.org,0x8" /syncfromflags:manual /reliable:yes /update
net stop w32time && net start w32time
w32tm /resync
w32tm /query /source
```

**Expected result (passed):** `1.us.pool.ntp.org,0x8`. Check also `AnnounceFlags: 5` (reliable time source) with `w32tm /query /configuration` on DC-02. Set internet time on the PDC emulator only; other machines should follow the hierarchy.

**Why time matters here:** Kerberos rejects clocks more than 5 minutes apart, and certificates carry validity times.

> **Roadblock:** the long `w32tm /config` command broke across two lines when pasted; the second half ran alone and gave `The filename, directory name, or volume label syntax is incorrect`. **Fix:** paste the whole command as one line. An error about a "filename" for a line starting with `/` usually means a command lost its first half.

### A8. Patch and snapshot

Windows Update until nothing is left; then a Proxmox snapshot of VM 220, **`pre-adcs`** (rollback point before the CA exists). Done.

---

## Part B: Install and configure AD CS

**▶ Run on:** TW-CA01 over RDP as `TECHWORKS\Administrator`. Check first: `whoami /groups | findstr /i "Enterprise"` lists `TECHWORKS\Enterprise Admins` (required to create an Enterprise CA).

### B1. Add the role

```
Server Manager
> Manage
> Add Roles and Features
> Role-based or feature-based installation
> TW-CA01.techworks.local
> Server Roles: tick Active Directory Certificate Services > Add Features
> Role Services: Certification Authority only
> Install
```

**Expected result (passed):** "Installation succeeded on TW-CA01.techworks.local" and a **Configure Active Directory Certificate Services** link. Installing the role only copies files.

### B2. Configure the CA

```
> Credentials: TECHWORKS\Administrator
> Role Services: Certification Authority
> Setup Type: Enterprise CA
> CA Type: Root CA
> Private Key: Create a new private key
> Cryptography: RSA#Microsoft Software Key Storage Provider, 4096, SHA256; administrator interaction unticked
> CA Name: Techworks Root CA (suffix DC=techworks,DC=local)
> Validity Period: 10 Years
> Certificate Database: defaults (C:\Windows\system32\CertLog)
> Configure
```

**Confirmation screen in this lab:**

| Field | Value |
| --- | --- |
| CA Type | Enterprise Root |
| Cryptographic provider | RSA#Microsoft Software Key Storage Provider |
| Hash Algorithm | SHA256 |
| Key Length | 4096 |
| Allow Administrator Interaction | Disabled |
| Certificate Validity Period | 11/28/2036 |
| Distinguished Name | CN=Techworks Root CA,DC=techworks,DC=local |
| Database / log location | C:\WINDOWS\system32\CertLog |

**Expected result (passed):** "Configuration completed for Active Directory Certificate Services at TW-CA01".

**Automation equivalent (not run in this lab):**

```
Install-WindowsFeature ADCS-Cert-Authority -IncludeManagementTools
Install-AdcsCertificationAuthority -CAType EnterpriseRootCA -CACommonName "Techworks Root CA" -KeyLength 4096 -HashAlgorithmName SHA256 -CryptoProviderName "RSA#Microsoft Software Key Storage Provider" -ValidityPeriod Years -ValidityPeriodUnits 10
```

### B3. Verify

1. TW-CA01: `certsrv.msc`: **Techworks Root CA** with a green tick. ✅
2. TW-CA01: `certutil -ping`: `...ICertRequest2 interface is alive`.
3. `TWMGMT`: `gpupdate /force`, then `certlm.msc` > Trusted Root Certification Authorities > Certificates: **Techworks Root CA** listed. ✅

**Why step 3 matters:** an Enterprise CA publishes its root certificate in AD; Group Policy then places it in every domain computer's trusted root store automatically. That is the main advantage over a standalone CA.

### B4. Back up the CA

```
certsrv.msc
> right-click Techworks Root CA
> All Tasks
> Back up CA...
> tick Private key and CA certificate
> tick Certificate database and certificate database log
> Back up to this location: C:\CA-Backup
> Password: strong, saved in the password manager
> Finish
```

**Expected result (passed):** `C:\CA-Backup\Techworks Root CA.p12` (key and certificate, password-protected) and `DataBase\` (`Techworks Root CA.edb`, `edb00001.log`, `certbkxp.dat`).

**Copy it off the server**, from `TWMGMT` (PowerShell as an admin of TW-CA01):

```
Copy-Item "\\TW-CA01\C$\CA-Backup" "C:\CA-Backup" -Recurse
Get-ChildItem "C:\CA-Backup" -Recurse
```

Then a second copy on the backup disk, delete `C:\CA-Backup` on TW-CA01, and take the snapshot **`post-adcs`** (done).

**Why:** the private key is the CA's identity. Without it, a rebuilt CA cannot vouch for anything the old one issued. A backup on the same server does not survive losing that server.

> **Roadblock (question):** `scp Administrator@<tw-ca01-address>:"C:\Users\..." /C:\CA-Backup` was considered. Problems: source and destination paths mixed up, no `-r` for a folder, the local rather than domain Administrator (`Administrator@techworks.local@<address>`), and, decisively, no SSH server runs on TW-CA01. Enabling one just to copy a file adds a way into the CA. **Fix:** the admin share `\\TW-CA01\C$` (administrators only) or RDP copy and paste.

---

## Part C: Domain controller certificates and LDAPS

**Goal:** each DC holds a certificate from `Techworks Root CA` with **Server Authentication**, so LDAP over TLS (LDAPS, port 636) works. This removes the SAM-ADM-005 Part F blocker.

**Before starting:** Proxmox snapshot **`pre-ldaps`** of the DCs (C2 changes Group Policy on every DC).

### C1. Check the published certificate templates

**▶ Run on:** TW-CA01 over RDP from `TWMGMT`. Remote.

```
> Start
> Windows Tools
> Certification Authority
> expand Techworks Root CA
> Certificate Templates
```

**Expected result (passed):** the list includes **Domain Controller**, **Domain Controller Authentication** and **Kerberos Authentication**, each with Server Authentication among its purposes. An Enterprise CA publishes these by default (also Computer, User, Web Server, Directory Email Replication, Basic EFS, EFS Recovery Agent, Administrator, Subordinate Certification Authority).

**Command equivalent (run in this lab):** `certutil -CATemplates`

**Note:** every line ends `Auto-Enroll: Access is denied`. That is normal: `certutil` reports the auto-enroll permission of the account running it (`TECHWORKS\Administrator`), not of the DCs. The DC templates give Enroll and Autoenroll to the domain controllers' computer accounts.

If a template is missing: right-click Certificate Templates > New > Certificate Template to Issue.

### C2. Turn on auto-enrollment for the DCs

**▶ Run on:** Group Policy Management on `TWMGMT` (RSAT). Remote.

Opening the console: Win+R > `gpmc.msc`. If it is not installed: Settings > System > Optional features > View features > **RSAT: Group Policy Management Tools**, or (admin PowerShell, one line) `Add-WindowsCapability -Online -Name Rsat.GroupPolicy.Management.Tools~~~~0.0.1.0`. Fallback: RDP to a DC and run `gpmc.msc` there.

**Design choice:** a **new GPO linked to the Domain Controllers OU**, not an edit to Default Domain Controllers Policy. Microsoft advises leaving the default policies at their defaults; additions in their own GPO survive a reset of the defaults and are easier to find.

```
> Group Policy Management
> Forest: techworks.local
> Domains
> techworks.local
> right-click Domain Controllers (the OU)
> Create a GPO in this domain, and Link it here...
> Name: DC - Certificate Auto-Enrollment
> OK
> right-click DC - Certificate Auto-Enrollment
> Edit...
> Computer Configuration
> Policies
> Windows Settings
> Security Settings
> Public Key Policies
> double-click Certificate Services Client - Auto-Enrollment
> Configuration Model: Enabled
> tick Renew expired certificates, update pending certificates, and remove revoked certificates
> tick Update certificates that use certificate templates
> leave "Log expiry events and show expiry notifications..." at 10 %
> OK
```

On Windows Server 2025 the expiry-notification option is a percentage field (default 10 %), not a tick box.

**Expected result (passed):** the editor shows Certificate Services Client - Auto-Enrollment: **Enabled**; the GPO is linked to Domain Controllers with Link Enabled **Yes**, Enforced No, security filtering Authenticated Users, GPO Status Enabled.

**Automation equivalent (run in this lab, after the GUI; same result):**

```
Set-GPRegistryValue -Name "DC - Certificate Auto-Enrollment" -Key "HKLM\SOFTWARE\Policies\Microsoft\Cryptography\AutoEnrollment" -ValueName AEPolicy -Type DWord -Value 7
```

`AEPolicy = 7` = enabled + renew expired + update template certificates, the same value the GUI writes. Running it again only raised the GPO's computer version (12 to 13); output `GpoStatus : AllSettingsEnabled`.

### C3. Each DC enrols

**▶ Run on:** DC-02, then DC-01, admin Command Prompt / PowerShell, over RDP or the Proxmox console. Remote.

1. `hostname`: the DC you mean to work on.
2. `gpupdate /force`: `Computer Policy update has completed successfully.`
3. `gpresult /r /scope computer`: **DC - Certificate Auto-Enrollment** under Applied Group Policy Objects.
4. `certutil -pulse`: `CertUtil: -pulse command completed successfully.` (triggers enrollment now instead of within 8 hours); wait about a minute.
5. Check (PowerShell, one line):

```
Get-ChildItem Cert:\LocalMachine\My | Format-List Subject, Issuer, NotAfter, EnhancedKeyUsageList, DnsNameList
```

**Expected result (passed on both DCs):** three certificates, issuer `CN=Techworks Root CA, DC=techworks, DC=local`, valid one year (to 2027-11-29), RSA 2048:

| Purposes (EKU) | Template | Use |
| --- | --- | --- |
| Client Auth, Server Auth, Smart Card Logon; name `DC-0x.techworks.local` | Domain Controller Authentication | LDAPS can use it |
| Directory Service Email Replication | Directory Email Replication | AD replication over SMTP (rarely used) |
| Client Auth, Server Auth, Smart Card Logon, **KDC Authentication**; names `DC-0x.techworks.local`, `techworks.local`, `TECHWORKS` | Kerberos Authentication | The modern DC certificate: LDAPS and Kerberos |

GUI check: `certlm.msc` > Personal > Certificates. CA check: `certsrv.msc` > Issued Certificates shows requester `TECHWORKS\DC-0x$`.

**Why the Subject is blank:** modern DC templates put the name only in the Subject Alternative Name (SAN, shown as `DnsNameList`). Clients check the SAN.

**Why TW-CA01 has only one certificate:** its Personal store holds just the CA's own self-signed signing certificate (Issued To = Issued By = Techworks Root CA, to 2036). TW-CA01 is a member server in the `Servers` OU: the DC GPO does not apply to it and the DC templates do not allow it to enrol. Server certificates come in Part E.

> **Roadblock:** `Get-ChildItem` typed in Command Prompt gave `'Get-ChildItem' is not recognized...`. It is a PowerShell cmdlet: type `powershell` first, or open PowerShell.

### C4. Test LDAPS

Always connect by **full name** (`dc-02.techworks.local`), never by IP: the client compares the name typed with the name in the certificate.

**Test A: Windows client that trusts the root.** **▶ Run on:** `TWMGMT`. Remote or local.

```
> Win+R
> ldp.exe
> Connection
> Connect...
> Server: dc-02.techworks.local
> Port: 636
> tick SSL
> OK
> Connection
> Bind...
> Bind as currently logged on user
> OK
```

**Expected result (passed on DC-02 and DC-01):** window title `ldaps://DC-02.techworks.local/...`, the RootDSE loads (`dnsHostName: DC-02.techworks.local`, functional levels `WIN2025`), and the bind returns `Authenticated as: 'TECHWORKS\<domain-admin>'`. TLS and an authenticated sign-in both work on 636.

**Test B: Linux client that does not trust the root yet.** **▶ Run on:** SSH to twmail from the desktop or `TWMGMT` (built-in Windows OpenSSH client), then Bash on twmail. Remote.

```
ssh -l <domain-admin>@techworks.local twmail.techworks.local
hostname
openssl s_client -connect dc-02.techworks.local:636 -showcerts </dev/null
```

**Expected result (passed):** `CONNECTED(00000003)`; chain depth 0 only, `i:DC=local, DC=techworks, CN=Techworks Root CA`; `subject=` blank; TLSv1.3, `TLS_AES_256_GCM_SHA384`; **`Verify return code: 21 (unable to verify the first certificate)`**. Code 21 (with 20, `unable to get local issuer certificate`) is expected: the DC sends only its own certificate, and twmail does not have the root yet. Part D fixes this. Compare SAM-ADM-005 F4, when port 636 gave no certificate at all.

> **Roadblock:** the openssl test was first run in **PowerShell on TW-CA01**: `The '<' operator is reserved for future use` (`RedirectionNotSupported`). PowerShell has no `<` input redirection, and the test belonged on twmail anyway. The `hostname` check showed `TW-CA01` and caught it. **Fix:** SSH to twmail and run it in Bash.

> **Roadblock:** on twmail, `-bash: openssl: command not found`. RHEL **Minimal** ships the OpenSSL libraries but not the `openssl` command. **Fix:** `dnf repolist` (local `rhel-dvd-baseos` and `rhel-dvd-appstream` listed; `sudo mount -a` and `ls /repo` if not), `sudo dnf install openssl`, `openssl version` (`OpenSSL 3.5.x`).

**Part C result:** both DCs serve LDAPS with certificates from `Techworks Root CA`; certificates renew automatically through the GPO.

---

## Part D: Trust Techworks Root CA on the Linux servers

**Goal:** `twmail` and `twredhat` trust certificates issued by `Techworks Root CA`, so TLS to the DCs (and later to any lab server) verifies. Windows domain members got the root automatically through AD and Group Policy (B3); Linux does not read Group Policy, so the root is added by hand.

**Read the prompt before you paste.** This Part moves between three shells: PowerShell on `TWMGMT`, then Bash on a Linux server over SSH. Each block says where it runs. `PS C:\...>` is TWMGMT; `[user@twmail ~]$` or `user@twredhat:~$` is the Linux server. Type `exit` to leave an SSH session.

### D1. Export the root certificate (Base-64)

**▶ Run on: `TWMGMT`** (GUI, or PowerShell as admin). It holds the root in Trusted Root Certification Authorities since B3. Remote or local.

Create `C:\CA-Export` first. Keep it apart from `C:\CA-Backup`, which holds the CA's private key.

```
> Win+R
> certlm.msc
> Trusted Root Certification Authorities
> Certificates
> right-click Techworks Root CA
> All Tasks
> Export...
> Next
> Base-64 encoded X.509 (.CER)
> Next
> File name: C:\CA-Export\techworks-root-ca.cer
> Next
> Finish
```

**Expected result (passed):** "The export was successful." The file opens in Notepad as text between `-----BEGIN CERTIFICATE-----` and `-----END CERTIFICATE-----` (1988 bytes here). Check from PowerShell: `Get-Content C:\CA-Export\techworks-root-ca.cer -TotalCount 1`.

**Why Base-64:** Linux tools expect the text (PEM) form. The file holds only the **public** certificate, no private key, so it is safe to copy.

**Automation equivalent (run in this lab, after the GUI):**

```
Get-ChildItem Cert:\LocalMachine\Root | Where-Object Subject -like "*Techworks Root CA*" | Export-Certificate -FilePath C:\CA-Export\root.der
certutil -encode C:\CA-Export\root.der C:\CA-Export\techworks-root-ca.cer
```

`Export-Certificate` writes binary DER (1403 bytes); `certutil -encode` converts it to Base-64.

> **Roadblock:** `certutil -encode` failed with `0x80070050 (WIN32: 80 ERROR_FILE_EXISTS)` because the GUI export had already created the file. `certutil` does not overwrite unless told to: `certutil -f -encode <in> <out>`. The GUI file was correct, so nothing else was needed.

### D2. Add the root to twmail's trust store

**1. Copy the file**

**▶ Run on: `TWMGMT` (PowerShell, not an SSH session).** The prompt must read `PS C:\...>`.

```
scp C:\CA-Export\techworks-root-ca.cer <domain-admin>@techworks.local@twmail.techworks.local:~/
```

Example of the format (made up): `jsmith@techworks.local@twmail.techworks.local:~/`. The two `@` are fine: scp takes the last one as the start of the host name.

**Expected result (passed):** password prompt (`yes` to the host key on first connection), then `techworks-root-ca.cer 100%`.

> **Roadblock:** scp was first run **inside the twmail SSH session**. On Linux, `C:\CA-Export\...` reads as `host:path`, so scp looked for a machine called `c`: `ssh: Could not resolve hostname c: Name or service not known`. **Lesson:** scp runs on the machine that **has** the file; check the prompt before pasting.

**2. Open a session**

**▶ Run on: `TWMGMT` (PowerShell)**

```
ssh -l <domain-admin>@techworks.local twmail.techworks.local
```

**3. Install the root**

**▶ Run on: `twmail` (Bash, in the SSH session).** The prompt shows `@twmail`.

```
hostname
ls -l ~/techworks-root-ca.cer
sudo cp ~/techworks-root-ca.cer /etc/pki/ca-trust/source/anchors/techworks-root-ca.crt
sudo update-ca-trust
trust list | grep -i -B1 -A3 "techworks"
```

**Expected result (passed):** `twmail.techworks.local`; the file listed (1988 bytes); `cp` and `update-ca-trust` print nothing; `trust list` shows `label: Techworks Root CA`, `trust: anchor`, `category: authority`.

**Why these paths:** `/etc/pki/ca-trust/source/anchors/` holds root certificates an admin adds. `update-ca-trust` merges them into the bundles that openssl, curl, dnf, OpenLDAP and Stalwart read. Without it, `trust list` already shows the file but programs still fail to verify.

**4. Test LDAPS again**

**▶ Run on: `twmail` (Bash)**

```
openssl s_client -connect dc-02.techworks.local:636 </dev/null 2>/dev/null | grep "Verify return code"
openssl s_client -connect dc-01.techworks.local:636 </dev/null 2>/dev/null | grep "Verify return code"
```

**Expected result (passed):** `Verify return code: 0 (ok)`, where C4 gave 21. `2>/dev/null` hides openssl's progress lines; `| grep` keeps the result line.

### D3. Same on twredhat

**▶ Run on: `TWMGMT` (PowerShell)**, then **▶ `twredhat` (Bash, in the SSH session)**: the D2 steps with `twredhat.techworks.local` in place of `twmail.techworks.local`. twredhat (Server with GUI) already has the `openssl` command.

**Expected result (passed):** `twredhat.techworks.local`; `trust: anchor` for Techworks Root CA; `Verify return code: 0 (ok)` for DC-02 and DC-01.

**GUI note:** RHEL has no graphical tool for the system trust store. On twredhat, Cockpit (`https://twredhat.techworks.local:9090`) > Terminal runs the same commands from a browser.

**Automation equivalent (not run in this lab):** one Ansible task per server (SAM-ADM-013), copying the file to the anchors folder and running `update-ca-trust` when it changes.

**Part D result:** both Linux servers trust `Techworks Root CA`; LDAPS to both DCs verifies from Linux.

---

## Parts to come

- Part E: Certificates for twmail (Stalwart) and Cockpit.
- Part F: Return to SAM-ADM-005 Part F: Stalwart LDAP over `ldaps://`.

## Open items

- [x] Part A: TW-CA01 built, joined, Servers OU, RDP, time (2026-11-28).
- [x] Part B: Techworks Root CA installed, verified and backed up (2026-11-28).
- [x] Snapshots `pre-adcs`, `post-adcs` (VM 220) and `pre-ldaps` (DCs).
- [x] Part C: DCs auto-enrol; LDAPS works on DC-01 and DC-02 (2026-11-30).
- [x] Part D: twmail and twredhat trust the root; LDAPS verifies from Linux (2026-11-30).
- [ ] Confirm DC-02 `AnnounceFlags: 5`.
- [ ] Confirm the second CA backup copy on the backup disk, and that `C:\CA-Backup` is deleted on TW-CA01.
- [ ] Two-tier PKI (offline root) as a later exercise.
- [ ] CRL and AIA locations: defaults (LDAP and the CA's local paths) are fine for domain members; non-domain clients would need an HTTP location.

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Windows setup lists no disk | VirtIO SCSI driver missing | Load driver > `virtio-win` > `vioscsi\2k25\amd64` |
| No network after install | VirtIO network driver missing | `virtio-win-guest-tools.exe` |
| RDP test fails although the firewall is open | Remote Desktop disabled; nothing listening on 3389 | Server Manager > Remote Desktop > Allow; check `netstat -an \| findstr :3389` |
| `w32tm /query /source` is not a DC | Time service has not picked a DC yet | `w32tm /config /syncfromflags:domhier /update`, restart `w32time`, `w32tm /resync /rediscover` |
| Whole domain on `Local CMOS Clock` | PDC emulator not set to an external source | Configure the PDC emulator (A7) |
| `The filename, directory name, or volume label syntax is incorrect` after a `/...` line | A long command was split when pasted | Paste as one line |
| ADUC missing on a server | RSAT tools, not a role | Use ADUC on the admin workstation |
| Root CA missing from a client's trusted store | Group Policy not refreshed yet | `gpupdate /force`; wait a few minutes |
| `certutil -CATemplates` shows `Auto-Enroll: Access is denied` | Reports the current user's permission, not the DCs' | Normal; nothing to fix |
| `gpmc.msc` not found on the workstation | RSAT Group Policy tools not installed | Optional features > RSAT: Group Policy Management Tools |
| No DC certificate after `gpupdate` | Auto-enrollment has not run yet, or the GPO is filtered out | `gpresult /r /scope computer`; `certutil -pulse`; Event Viewer > Application, source `CertificateServicesClient-AutoEnrollment`; CA > Failed Requests |
| `'Get-ChildItem' is not recognized` | Typed in Command Prompt | Run it in PowerShell |
| `The '<' operator is reserved for future use` | `<` redirection typed in PowerShell | Run Bash commands in Bash (SSH to the Linux host) |
| `openssl: command not found` on RHEL Minimal | The CLI is not in the Minimal install | `sudo dnf install openssl` |
| `openssl s_client` to 636: `Verify return code: 21` / `20` | Client does not trust `Techworks Root CA` | Expected until Part D (add the root to the trust store) |
| `certutil -encode`: `ERROR_FILE_EXISTS` | Output file already there | `certutil -f -encode <in> <out>` |
| scp: `Could not resolve hostname c` | scp run on the Linux server with a Windows path | Run scp on the machine that has the file (TWMGMT) |
| `trust list` shows the root but openssl still fails | Bundles not rebuilt | `sudo update-ca-trust` |
| `ldp.exe` 636: `Error 0x51 Server Down` | DC has no usable certificate, or connected by IP | Check C3; connect by full name |

## Command reference (so far)

| Task | Command |
| --- | --- |
| Is a port listening (Windows) | `netstat -an \| findstr :<port>` |
| Test a TCP port from Windows | `Test-NetConnection <host> -Port <port>` |
| Time source / configuration | `w32tm /query /source` / `w32tm /query /configuration` |
| Follow the domain time hierarchy | `w32tm /config /syncfromflags:domhier /update` |
| Force a time resync | `w32tm /resync /rediscover` |
| Compare clocks | `w32tm /stripchart /computer:<dc> /samples:3 /dataonly` |
| Find the PDC emulator | `(Get-ADDomain).PDCEmulator` |
| Am I an Enterprise Admin | `whoami /groups \| findstr /i "Enterprise"` |
| CA console | `certsrv.msc` |
| Is the CA answering | `certutil -ping` |
| Templates the CA issues | `certutil -CATemplates` |
| Computer certificate store | `certlm.msc` |
| List computer certificates (PowerShell) | `Get-ChildItem Cert:\LocalMachine\My \| Format-List Subject, Issuer, NotAfter, EnhancedKeyUsageList, DnsNameList` |
| Refresh Group Policy | `gpupdate /force` |
| Which GPOs applied (computer) | `gpresult /r /scope computer` |
| Trigger certificate auto-enrollment | `certutil -pulse` |
| Group Policy console | `gpmc.msc` |
| Set auto-enrollment in a GPO | `Set-GPRegistryValue -Name "<gpo>" -Key "HKLM\SOFTWARE\Policies\Microsoft\Cryptography\AutoEnrollment" -ValueName AEPolicy -Type DWord -Value 7` |
| Test LDAPS (Windows GUI) | `ldp.exe` > Connect, port 636, SSL |
| Test LDAPS (Linux) | `openssl s_client -connect <dc-fqdn>:636 -showcerts </dev/null` |
| Install the openssl CLI (RHEL) | `sudo dnf install openssl` |
| Export a certificate (PowerShell) | `Export-Certificate -FilePath <file.der>` |
| DER to Base-64 | `certutil -f -encode <in.der> <out.cer>` |
| Copy a file to Linux | `scp <file> <domain-admin>@techworks.local@<host>:~/` |
| Add a trusted root (RHEL) | `sudo cp <file> /etc/pki/ca-trust/source/anchors/` then `sudo update-ca-trust` |
| List trusted roots (RHEL) | `trust list` |
| Copy a folder from a server | `Copy-Item "\\<server>\C$\<folder>" "<local folder>" -Recurse` |

## Document history

| Date | Change | By |
| --- | --- | --- |
| 2026-11-28 | First issue: purpose, design decisions, Part A (CA server), Part B (AD CS) | Techworks |
| 2026-11-30 | Part C: templates, auto-enrollment GPO, DC enrollment, LDAPS tests and roadblocks | Techworks |
| 2026-11-30 | Part D: export the root, trust it on twmail and twredhat; "Run on" labels on every command block | Techworks |
