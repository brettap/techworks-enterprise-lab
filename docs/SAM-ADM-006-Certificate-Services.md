# SAM-ADM-006: Certificate Services

| Field | Value |
| --- | --- |
| Document ID | SAM-ADM-006 |
| Title | Building an enterprise root certificate authority (AD CS) on Windows Server 2025 |
| Owner / Author | Techworks |
| Status | Complete. Parts A (CA server) and B (AD CS) done 2026-11-28; Parts C (DC certificates, LDAPS), D (Linux trust) and E1 to E4 (twmail certificates) done 2026-11-30; E5 (twredhat Cockpit) done 2026-12-08 |
| Last updated | 2026-12-08 |
| Depends on | DC-01 and DC-02 (`techworks.local`). SAM-ADM-005 Part F (Stalwart over LDAPS) depended on this doc and was completed 2026-12-07 |

**Search keywords:** `AD CS`, `Enterprise Root CA`, `Techworks Root CA`, `TW-CA01`, `certsrv.msc`, `certlm.msc`, `certutil -ping`, `certutil -CATemplates`, `certutil -pulse`, `Auto-Enrollment`, `AEPolicy`, `Set-GPRegistryValue`, `gpresult`, `Kerberos Authentication template`, `Domain Controller Authentication`, `ldp.exe`, `openssl s_client`, `Verify return code: 21`, `update-ca-trust`, `ca-trust/source/anchors`, `trust list`, `scp`, `Export-Certificate`, `certutil -encode`, `Back up CA`, `.p12`, `LDAPS`, `636`, `LDAP signing`, `Strong(er) authentication required`, `vioscsi`, `virtio-win`, `guest tools`, `Remote Desktop`, `netstat`, `w32tm`, `NT5DS`, `PDC emulator`, `pool.ntp.org`, `AnnounceFlags`, `Servers OU`, `RSAT`, `dsa.msc`, `gpmc.msc`, `C$`, `CSR`, `openssl req`, `subjectAltName`, `certreq -submit`, `CertificateTemplate:WebServer`, `Web Server template`, `openssl verify`, `Cockpit`, `ws-certs.d`, `cockpit-certificate-ensure`, `Stalwart TLS certificate`, `SNI`, `TLS 1.3 session tickets`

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
- Cockpit and Stalwart on the Linux servers present certificates from `Techworks Root CA`, and browsers on domain machines show no warning (Part E).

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
| Other roles on TW-CA01 | **None** (WSUS gets its own server in SAM-ADM-008) | The CA is Tier 0: whoever controls it can impersonate any server |
| Management | From the admin workstation `TWMGMT` (RSAT), not on the CA | Fewer tools and sign-ins on a Tier 0 server |
| DC certificate delivery | **Auto-enrollment** through a **new GPO** `DC - Certificate Auto-Enrollment` on the Domain Controllers OU | Certificates request and renew themselves; default GPOs stay at their defaults |
| Linux server certificates | **Manual request (CSR) with the Web Server template**, submitted from `TWMGMT` with `certreq` | Linux does not auto-enrol with AD CS out of the box. The manual request is how most admins get certificates for Linux, appliances and network gear. The key never leaves the server |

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

**Automation equivalent (not run in this lab):** one Ansible task per server (SAM-ADM-014), copying the file to the anchors folder and running `update-ca-trust` when it changes.

**Part D result:** both Linux servers trust `Techworks Root CA`; LDAPS to both DCs verifies from Linux.

---

## Part E: Certificates for the Linux servers (Cockpit and Stalwart)

**Goal:** replace the self-signed certificates on `twmail` (Cockpit on 9090; Stalwart on 443, 465 and 993) and on `twredhat` (Cockpit) with certificates from `Techworks Root CA`, so browsers and mail clients on domain machines stop warning.

| Step | Run on | What |
| --- | --- | --- |
| E1 | twmail | Create a private key and a certificate request (CSR) |
| E2 | `TWMGMT` | Submit the CSR to TW-CA01 with the **Web Server** template; get the certificate back |
| E3 | twmail, then a browser | Install the certificate; install Cockpit and give it the certificate |
| E4 | twmail, then a browser | Give Stalwart the same certificate; test 443, 465 and 993 |
| E5 | twredhat, `TWMGMT` | Same for twredhat's Cockpit |

**Why it's done by hand:** Windows machines auto-enrol (as the DCs did in Part C). Linux does not auto-enrol with AD CS out of the box. A manual request is how most admins get certificates for Linux, appliances and network gear. The private key is created on the server and never leaves it; only the request and the public certificate travel.

**Optional first:** Proxmox snapshot of VM 501, `pre-tls` (`pve02` > 501 > Snapshots > Take Snapshot).

**Habit that prevents most roadblocks in this Part: one terminal tab per machine.** In Windows Terminal, right-click the first tab > **Rename Tab** > `TWMGMT`, and never SSH from it. Open a new tab (Ctrl+Shift+T) for each SSH session and rename it `twmail` or `twredhat`. The tab name tells you where you are before you paste.

### E1. Create the key and the request on twmail

**▶ Run on: `TWMGMT` (PowerShell, in the `TWMGMT` tab)**, to open the session in a new tab named `twmail`:

```
ssh -l <domain-admin>@techworks.local twmail.techworks.local
```

**▶ Run on: twmail (Bash, in the `twmail` tab).** The prompt shows `@twmail`.

```
hostname
```

Expected: `twmail.techworks.local`.

Create the key and the CSR (paste as one line; no placeholders):

```
sudo openssl req -new -newkey rsa:2048 -nodes -keyout /etc/pki/tls/private/twmail.techworks.local.key -out ~/twmail.techworks.local.csr -subj "/CN=twmail.techworks.local" -addext "subjectAltName=DNS:twmail.techworks.local,DNS:twmail"
```

Expected: a few lines of dots or `-----`, then the prompt returns with no error.

Lock down the key and take ownership of the request:

```
sudo chmod 600 /etc/pki/tls/private/twmail.techworks.local.key
sudo chown $USER ~/twmail.techworks.local.csr
openssl req -in ~/twmail.techworks.local.csr -noout -text | grep -A1 "Subject Alternative Name"
```

**Expected result (passed):** `DNS:twmail.techworks.local, DNS:twmail`. The CSR's group stays `root`; that is harmless, because the file is world-readable and you own it.

**What the options mean:** `-nodes` leaves the key unencrypted, so services can start without a passphrase (the `600` mode protects it instead). `-subj` sets the Common Name; `-addext subjectAltName` adds the names clients actually check (the full name and the short name). `/etc/pki/tls/private/` is RHEL's standard place for private keys.

### E2. Get the certificate from Techworks Root CA

**▶ Run on: `TWMGMT` (PowerShell, not an SSH session).** The prompt must read `PS C:\...>`; if it shows `@twmail` or `@twredhat`, type `exit` first.

**Why TWMGMT:** you are signed in there as a domain admin, and the **Web Server** template only lets Domain Admins and Enterprise Admins enrol. It also keeps you off the CA server, which is Tier 0.

**1. Pull the CSR from twmail** (one line). This time scp runs on the machine that receives the file:

```
scp <domain-admin>@techworks.local@twmail.techworks.local:~/twmail.techworks.local.csr C:\CA-Export\
```

Made-up example: `scp jsmith@techworks.local@twmail.techworks.local:~/twmail.techworks.local.csr C:\CA-Export\`.

**Expected result (passed):** password prompt, then `twmail.techworks.local.csr 100%`. Check: `Get-ChildItem C:\CA-Export` lists the `.csr` (989 bytes here).

> **Roadblock:** the scp was first run in the **twredhat** SSH session left open from D3 (prompt `...@twredhat:~$`). Linux read `C:\CA-Export` as a host called `c`, the same roadblock as D2. The first try also ended with `\`, which in Bash means "the command continues on the next line", so Bash showed a `>` prompt and waited. **Fix:** `exit` back to `PS C:\...>`, or use the `TWMGMT` tab. In PowerShell the trailing `\` is fine; it is part of the Windows path. This happened three times, which is why the one-tab-per-machine habit (top of this Part) was adopted.

**2. Submit it to the CA with the Web Server template** (one line, no placeholders):

```
certreq -submit -attrib "CertificateTemplate:WebServer" -config "TW-CA01.techworks.local\Techworks Root CA" C:\CA-Export\twmail.techworks.local.csr C:\CA-Export\twmail.techworks.local.cer
```

**Expected result (passed):** `RequestId: 10`, then `Certificate retrieved(Issued) Issued`.

- `CertificateTemplate:WebServer` is the template's internal name (no space), not the display name "Web Server".
- `-config` names the CA as `server\CA name`. Without it, a **Select Certification Authority** window opens and you click Techworks Root CA: the GUI way to do the same step.
- The output `.cer` is Base-64 (PEM), which Linux reads directly.

**3. Check the certificate (GUI)**

```
> File Explorer
> C:\CA-Export
> double-click twmail.techworks.local.cer
> General tab
> Details tab
> Subject Alternative Name
```

**Expected result (passed):** Issued to `twmail.techworks.local`, Issued by `Techworks Root CA`, valid **2 years** (2026-11-30 to 2028-11-29; the Web Server template's default), no trust warning. Subject Alternative Name: `DNS Name=twmail.techworks.local`, `DNS Name=twmail`. Enhanced Key Usage: Server Authentication. Certificate Template Name: `WebServer`.

**Command equivalent:**

```
Get-PfxCertificate -FilePath C:\CA-Export\twmail.techworks.local.cer | Format-List Subject, Issuer, NotBefore, NotAfter, DnsNameList, EnhancedKeyUsageList
```

**4. Cross-check on the CA (optional).** **▶ Run on:** TW-CA01, `certsrv.msc` > Issued Certificates. Expected: Request ID 10, Requester Name `TECHWORKS\<domain-admin>`, Certificate Template `Web Server`.

**If step 2 is denied:** `Denied by Policy Module ... The permissions on the certificate template do not allow the current user to enroll` means the signed-in account is not in Domain Admins. Fix it on the template's Security tab, not by switching to another account.

### E3. Install the certificate on twmail and use it for Cockpit

**▶ Run on: `TWMGMT` (PowerShell, in the `TWMGMT` tab).** Send the certificate to twmail (one line):

```
scp C:\CA-Export\twmail.techworks.local.cer <domain-admin>@techworks.local@twmail.techworks.local:~/
```

Expected: `twmail.techworks.local.cer 100%`.

**▶ Run on: twmail (Bash, in the `twmail` tab).**

**1. Check the certificate matches the key and is trusted:**

```
hostname
openssl x509 -in ~/twmail.techworks.local.cer -noout -pubkey | sha256sum
sudo openssl pkey -in /etc/pki/tls/private/twmail.techworks.local.key -pubout | sha256sum
openssl verify ~/twmail.techworks.local.cer
```

**Expected result (passed):** `twmail.techworks.local`; **two identical hashes** (the certificate was issued for this key); `.../twmail.techworks.local.cer: OK` (twmail trusts the root since D2).

**2. Store the certificate in RHEL's standard location:**

```
sudo cp ~/twmail.techworks.local.cer /etc/pki/tls/certs/twmail.techworks.local.crt
```

Expected: no output. The certificate is public, so `/etc/pki/tls/certs/` is fine; the key stays in `private/`.

**3. Install and start Cockpit**

> **Roadblock:** `/etc/cockpit/ws-certs.d/` did not exist. **Cause:** Cockpit is **not installed** on a RHEL **Minimal** install (it is on twredhat, a Server with GUI install). The firewall allowed the `cockpit` service by default, but nothing was listening behind the rule. **Fix:** install it from the local DVD repository. Cockpit was planned for SAM-ADM-005 Part G anyway.

```
rpm -q cockpit
sudo dnf install cockpit
sudo systemctl enable --now cockpit.socket
systemctl is-active cockpit.socket
```

**Expected result (passed):** `package cockpit is not installed`; dnf installs `cockpit` and its dependencies from `rhel-dvd-baseos` and `rhel-dvd-appstream` and ends with `Complete!`; `Created symlink ...`; `active`.

**Why `cockpit.socket`:** Cockpit is **socket-activated**. systemd listens on 9090 and starts Cockpit only when someone connects, so it uses no RAM while idle. That suits a 2 GB server.

Trigger the first start, which creates the certificate folder:

```
curl -sk https://localhost:9090 -o /dev/null -w "%{http_code}\n"
sudo ls -l /etc/cockpit/ws-certs.d/
```

Expected: `200`, then Cockpit's self-signed pair (`0-self-signed.crt`, `0-self-signed.key`). `-k` skips the certificate check because this is still the self-signed certificate.

**4. Give Cockpit the new pair.** Cockpit uses the **last `.crt` in alphabetical order** in `/etc/cockpit/ws-certs.d/`, with a `.key` of the same name; `twmail...` sorts after `0-...`.

```
sudo cp /etc/pki/tls/certs/twmail.techworks.local.crt /etc/cockpit/ws-certs.d/twmail.techworks.local.crt
sudo cp /etc/pki/tls/private/twmail.techworks.local.key /etc/cockpit/ws-certs.d/twmail.techworks.local.key
sudo ls -l /etc/cockpit/ws-certs.d/
```

**Expected result (passed):** four files; the new `.key` is `-rw-------. root root`, the same as the self-signed key, so no `chown` or `chmod` was needed.

**5. Apply and check:**

```
sudo systemctl restart cockpit
sudo /usr/libexec/cockpit-certificate-ensure --check
openssl s_client -connect twmail.techworks.local:9090 </dev/null 2>/dev/null | grep -E "subject=|issuer=|Verify return code"
```

**Expected result (passed):** `--check` names `/etc/cockpit/ws-certs.d/twmail.techworks.local.crt`; `subject=CN=twmail.techworks.local`; the issuer contains `CN=Techworks Root CA`; `Verify return code: 0 (ok)`.

**▶ Run on:** browser on a domain machine (`TWMGMT` or the desktop).

```
> https://twmail.techworks.local:9090
> Ctrl+F5
> padlock
> Connection is secure
> Certificate is valid
```

**Expected result (passed):** no warning page; Issued to `twmail.techworks.local`, Issued by `Techworks Root CA`. Sign-in as `<domain-admin>@techworks.local` works, and **Administrative access** (sudo) can be turned on with the same account: Cockpit follows the sign-in and sudo rules from SAM-ADM-005 Part D. Edge and Chrome use the Windows trust store, which got the root through Group Policy (B3). Firefox keeps its own store and may still warn unless its enterprise-roots setting is on.

### E4. Give Stalwart the certificate

Stalwart runs as the unprivileged user **`stalwart`**, which cannot read root's key in `/etc/pki/tls/private/`. Stalwart therefore gets its own copy, readable by `stalwart` only. Using **file paths** (not pasted text) in Stalwart keeps the private key off the clipboard and the screen, and renewal becomes "replace two files and restart".

**▶ Run on: twmail (Bash, in the `twmail` tab).**

**1. Give Stalwart its own copy:**

```
sudo mkdir -p /etc/stalwart/tls
sudo cp /etc/pki/tls/certs/twmail.techworks.local.crt /etc/stalwart/tls/
sudo cp /etc/pki/tls/private/twmail.techworks.local.key /etc/stalwart/tls/
sudo chown -R stalwart:stalwart /etc/stalwart/tls
sudo chmod 700 /etc/stalwart/tls
sudo chmod 600 /etc/stalwart/tls/twmail.techworks.local.key
sudo ls -l /etc/stalwart/tls/
```

**Expected result (passed):** both files owned by `stalwart stalwart`; the key at `-rw-------`.

**2. Prove the `stalwart` user can read them:**

```
sudo -u stalwart head -1 /etc/stalwart/tls/twmail.techworks.local.crt
sudo -u stalwart test -r /etc/stalwart/tls/twmail.techworks.local.key && echo "key readable"
```

**Expected result (passed):** `-----BEGIN CERTIFICATE-----`, then `key readable`. The second line checks access without printing the key.

**3. Add the certificate in Stalwart.** **▶ Run on:** browser, `https://twmail.techworks.local/admin`, signed in with a Stalwart administrator account.

```
> Settings
> TLS
> Certificates
> Create
> Certificate: File, /etc/stalwart/tls/twmail.techworks.local.crt
> Private key: File, /etc/stalwart/tls/twmail.techworks.local.key
> Save
```

**Expected result (passed):** the entry saves. Stalwart then presents it on its TLS listeners (step 4).

> **Roadblock:** the internal admin account `admin@techworks.local` no longer signed in at `/admin` (password forgotten). **Fix:** Stalwart's recovery administrator (`STALWART_RECOVERY_ADMIN` in `/etc/stalwart/stalwart.env`, set, used and then commented out again), documented in SAM-ADM-005 Part F. Keep the recovery credential in the password manager, and check after use that the line is commented out: `sudo grep -c '^STALWART_RECOVERY_ADMIN' /etc/stalwart/stalwart.env` returns `0`.

**4. Restart and test every TLS port.** **▶ Run on: twmail (Bash).**

```
sudo systemctl restart stalwart
systemctl is-active stalwart
for p in 443 465 993; do echo "== $p"; openssl s_client -connect twmail.techworks.local:$p </dev/null 2>/dev/null | grep -E "issuer=|Verify return code"; done
```

**Expected result (passed):** `active`, then for each of 443 (web admin, JMAP), 465 (SMTP submission over TLS) and 993 (IMAP over TLS): `issuer=... CN=Techworks Root CA` and `Verify return code: 0 (ok)`.

The `for` loop runs the same test once per port. openssl sends the name `twmail.techworks.local` (SNI), which is how Stalwart picks the matching certificate.

**Note:** under 443, two extra indented `Verify return code` lines appear. They are harmless: TLS 1.3 **session tickets**, which the web listener sends after the handshake so a client can reconnect faster. openssl prints a status line for each ticket.

**5.** **▶ Run on:** browser. Reload `https://twmail.techworks.local/admin` with Ctrl+F5. Expected: no warning; the padlock shows Issued by `Techworks Root CA`.

**Later confirmation:** SAM-ADM-005 F7 (2026-12-04) showed `issuer: ... CN=Techworks Root CA`, valid 2026-11-30 to 2028-11-29, `SSL certificate verify ok` from `curl` over IMAP 993.

### E5. Cockpit certificate on twredhat

The same steps as E1 to E3, with the twredhat names. Cockpit is already installed on twredhat (Server with GUI).

**▶ Run on: twredhat (Bash, in a tab named `twredhat`).** Open it from `TWMGMT` with `ssh -l <domain-admin>@techworks.local twredhat.techworks.local`.

```
hostname
sudo openssl req -new -newkey rsa:2048 -nodes -keyout /etc/pki/tls/private/twredhat.techworks.local.key -out ~/twredhat.techworks.local.csr -subj "/CN=twredhat.techworks.local" -addext "subjectAltName=DNS:twredhat.techworks.local,DNS:twredhat"
sudo chmod 600 /etc/pki/tls/private/twredhat.techworks.local.key
sudo chown $USER ~/twredhat.techworks.local.csr
openssl req -in ~/twredhat.techworks.local.csr -noout -text | grep -A1 "Subject Alternative Name"
```

Expected: `twredhat.techworks.local`, then `DNS:twredhat.techworks.local, DNS:twredhat`. Paste the long `openssl req` command as one line.

**▶ Run on: `TWMGMT` (PowerShell, in the `TWMGMT` tab).** Each command is one line:

```
scp <domain-admin>@techworks.local@twredhat.techworks.local:~/twredhat.techworks.local.csr C:\CA-Export\
certreq -submit -attrib "CertificateTemplate:WebServer" -config "TW-CA01.techworks.local\Techworks Root CA" C:\CA-Export\twredhat.techworks.local.csr C:\CA-Export\twredhat.techworks.local.cer
scp C:\CA-Export\twredhat.techworks.local.cer <domain-admin>@techworks.local@twredhat.techworks.local:~/
```

Expected: `100%`; `Certificate retrieved(Issued) Issued` with the next request ID; `100%`.

> **Roadblock:** the first scp gave `~/twredhat.techworks.local.csr: No such file or directory`, signed in as `<domain-admin>@techworks.local` and again as the domain Administrator. **Cause:** in scp, `~` is the home folder **of the account scp signs in as**. The request had been created in a session signed in with a **local** twredhat account, so it was in that account's home, not the domain admin's. **Fix:** collect the request (and send the certificate back) with the same account that created it: `scp <local-admin>@twredhat.techworks.local:~/twredhat.techworks.local.csr C:\CA-Export\` (no `@techworks.local` for a local account). Alternative: copy the file to `/tmp` on the server first. A third attempt with another domain account was refused (`Permission denied`): sign-in to twredhat is limited to `dl_twredhat_admins`.

**▶ Run on: twredhat (Bash, in the `twredhat` tab).**

```
openssl x509 -in ~/twredhat.techworks.local.cer -noout -pubkey | sha256sum
sudo openssl pkey -in /etc/pki/tls/private/twredhat.techworks.local.key -pubout | sha256sum
openssl verify ~/twredhat.techworks.local.cer
sudo cp ~/twredhat.techworks.local.cer /etc/pki/tls/certs/twredhat.techworks.local.crt
sudo cp /etc/pki/tls/certs/twredhat.techworks.local.crt /etc/cockpit/ws-certs.d/
sudo cp /etc/pki/tls/private/twredhat.techworks.local.key /etc/cockpit/ws-certs.d/
sudo ls -l /etc/cockpit/ws-certs.d/
sudo systemctl restart cockpit
sudo /usr/libexec/cockpit-certificate-ensure --check
openssl s_client -connect twredhat.techworks.local:9090 </dev/null 2>/dev/null | grep -E "subject=|issuer=|Verify return code"
```

**Expected result (passed 2026-12-08):** two identical hashes; `OK`; the new `.key` at `-rw-------. root root`, like the self-signed key (the self-signed files on twredhat are `0-self-signed.cert`, `0-self-signed.key` and `0-self-signed-ca.pem`); `--check` prints `Would use certificate /etc/cockpit/ws-certs.d/twredhat.techworks.local.crt`; `subject=CN=twredhat.techworks.local`; `issuer=DC=local, DC=techworks, CN=Techworks Root CA`; `Verify return code: 0 (ok)`.

**Before E5 (2026-12-07), the same test showed** Cockpit's own self-signed certificate: `subject=C=US, O=<random id>, CN=twredhat`, issuer `CN=twredhat`, `Verify return code: 21`. Part E had been planned for twredhat but never run; the check caught it.

**Note on the key check:** in the lab, the certificate's hash command was run twice instead of once for the certificate and once for the key. The `0 (ok)` handshake still proves the pair matches: Cockpit could not complete TLS with a key that does not belong to the certificate.

**▶ Run on:** browser. Open `https://twredhat.techworks.local:9090`. Expected: no warning.

**Automation equivalent (not run in this lab):** Linux can enrol with AD CS automatically through `certmonger` with the `cepces` plug-in (Certificate Enrollment Policy and Enrollment web services on the CA), or by joining the CA to FreeIPA. Either needs more infrastructure than this single-tier lab CA has. An Ansible role (SAM-ADM-014) could also run E1 to E3 and watch the expiry date.

### Renewal

Web Server certificates are valid **2 years** (twmail's to **2028-11-29**). Nothing renews them automatically. To renew: repeat E1 to E4 (or E5), using the same file names so Cockpit and Stalwart pick up the new files after a restart. Set a reminder about a month before expiry.

**Part E result:** Cockpit (9090) and Stalwart (443, 465, 993) on twmail present a certificate from `Techworks Root CA`, verified with `Verify return code: 0 (ok)` and in the browser with no warning. twredhat's Cockpit (9090) presents its own certificate from `Techworks Root CA` (E5, 2026-12-08).

---

## Open items

- [x] Part A: TW-CA01 built, joined, Servers OU, RDP, time (2026-11-28).
- [x] Part B: Techworks Root CA installed, verified and backed up (2026-11-28).
- [x] Snapshots `pre-adcs`, `post-adcs` (VM 220) and `pre-ldaps` (DCs).
- [x] Part C: DCs auto-enrol; LDAPS works on DC-01 and DC-02 (2026-11-30).
- [x] Part D: twmail and twredhat trust the root; LDAPS verifies from Linux (2026-11-30).
- [x] Part E (twmail): Cockpit installed and serving the CA certificate; Stalwart on 443, 465 and 993 serving it (2026-11-30; re-verified 2026-12-04 and 2026-12-07).
- [x] Part E5: twredhat's Cockpit serves its Techworks Root CA certificate (2026-12-08).
- [ ] Confirm DC-02 `AnnounceFlags: 5`.
- [ ] Confirm the second CA backup copy on the backup disk, and that `C:\CA-Backup` is deleted on TW-CA01.
- [ ] Renewal reminder for the twmail certificate (expires 2028-11-29).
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
| scp: `Could not resolve hostname c` | scp run on the Linux server with a Windows path | Run scp from `TWMGMT` (PowerShell); one terminal tab per machine |
| scp: `~/<file>: No such file or directory` | `~` is the home of the account scp signs in as; the file is in another account's home | scp as the account that created the file, or copy it to `/tmp` first |
| Bash shows a `>` prompt after a command | Line ended with `\` (continue on next line) | Ctrl+C; in Bash, don't end a line with `\` |
| `trust list` shows the root but openssl still fails | Bundles not rebuilt | `sudo update-ca-trust` |
| `ldp.exe` 636: `Error 0x51 Server Down` | DC has no usable certificate, or connected by IP | Check C3; connect by full name |
| `certreq`: `Denied by Policy Module ... do not allow the current user to enroll` | Account not allowed to enrol on the Web Server template | Use a Domain Admins member; or grant Enroll on the template's Security tab |
| Public key hashes of certificate and key differ | Certificate issued for a different CSR or key | Do not install it; repeat E1 and E2 |
| `/etc/cockpit/ws-certs.d/` missing on twmail | Cockpit not installed (RHEL Minimal) | `sudo dnf install cockpit`; `sudo systemctl enable --now cockpit.socket`; connect once |
| Cockpit still shows the self-signed certificate | Its `.crt` sorts last, or no matching `.key` name | `sudo /usr/libexec/cockpit-certificate-ensure --check`; file names must match and sort after `0-self-signed` |
| Stalwart cannot load the certificate | `stalwart` user cannot read root's key | Copy to `/etc/stalwart/tls/`, owned by `stalwart`, key mode `600` |
| Extra `Verify return code` lines on 443 | TLS 1.3 session tickets | Normal; nothing to fix |
| Firefox warns, Edge and Chrome don't | Firefox uses its own trust store | Turn on Firefox's enterprise-roots setting, or import the root into Firefox |

## Command reference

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
| Copy a file from Linux | `scp <domain-admin>@techworks.local@<host>:~/<file> C:\CA-Export\` |
| Add a trusted root (RHEL) | `sudo cp <file> /etc/pki/ca-trust/source/anchors/` then `sudo update-ca-trust` |
| List trusted roots (RHEL) | `trust list` |
| Copy a folder from a server | `Copy-Item "\\<server>\C$\<folder>" "<local folder>" -Recurse` |
| Create a key and CSR with SANs | `sudo openssl req -new -newkey rsa:2048 -nodes -keyout /etc/pki/tls/private/<fqdn>.key -out ~/<fqdn>.csr -subj "/CN=<fqdn>" -addext "subjectAltName=DNS:<fqdn>,DNS:<short>"` |
| Show a CSR's SANs | `openssl req -in <file.csr> -noout -text \| grep -A1 "Subject Alternative Name"` |
| Submit a CSR to AD CS | `certreq -submit -attrib "CertificateTemplate:WebServer" -config "TW-CA01.techworks.local\Techworks Root CA" <in.csr> <out.cer>` |
| Show a certificate (PowerShell) | `Get-PfxCertificate -FilePath <file.cer> \| Format-List Subject, Issuer, NotAfter, DnsNameList` |
| Does a certificate match its key | Compare `openssl x509 -in <cert> -noout -pubkey \| sha256sum` with `sudo openssl pkey -in <key> -pubout \| sha256sum` |
| Is a certificate trusted (Linux) | `openssl verify <cert>` |
| Install and start Cockpit | `sudo dnf install cockpit` then `sudo systemctl enable --now cockpit.socket` |
| Which certificate Cockpit uses | `sudo /usr/libexec/cockpit-certificate-ensure --check` |
| Check a TLS port's certificate | `openssl s_client -connect <fqdn>:<port> </dev/null 2>/dev/null \| grep -E "subject=\|issuer=\|Verify return code"` |
| Check several ports | `for p in 443 465 993; do echo "== $p"; openssl s_client -connect <fqdn>:$p </dev/null 2>/dev/null \| grep -E "issuer=\|Verify return code"; done` |
| Can a service user read a file | `sudo -u <user> test -r <file> && echo readable` |

## Document history

| Date | Change | By |
| --- | --- | --- |
| 2026-11-28 | First issue: purpose, design decisions, Part A (CA server), Part B (AD CS) | Techworks |
| 2026-11-30 | Part C: templates, auto-enrollment GPO, DC enrollment, LDAPS tests and roadblocks | Techworks |
| 2026-11-30 | Part D: export the root, trust it on twmail and twredhat; "Run on" labels on every command block | Techworks |
| 2026-12-07 | Part E: CA certificates for Cockpit and Stalwart on twmail, and Cockpit on twredhat; status Complete; later doc numbers updated (WSUS SAM-ADM-008, Ansible SAM-ADM-014) | Techworks |
| 2026-12-08 | E5 on twredhat done and verified; scp `~` roadblock | Techworks |
