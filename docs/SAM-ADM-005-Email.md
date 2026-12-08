# SAM-ADM-005: Email

| Field | Value |
| --- | --- |
| Document ID | SAM-ADM-005 |
| Title | Building an internal mail server (Stalwart) on Red Hat Enterprise Linux 10 |
| Owner / Author | Techworks |
| Status | **Complete** (2026-12-07). Parts A to E done 2026-11-25 to 2026-11-26. Part F (AD over LDAPS) done 2026-11-26 to 2026-12-07. Part G (banner, Cockpit, 8080 listener, reboot test, VM 400 retired) done 2026-12-07 |
| Last updated | 2026-12-07 |
| Depends on | SAM-ADM-004 (RHEL build method, domain join, AD groups); DC-01 and DC-02 (`techworks.local`); SAM-ADM-006 (AD CS: LDAPS on the DCs, root trusted on twmail, Stalwart and Cockpit certificates) |

**Search keywords:** `Stalwart`, `twmail`, `Minimal Install`, `x86-64-v3`, `Fatal glibc error`, `vzdump`, `Change Protection`, `snapshot vs backup`, `hostnamectl`, `nmtui`, `proto static`, `ourhom3.arpa`, `search domain`, `ip neigh`, `ARP`, `net-tools`, `tracepath`, `ss -tlnp`, `qemu guest agent`, `vim-minimal`, `iso9660 seems unsupported`, `realm join`, `dynamic DNS`, `GSS-TSIG`, `PTR`, `Non-existent domain`, `dl_twmail_admins`, `realm permit`, `sudoers.d`, `su vs sudo`, `install.sh`, `bootstrap mode`, `journalctl`, `setup wizard`, `Let's Encrypt`, `DKIM`, `RocksDB`, `Unknown client id`, `connection timed out`, `firewall-cmd`, `smtps`, `imaps`, `465`, `993`, `STARTTLS`, `Test-NetConnection`, `STALWART_RECOVERY_ADMIN`, `recovery admin`, `EnvironmentFile`, `stalwart.env`, `LDAP_BIND_PASSWORD`, `svc_stalwart_ldap`, `ldapsearch`, `bind`, `bind authentication`, `data 52e`, `Strong(er) authentication required`, `LDAP signing`, `ldaps://`, `kinit`, `filterLogin`, `pwdLastSet`, `search reference`, `failover paid`, `inetOrgPerson`, `AUTHENTICATIONFAILED`, `AUTHENTICATE PLAIN`, `base64`, `curl imaps`, `Sign in with an app`, `Tailscale`, `profile.d`, `motd.d`, `insights-client`, `Red Hat Lightspeed`, `cockpit-certificate-ensure`, `Bind addresses`, `127.0.0.1:8080`, `ssh -L`, `defence in depth`, `Invoke-WebRequest alias`, `/proc/<pid>/environ`, `Purge from job configurations`, `Prune group`, `keep-daily`, `retention`

## How to read this document

| If you are | Read |
| --- | --- |
| Level 1 / Level 2 technician | Purpose, the **Steps** and **Expected result** in each Part, Troubleshooting, Command reference |
| Systems administrator / engineer | All of the above, plus the **Why** notes and **Automation equivalent** |
| Architect / reviewer | Purpose, Design decisions, Open items |

Conventions as in SAM-ADM-004: click paths one click per line starting with `>`; every step has an **Expected result**; **Roadblock** notes record real problems; **▶ Run on** says which machine and shell each command block runs on. Placeholders: `<twmail-address>`, `<gateway>`, `<dc01-address>`, `<dc02-address>`, `<local-admin>`, `<domain-admin>`, `<password>`. Angle brackets only mark the part to replace; never type them.

---

## 1. Purpose and outcome

Give the lab its own mail service so simulated users can send and receive mail inside `techworks.local`, signing in with their AD accounts. This replaces the need for Microsoft 365 licences in the lab and feeds later phases (ticketing by email, fault notifications).

## 2. Design decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Mail software | Stalwart 1.2.1 (SMTP, IMAP, JMAP, web admin in one Rust binary) | Light: about 100 MB idle; 1 GB RAM covers 5 to 10 users |
| Host | Rebuild VM 400 (`locator01`, retired) as a new RHEL VM 501, `twmail` | Dedicated server, as in production; `pve02` is the healthiest host; RAM is returned rather than added. `pve03` ruled out (a RHEL install stalled with CPU flat; failing RAM module). A spare 12 GB laptop would not boot the Proxmox USB. Docker on `devops02` was the fallback |
| Name | `twmail.techworks.local` | Matches `twredhat` |
| Install type | RHEL 10.3 **Minimal Install** | No desktop: fewer packages, less RAM, smaller attack surface; how servers and RHCSA exam machines are built |
| Scope | **Internal only** (confirmed 2026-11-25) | Internet mail needs a public domain, a static public IP with reverse DNS set by the ISP, and outbound port 25, which residential ISPs block. A relay ("smarthost") can be added later without a rebuild |
| Mail domain | **`techworks.local`** (confirmed) | Uniform with AD and server names. The owned public domain can be added later as a second mail domain (and as an AD UPN suffix) |
| Accounts | Internal admin first, then AD over LDAPS for users; a **recovery admin** in the environment file as break-glass during the switch | The recovery admin does not depend on any directory, so a broken LDAP link cannot lock admins out |
| Directory server | `ldaps://dc-02.techworks.local` only | DC-02 is the PDC emulator and first DNS server. **Failover URLs are a paid-edition feature** (locked in the free edition). If DC-02 is down, AD users cannot sign in to mail; manual fix: change the URL to `ldaps://dc-01.techworks.local` (F5 proved DC-01 serves LDAPS) |
| Directory secrets | Bind password read from an environment variable | Keeps the service account password out of Stalwart's database, admin UI and config exports |
| Edition | Stalwart free (community) edition | Locked in the admin UI (padlock icon) and not used in this lab: **Failover Server URLs** (directories), **Alerts** (Telemetry). Check for the padlock before planning around a feature |
| Setup listener (8080, plain HTTP) | Bound to `127.0.0.1:8080`, not deleted (G3) | Unreachable from the network, so it no longer relies on the firewall alone; still usable through an SSH tunnel if the 443 admin page breaks. Deleting the wrong listener can lock admins out of the web UI |

**Capacity effect on `pve02`:** `locator01` held 7.91 GiB RAM, 3 cores, 150 GB disk. `twmail` uses 2 GiB, 2 cores, 40 GB. VM 400 was deleted on 2026-12-07 (G5).

---

## Part A: Retire locator01 safely and build twmail

### A1. Protect the old VM before anything is removed

**▶ Run on:** Proxmox web interface, `pve02`. Remote.

```
pve02
> 400 (locator01)
> Backup
```

The nightly backup job already holds a copy from today (`vzdump-qemu-400-<date>...vma.zst` on `lab-backup`). Lock it so retention never deletes it:

```
> select the latest backup
> Change Protection
```

**Expected result:** a shield icon on that row.

VM 400 is shut down and left **stopped, not deleted**, until mail works: a stopped VM uses no RAM and remains the rollback.

| | Snapshot | Backup |
| --- | --- | --- |
| Stored | On the VM's own disk (here `local-zfs`) | On separate storage (`lab-backup`, the USB disk) |
| Survives deleting the VM | **No** | Yes |
| Good for | Quick undo before a risky change | Recovery after loss |

**Later, when VM 400 is deleted:** see G5.

### A2. Create VM 501

**▶ Run on:** Proxmox web interface, `pve02`. Remote.

```
Create VM
> General: Node pve02, VM ID 501, Name twmail
> OS: local, rhel-10.3-x86_64-dvd.iso, Linux 6.x - 2.6 Kernel
> System: defaults (SeaBIOS, i440fx, VirtIO SCSI single), tick Qemu Agent
> Disks: SCSI 0, local-zfs, 40 GiB, tick Discard, IO thread ticked
> CPU: 1 socket, 2 cores, Type x86-64-v3
> Memory: 2048 MiB
> Network: vmbr0, VirtIO (paravirtualized), Firewall ticked
> Confirm: Start after created unticked
> Finish
```

**Expected result:** 501 (twmail), stopped; Hardware shows 2.00 GiB, `2 (1 sockets, 2 cores) [x86-64-v3]`, 40G on `local-zfs`, the RHEL ISO on ide2.

> **Roadblock:** the CPU type defaulted to `x86-64-v2-AES`. RHEL 10 requires the **x86-64-v3** level; on v2 it fails at boot (`Fatal glibc error: CPU does not support x86-64-v3`). **Fix:** Hardware > Processors > Edit > Type `x86-64-v3`, before first start.

### A3. Install RHEL 10.3 Minimal

**▶ Run on:** VM 501 Console. Remote.

Boot menu: choose **Install Red Hat Enterprise Linux 10.3**. "Test this media" can be skipped (the ISO's SHA-256 was checked in SAM-ADM-004 B1); not FIPS mode.

| Installation Summary item | Setting |
| --- | --- |
| Software Selection | Minimal Install; Guest Agents if listed |
| Installation Destination | 40 GiB disk, Automatic (LVM: `/boot` 2G, `rhel-root` 36G, `rhel-swap` 2G) |
| Time & Date | America/New_York, network time on |
| Root Account | Disabled (RHEL 10 default) |
| User Creation | `<local-admin>`, tick **Add administrative privileges** (wheel) |
| Connect to Red Hat | Skipped: unregistered by design |
| Network & Host Name | Hostname and static address (did not save: see roadblock) |

**Expected result:** after reboot, a text login prompt, no desktop. The ISO stays attached for the local repository.

**Why there is no "non-GUI" boot option:** the boot menu only chooses how the installer starts; the installer is graphical either way. "No desktop" is chosen in Software Selection.

> **Roadblock:** the hostname and static address entered in the installer's Network & Host Name screen did not save. First boot showed `localhost login:` and Proxmox showed a DHCP address. Cause most likely **Apply**/**Save** not taking effect in that screen. **Fix:** A4 and A5 after install.

### A4. Set the hostname

**▶ Run on:** VM 501 Console.

```
sudo hostnamectl set-hostname twmail.techworks.local
hostnamectl
```

**Expected result:** `Static hostname: twmail.techworks.local`. The prompt changes after signing out and back in (`twmail login:`, `[<local-admin>@twmail ~]$`).

`Failed to query product UUID / hardware serial, ignoring: Access denied` from `hostnamectl` is harmless: a normal user cannot read the VM's hardware serial. `sudo hostnamectl` shows the same without the lines.

### A5. Static address and DNS on the DCs

**▶ Run on:** VM 501 **Console**, not SSH (changing the address drops SSH).

**Check the address is free:**

```
ping -c 2 <twmail-address>
ip neigh show <twmail-address>
```

**Expected result:** ping fails, and `ip neigh` shows `FAILED`, `INCOMPLETE` or nothing.

**Why ARP is the stronger test:** a host firewall can block ping, but no device on the LAN can ignore ARP ("who has this address?"). No MAC returned means nothing is using the address.

**Set it:**

```
sudo nmtui
> Edit a connection
> ens18
> Edit...
> IPv4 CONFIGURATION: Manual
> <Show>
> Addresses: <twmail-address>/24
> Gateway: <gateway>
> DNS servers: <dc02-address>, then <dc01-address>
> Search domains: techworks.local
> [X] Automatically connect
> OK
> Back
> Activate a connection
> ens18 → Deactivate, then Activate
> Back
> Quit
```

**Automation equivalent:**

```
sudo nmcli connection modify ens18 ipv4.method manual ipv4.addresses <twmail-address>/24 ipv4.gateway <gateway> ipv4.dns "<dc02-address> <dc01-address>" ipv4.dns-search techworks.local
sudo nmcli connection up ens18
```

**Verify:**

```
ip -br addr show ens18
ip route | grep default
cat /etc/resolv.conf
getent hosts dc-02.techworks.local
```

**Expected result (all passed in this lab):** only `<twmail-address>/24`; `default via <gateway> dev ens18 proto static metric 100`; `search techworks.local` with the two DC `nameserver` lines; `getent` returns DC-02's address and `dc-02.techworks.local`.

> **Roadblock:** with DHCP, the search domain was `ourhom3.arpa`, which pfSense hands out to DHCP clients (its domain setting). The static profile replaces it on this server; the pfSense setting itself is an open item.

Update the address spreadsheet: `twmail` at the `.57` server address; the DHCP lease expires on its own.

> **Roadblock (tools):** `arp -a`, `route print` and `traceroute` failed. `arp`/`route` belong to the retired `net-tools` package, `route print` is Windows syntax, and `traceroute` is not in Minimal Install. Use the `iproute2` equivalents below (what the RHCSA expects).

| Old / Windows | RHEL 10 |
| --- | --- |
| `arp -a` | `ip neigh` |
| `route print`, `route -n` | `ip route` |
| `traceroute <host>` | `tracepath <host>` (or install `traceroute` from the repository) |
| `ipconfig`, `ifconfig` | `ip -br addr` |
| `netstat -tlnp` | `ss -tlnp` |

---

## Part B: SSH and the local repository

### B0. Work over SSH

**▶ Run on:** the desktop or laptop (Windows Terminal or PowerShell). Remote.

```
ssh <local-admin>@<twmail-address>
```

**Expected result:** fingerprint question (`yes`), password, then the `twmail` prompt. SSH is enabled and allowed in firewalld by default on RHEL, Minimal Install included. Copy and paste now work, unlike in the Proxmox console.

### B1. Mount the DVD at /repo

Same method as SAM-ADM-004 B3. The ISO is already attached (A2) and verified.

**Difference on Minimal Install:** there is no full `vim`, only `vi` (`vim-minimal`). Use `vi` until B4.

```
hostname
lsblk
sudo blkid /dev/sr0
sudo cp /etc/fstab /etc/fstab.bak-$(date +%F)
sudo mkdir -p /repo
sudo vi /etc/fstab
```

Add (`G`, `o`, paste, `Esc`, `:wq`):

```
/dev/sr0   /repo   iso9660   ro,nofail   0 0
```

```
sudo systemctl daemon-reload
sudo findmnt --verify
sudo mount -a
ls /repo
sudo findmnt --verify
```

**Expected result:** `sr0` 10.9G `rom`, `LABEL="RHEL-10-3-BaseOS-x86_64" TYPE="iso9660"`; `/repo` lists `AppStream`, `BaseOS`, `EFI`, `images`, `media.repo`, the GPG keys; the second `findmnt --verify` reports no warnings.

> **Roadblock:** the first `findmnt --verify` gave `0 parse errors, 0 errors, 2 warnings`: `iso9660 seems unsupported by the current kernel`. **Cause:** the kernel loads its ISO filesystem driver only when a DVD is first mounted; before that, `iso9660` is not listed in `/proc/filesystems`. `mount -a` loaded it and mounted fine. Not a fault. (On `twredhat`, the GUI install had already mounted media, so the warning never appeared.)

### B2. Define the repositories

```
sudo vi /etc/yum.repos.d/rhel-dvd.repo
```

Contents as in SAM-ADM-004 B4 (`[rhel-dvd-baseos]` and `[rhel-dvd-appstream]`, `baseurl=file:///repo/...`, `gpgcheck=1`, `gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release`). If pasting indents the lines: `:set paste` before `i`.

### B3. Silence "not registered"

```
sudo vi /etc/dnf/plugins/subscription-manager.conf
```

`enabled=1` → `enabled=0`.

### B4. Prove it with packages Minimal Install left out

```
sudo dnf clean all
sudo dnf repolist
sudo dnf install vim-enhanced traceroute bash-completion
```

**Expected result (passed):** `rhel-dvd-appstream` and `rhel-dvd-baseos` listed; 10 packages (3 requested plus 7 dependencies) from the two DVD repositories; `Complete!`.

**Why these three:** they are genuinely missing on Minimal, so the test can fail and therefore proves the repository (lesson from SAM-ADM-004 B6). They also restore `vim`, `traceroute` and Tab completion for commands such as `systemctl` (new shell needed).

---

## Part C: Join the domain

Same as SAM-ADM-004 Part E.

### C1. Install the join packages and discover

```
sudo dnf install realmd sssd adcli oddjob oddjob-mkhomedir samba-common-tools krb5-workstation
realm discover techworks.local
```

**Expected result:** packages from `rhel-dvd-*`; `realm-name: TECHWORKS.LOCAL`, `configured: no`, `server-software: active-directory`, `client-software: sssd`.

### C2. Join

```
sudo realm join techworks.local
```

**Expected result:** `Password for Administrator@TECHWORKS.LOCAL:`, then `Join is successful!`.

> **Roadblock:** `sudo real join ...` gave `sudo: real: command not found`. Typo for `realm`.

### C3. Verify

```
realm list
id amy.fin@techworks.local
getent ahostsv4 twmail.techworks.local
```

**Expected result (passed):** `configured: kerberos-member`, `login-formats: %U@techworks.local`, `login-policy: allow-realm-logins`; amy.fin's groups (`domain users`, `gg_finance`, `dl_finance_rw`); `<twmail-address>`.

**From another machine** (PowerShell on the desktop), to prove AD DNS holds the records, not just the server's own local answer:

```
nslookup twmail.techworks.local
nslookup <twmail-address>
nslookup twmail.techworks.local <dc02-address>
```

**Expected result:** name and address both ways. In this lab, both lookups first gave `Non-existent domain` from DC-01, and the reverse lookup succeeded a few minutes later.

**How twmail's A and PTR records are created:**

- After the join, `sssd` holds the computer account's credentials (`/etc/krb5.keytab`). It sends a **secure dynamic DNS update**, signed with Kerberos (GSS-TSIG), to a DC. The update creates the A record and the PTR record together.
- It runs when `sssd` starts or comes online (after the join, at each boot) and refreshes on a timer (by default every 24 hours).
- The server owns its own records, so it can update them if its address changes. Records created by hand belong to the admin who made them, and the server cannot update them.
- Force a re-registration: `sudo systemctl restart sssd` (the Linux equivalent of `ipconfig /registerdns`). Windows registers through its DHCP Client service at boot, every 24 hours, and on `ipconfig /registerdns`.

> **Roadblock:** `nslookup` from the desktop gave `Non-existent domain` for both the name and the address right after the join. **Cause:** the desktop asked **DC-01**; the update had most likely gone to **DC-02**. AD-integrated DNS on the other DC only sees new records after AD replication and its own poll of the directory (about every 3 minutes). **Fix:** wait a few minutes, or ask DC-02 directly (`nslookup <name> <dc02-address>`).

---

## Part D: Control who can sign in and who gets sudo

Same design as SAM-ADM-004 Part F (AGDLP). Before this Part, every domain user could sign in (`allow-realm-logins`).

| AGDLP | This server |
| --- | --- |
| Accounts | Domain admin accounts, already in `gg_linux_admins` |
| Global group (role) | `gg_linux_admins` (existing) |
| Domain Local group (resource) | `dl_twmail_admins` (new) |
| Permission | Sign-in and `sudo` on `twmail` |

**The AGDLP payoff:** no people were added for this server. Creating one resource group and nesting the existing role group gave every Linux admin access.

### D1. Create the resource group in AD

**▶ Run on:** DC-02, Active Directory Users and Computers. Remote (RDP).

```
> right-click Groups (techworks.local > Sim > Groups)
> New
> Group
> Group name: dl_twmail_admins
> Group scope: Domain local
> Group type: Security
> OK
> double-click dl_twmail_admins
> Members
> Add...
> gg_linux_admins
> Check Names
> OK
> OK
```

**Expected result:** `dl_twmail_admins` Members shows `gg_linux_admins`, folder `techworks.local/Sim/Groups`.

**Automation equivalent:**

```
New-ADGroup -Name dl_twmail_admins -GroupScope DomainLocal -GroupCategory Security -Path "<OU distinguished name>"
Add-ADGroupMember dl_twmail_admins -Members gg_linux_admins
```

### D2. Allow only that group to sign in

**▶ Run on:** twmail, over SSH.

```
sudo sss_cache -E
id <domain-admin>@techworks.local
sudo realm deny --all
sudo realm permit -g dl_twmail_admins@techworks.local
realm list | grep -E 'login-policy|permitted'
```

**Expected result (passed):** `id` lists `dl_twmail_admins@techworks.local` and `gg_linux_admins@techworks.local`; `login-policy: allow-permitted-logins`; `permitted-groups: dl_twmail_admins@techworks.local`.

AD group names are not case-sensitive: the group was typed `DL_twmail_admins` and still worked (`realm list` still shows it in that case). Keep the lowercase form in docs and scripts so everything matches.

### D3. Give the group sudo

```
sudo visudo -f /etc/sudoers.d/twmail-admins
```

```
%dl_twmail_admins@techworks.local  ALL=(ALL)  ALL
```

```
sudo chmod 0440 /etc/sudoers.d/twmail-admins
sudo visudo -c
```

**Expected result (passed):** `/etc/sudoers: parsed OK`, `/etc/sudoers.d/twmail-admins: parsed OK`.

### D4. Test both ways

```
su - amy.fin@techworks.local
su - <domain-admin>@techworks.local
sudo whoami
exit
```

**Expected result (passed):** amy.fin: `su: Permission denied` after her password. Domain admin: `Creating home directory for ...`, the sudo lecture on first use, then `root`.

> **Roadblock:** `sudo - <domain-admin>@techworks.local` gave `sudo: -: command not found`. Typo for `su -`. **`su` switches to another user; `sudo` runs one command with root rights.**

> **Finding (repeat of SAM-ADM-004):** `id` showed the domain admin account in `workstation-admins` and `domain admins`. The `Workstation-Admins`-in-Domain-Admins issue is on the open-items list.

---

## Part E: Install Stalwart and open the firewall

### E1. Pre-checks

**▶ Run on:** twmail, over SSH. Remote.

The installer downloads Stalwart from GitHub, so the server needs outbound HTTPS even though the mail stays internal.

```
hostname
getent hosts github.com
curl -sI https://github.com | head -1
rpm -q postfix sendmail exim
sudo ss -tlnp | grep -E ':(25|443|465|993|8080) '
```

**Expected result (passed):** `twmail.techworks.local`; an address for `github.com` (the DCs forward internet names); `HTTP/2 200`; `package ... is not installed` for all three (Stalwart's service conflicts with other mail servers on port 25); nothing from `ss` (ports free).

### E2. Download the installer and read it first

```
cd ~
curl --proto '=https' --tlsv1.2 -sSf https://get.stalw.art/install.sh -o install.sh
less install.sh
```

**Why:** a script from the internet run with `sudo` has full control of the server. Read it first: where it downloads from, the user it creates, the service it registers.

### E3. Install

```
sudo sh install.sh
systemctl is-active stalwart
sudo journalctl -u stalwart -n 200 | grep -A8 'bootstrap mode'
```

**Expected result (passed):** `Installation complete!` and `Finish setup at: http://twmail.techworks.local:8080/admin`; `active`; a block `Stalwart bootstrap mode - temporary administrator account` with username `admin` and a 16-character password. Version `1.2.1`.

| Installed | Path |
| --- | --- |
| Program | `/usr/local/bin/stalwart` |
| Service | `stalwart` (`/etc/systemd/system/stalwart.service`) |
| Runs as | Unprivileged user `stalwart` (the unit grants `CAP_NET_BIND_SERVICE` for low ports) |
| Data / logs | `/var/lib/stalwart/` / `/var/log/stalwart/` |
| Config | `/etc/stalwart/config.json` (written by the wizard); environment file `/etc/stalwart/stalwart.env`, loaded by the unit as `EnvironmentFile=-/etc/stalwart/stalwart.env` (the `-` means "skip if missing") |

**Bootstrap password handling:**

- Linux hides passwords **while they are typed**; it does not hide what a program prints. Stalwart prints the temporary password to its log on purpose, protected only by log access (hence `sudo journalctl`).
- Each restart in bootstrap mode generates a new one: `sudo systemctl restart stalwart` rotates it. Never paste it into chat, tickets or screenshots.
- Bootstrap mode ends when the wizard finishes. After that, restarting generates **no** new password.

### E4. The setup wizard

**▶ Run on:** browser on the desktop. Open port 8080 for setup only, **without** `--permanent` (lasts until the next reload or reboot):

```
sudo firewall-cmd --add-port=8080/tcp
```

Browse to `http://twmail.techworks.local:8080/admin`, sign in as `admin` with the bootstrap password. No Stalwart account or sign-up is needed: it is self-hosted software; Linux and AD accounts do not work here yet.

| Wizard step | Setting | Why |
| --- | --- | --- |
| 1 Server Identity | Hostname `twmail.techworks.local`; Default Email Domain `techworks.local` | |
| 1 | Automatically Obtain TLS Certificate: **OFF** | Let's Encrypt only issues for public names it can reach; `.local` would fail and retry. Stalwart starts with a self-signed certificate (replaced on 2026-11-30 by one from `Techworks Root CA`, SAM-ADM-006 Part E) |
| 1 | Generate Email Signing Keys (DKIM): ON | Harmless internally; ready if the server goes live later |
| 2 Storage | RocksDB at `/var/lib/stalwart/`; attachments and search "Use data store"; cache "Local in-process store" | Defaults suit a single server |
| 3 Account Directory | **Use the internal directory** | Break-glass admin first; AD over LDAP added afterwards |
| 4 Logging | Log file, `/var/log/stalwart/`, `stalwart.log`, Daily, Info. Optional: **Use ANSI colors** off | Colour codes show as junk in `less`/`grep` |
| 5 Automatic DNS Management | **Manual DNS server management** | The list is for public DNS providers. `RFC2136 (TSIG)` does not do the Kerberos-signed updates (GSS-TSIG) AD requires |

**Expected result:** "Setup complete", showing the permanent administrator `admin@techworks.local` and a generated password, **shown only once**. Save it in a password manager immediately, then:

```
sudo systemctl restart stalwart
systemctl is-active stalwart
sudo journalctl -u stalwart -n 30 --no-pager
```

**Expected result:** `active`; no `bootstrap mode` after the restart. Detailed logs now go to `/var/log/stalwart/`, so the journal goes quiet after `Started stalwart.service`.

> **Roadblock:** the finish-screen password appeared, unredacted, in a screenshot. **Fix:** changed at first sign-in (Directory > Accounts > `admin@techworks.local` > `⋯`). Redact secrets before sharing any screen.

### E5. Sign in after setup

| | Before setup | After setup |
| --- | --- | --- |
| Address | `http://twmail.techworks.local:8080/admin` | **`https://twmail.techworks.local/admin`** |
| Username | `admin` | **`admin@techworks.local`** |

> **Roadblock:** the next day, sign-in failed. The old `:8080` address gave **`Unknown client id`**: the setup page's sign-in session only existed in bootstrap mode. The new `https://.../admin` address gave **connection timed out**: firewalld was blocking port 443 (the `https` service had not been opened). Restarting to get a new bootstrap password did nothing, because bootstrap mode had ended. **Fix:** `sudo firewall-cmd --permanent --add-service=https && sudo firewall-cmd --reload`; the saved admin password then worked.

**Errors tell you the layer:**

| You see | Meaning |
| --- | --- |
| Connection timed out | A firewall dropped the traffic |
| Connection refused | Nothing is listening on that port |
| Sign-in rejected / wrong password | The service was reached; it is a credentials problem |

The recovery admin (a break-glass sign-in that does not depend on any directory) was set up on 2026-12-02 before the AD switch: see **Part F, F4a**.

### E6. Open the mail ports

**Check what Stalwart listens on:**

```
sudo ss -tlnp | grep stalwart
```

**Result in this lab:** 25, 465, 993, 995, 4190, 443, 8080. No 587 or 143. (8080 was later bound to `127.0.0.1` only: G3.)

| Purpose | Old style (plain, then STARTTLS) | Modern (TLS from the first byte) | Opened |
| --- | --- | --- | --- |
| Server-to-server | 25 | n/a | Yes (`smtp`) |
| Clients sending | 587 | **465** | Yes (`smtps`) |
| Clients reading (IMAP) | 143 | **993** | Yes (`imaps`) |
| Clients reading (POP3) | 110 | 995 | No: not used |
| Server-side filters (ManageSieve) | n/a | 4190 | No: not used yet |
| Web admin, JMAP | n/a | 443 | Yes (`https`) |
| Setup only | n/a | 8080 | No |

Stalwart 1.2 sets up only the TLS-from-the-start ports by default: there is no unencrypted moment to intercept, and every current mail client supports them. **Open only what is used.**

```
sudo firewall-cmd --permanent --add-service={smtp,smtps,imaps}
sudo firewall-cmd --reload
sudo firewall-cmd --list-services
sudo firewall-cmd --list-ports
```

**Expected result (passed):** services `cockpit dhcpv6-client https imaps smtp smtps ssh`; no ports listed (the runtime 8080 rule was dropped at reload).

**Why service names:** self-documenting (`smtp`, not `25/tcp`); `--permanent` plus `--reload` survives reboots.

**Test from the desktop (PowerShell):**

```
Test-NetConnection twmail.techworks.local -Port 993
Test-NetConnection twmail.techworks.local -Port 465
Test-NetConnection twmail.techworks.local -Port 8080
```

**Expected result (passed):** `TcpTestSucceeded : True` for 993 and 465; `False` for 8080 (with `PingSucceeded : True`: the host is up and the firewall is blocking that port). The test ran remotely through Tailscale, so mail is reachable from outside the house over the VPN.

---

## Part F: AD over LDAPS

**Goal:** Stalwart reads users and passwords from AD, so simulated users sign in to mail with their domain accounts.

**Status:**

| Step | What | Date | Result |
| --- | --- | --- | --- |
| F1 to F3 | Service account, `mail` attributes, DC ports | 2026-11-26 | Passed |
| F4 | Bind test over plain LDAP | 2026-11-26 | Blocked by LDAP signing; cleared 2026-11-30 by SAM-ADM-006 C and D |
| F4a | Recovery admin (safety net) | 2026-12-02 | Passed |
| F5 | Bind test over LDAPS, both DCs | 2026-12-02; repeated 2026-12-04 | Passed |
| F6 | Bind password in the environment file; AD directory created in Stalwart | 2026-12-02 to 2026-12-03 | Saved and verified |
| F7 | Switch to AD; test an AD user over IMAP | 2026-12-04 to 2026-12-07 | Passed 2026-12-07 (first attempts failed: the active directory had never been set) |
| F8 | AD account as Stalwart administrator; recovery admin retired; log fixed; mail between two users | 2026-12-07 | Passed (one outage during F8d, fixed) |

### F1. Service account for Stalwart

**▶ Run on: `TWMGMT` (Active Directory Users and Computers).** Remote.

```
> techworks.local
> right-click Service Accounts (OU)
> New
> User
> First name / User logon name: svc_stalwart_ldap
> Next
> password: long, random, saved in the password manager
> untick User must change password at next logon
> tick User cannot change password
> tick Password never expires
> Next
> Finish
```

**Expected result (passed):** `CN=svc_stalwart_ldap,OU=Service Accounts,DC=techworks,DC=local`, member of **Domain Users only**.

**Why a dedicated account:** Stalwart signs in to AD to search for users. A dedicated, low-privilege account limits the damage if its password leaks, and shows up clearly in DC logs. Never use a domain admin account for an application.

### F2. Mail addresses in AD

**▶ Run on: `TWMGMT` (ADUC).** For each test user (`amy.fin`, `ben.gis`): Properties > General > **E-mail**: `<user>@techworks.local`.

**Expected result (passed):** the `mail` attribute is set, and it matches the user principal name (UPN). Stalwart finds recipients by `mail` and sign-ins by UPN.

### F3. Directory ports on the DC

**Expected result (passed):** TCP 389 (LDAP) and 636 (LDAPS) are reachable on DC-02 from twmail.

### F4. Test the bind, and the LDAP signing roadblock

**▶ Run on: `twmail` (Bash, over SSH)**

A **bind** is LDAP's sign-in. Stalwart binds as the service account to search for a user, then binds as that user to check their password. (Other Linux "binds", such as socket binds, bind mounts and BIND DNS, are unrelated.)

```
ldapsearch -x -H ldap://dc-02.techworks.local -D "svc_stalwart_ldap@techworks.local" -W -b "DC=techworks,DC=local" "(sAMAccountName=amy.fin)" mail
```

> **Roadblock 1:** `ldap_bind: Invalid credentials (49)` with `data 52e`. In AD, `52e` means wrong password. **Fix:** reset the password in ADUC and update the password manager.

> **Roadblock 2:** `ldap_bind: Strong(er) authentication required (8)`. **Cause:** Windows Server 2025 DCs **enforce LDAP signing**, so a simple bind over plain port 389 is refused. `kinit svc_stalwart_ldap@TECHWORKS.LOCAL` worked, which proved the account itself was fine. Stalwart uses simple binds, so it needs TLS to the DC. The LDAPS port gave no certificate: DC-02 had none. **Decision:** keep signing enforced and build AD CS (SAM-ADM-006) for LDAPS, instead of weakening the whole domain for one application.

> **Roadblock 3:** tests from the laptop took a strange path. The laptop's lab traffic went through **Tailscale** even at home (`InterfaceAlias Tailscale`, a `100.x` source address), because it had accepted the subnet route. **Fix:** turn Tailscale off when on the home network.

### F4a. Safety net: the recovery admin

**▶ Run on: `twmail` (Bash, over SSH).** Remote.

The recovery admin is a sign-in defined only in Stalwart's environment file. It does not depend on any directory, so it still works if the AD link breaks or the internal `admin@techworks.local` stops working after the switch. It is accepted whenever the variable is set at startup; recovery mode is not needed.

**Use a different password from `admin@techworks.local`**, generated in the password manager (entry: "Stalwart recovery - twmail"). Leave out `:` `#` `$`, quotes and spaces: they break the environment file.

1. **Check the file and that the service reads it:**

```
hostname
sudo ls -l /etc/stalwart/stalwart.env
sudo grep -n RECOVERY /etc/stalwart/stalwart.env
systemctl cat stalwart | grep -i EnvironmentFile
```

**Expected result (passed):** `twmail.techworks.local`; the file owned by root, `-rw-------`; a commented template line `#STALWART_RECOVERY_ADMIN=admin:changeme`; `EnvironmentFile=-/etc/stalwart/stalwart.env`.

2. **Back up, then edit the template line** (do not add a second line):

```
sudo cp -p /etc/stalwart/stalwart.env /etc/stalwart/stalwart.env.bak-$(date +%F)
sudo vim /etc/stalwart/stalwart.env
```

```
STALWART_RECOVERY_ADMIN=recovery:<password>
```

Leave `#STALWART_RECOVERY_MODE=true` commented out.

3. **Check, restart, test:**

```
sudo grep -c '^STALWART_RECOVERY_ADMIN=recovery:' /etc/stalwart/stalwart.env
sudo systemctl restart stalwart
systemctl status stalwart --no-pager
```

Then, in a private browser window on `TWMGMT`, sign in at `https://twmail.techworks.local/admin` as `recovery`; sign out; sign in as `admin@techworks.local`.

**Expected result (passed 2026-12-02):** `1`; `active (running)`; both sign-ins reach the admin console.

> **Roadblock:** the first attempt kept the `#` at the start of the line, had no `recovery:` username before the password, and was added as a second line. **Fix:** edit the existing template line to `STALWART_RECOVERY_ADMIN=recovery:<password>`; the format is `username:password`, and a leading `#` makes the line a comment.

**Remove it in F8.** While the line is set, it is a full-access credential with no expiry.

### F5. Test the bind over LDAPS, on both DCs

**▶ Run on: `twmail` (Bash, over SSH).** Paste as one line; nothing to replace. It prompts for the `svc_stalwart_ldap` password.

```
ldapsearch -H ldaps://dc-02.techworks.local -x -D "svc_stalwart_ldap@techworks.local" -W -b "DC=techworks,DC=local" "(userPrincipalName=amy.fin@techworks.local)" userPrincipalName mail
```

Repeat with `dc-01.techworks.local`.

**Expected result (passed on both DCs 2026-12-02; DC-02 again 2026-12-04 with the `sAMAccountName=amy.fin` filter):** `dn: CN=Amy Carter,OU=Users,OU=Sim,DC=techworks,DC=local`, `mail: amy.fin@techworks.local`, `result: 0 Success`. No `Strong(er) authentication required`, no certificate error.

**What this proves in one command:** TLS verifies (twmail trusts `Techworks Root CA`, SAM-ADM-006 D2, and OpenLDAP uses the system trust store with no extra setting); the service account's simple bind works over 636; the `mail` and UPN attributes are right.

**Reading the output:**

- The entry is named `CN=Amy Carter` (the display name), not `amy.fin`. That does not matter: Stalwart finds sign-ins by UPN and recipients by `mail`.
- Three `search reference` lines (`ForestDnsZones`, `DomainDnsZones`, `Configuration`) are normal. Searching from the domain root makes AD point to its other directory partitions. They are referrals, not errors.

### F6. Create the AD directory in Stalwart (does not switch anything yet)

Stalwart does this in two stages: **F6** creates the directory object, which changes nothing about sign-in; **F7** points authentication at it. Splitting it lets every field be checked before anything goes live.

#### F6a. Bind password in the environment file

**▶ Run on: `twmail` (Bash, over SSH).**

```
sudo vim /etc/stalwart/stalwart.env
```

Add one line at the end (the `svc_stalwart_ldap` password; no `#`, no angle brackets):

```
LDAP_BIND_PASSWORD=<password>
```

```
sudo systemctl restart stalwart
systemctl status stalwart --no-pager
```

**Expected result (passed 2026-12-02):** `active (running)`.

**Verify without printing the password:**

```
sudo grep -c '^LDAP_BIND_PASSWORD=' /etc/stalwart/stalwart.env
sudo ls -l /etc/stalwart/stalwart.env
systemctl show stalwart -p ActiveEnterTimestamp
```

**Expected result (passed 2026-12-04):** `1`; `-rw------- root stalwart`; a start time later than the file's modification time. Stalwart only reads the file when it starts, so any edit needs a restart. systemd reads it as root before starting Stalwart as `stalwart`, so mode `0600` is enough.

**Why:** the password never sits in Stalwart's database or shows in the admin UI. systemd treats quotes, backslashes and `$` in this file as special: if the password contains them, rotate it in ADUC and run F5 again.

#### F6b. Create the directory

**▶ Run on:** browser on `TWMGMT`, `https://twmail.techworks.local/admin`, signed in as `admin@techworks.local`.

```
> Settings
> Authentication
> Directories
> Create directory
> Directory type: LDAP Directory
```

The form opens with **OpenLDAP defaults**. Every field below is shown as it is labelled in Stalwart 1.2.1.

| Section | Field | Value | Default it replaces / note |
| --- | --- | --- | --- |
| Directory | Description | `Active Directory (techworks.local)` | |
| Connection | Server URL | `ldaps://dc-02.techworks.local` | |
| Connection | Failover Server URLs | Not set | **Locked: paid edition only.** See Design decisions |
| Connection | Timeout | `30` Seconds | |
| Connection | Enable TLS | On | |
| Connection | Allow Invalid Certificates | **Off** | Turning it on would hide the problem the CA was built to fix |
| Bind | Base DN | `DC=techworks,DC=local` | |
| Bind | Bind DN | `CN=svc_stalwart_ldap,OU=Service Accounts,DC=techworks,DC=local` | The UPN form also works with AD |
| Bind | Bind Secret > Type | **Secret read from environment variable** | |
| Bind | Bind Secret > Variable Name | `LDAP_BIND_PASSWORD` | |
| Bind | Use Bind Authentication | **On** | AD never hands out password hashes; Stalwart checks a password by binding as the user |
| Filters | Login Filter | `(&(objectClass=user)(userPrincipalName=?))` | OpenLDAP default uses `inetOrgPerson` |
| Filters | Recipient Filter | `(\|(&(objectClass=user)(mail=?))(&(objectClass=group)(mail=?)))` | The first character inside the bracket is a plain `\|`; the backslash is only for this table |
| Filters | Member Of Filter | `(&(objectClass=group)(member=?))` | |
| Attributes | Account Type Attribute | `objectClass` | Keep |
| Attributes | Description Attribute | `displayName` | Was `description` (usually empty in AD) |
| Attributes | Primary E-mail Attribute | `mail` | Keep |
| Attributes | E-mail Alias Attribute | `mailAlias` | Keep: not in AD, so it finds nothing; harmless |
| Attributes | Member Of Attribute | `memberOf` | Keep |
| Attributes | Password Attribute | `userPassword` | Keep: unused with bind authentication |
| Attributes | Password Changed Attribute | `pwdLastSet` | Was `pwdChangeTime` (OpenLDAP). Lets Stalwart end old sessions after a password change |
| Attributes | Group Object Class | `group` | Was `groupOfNames` |

To change an attribute: click the **×** on the old tag, type the new value, press **Enter**. Each field should end with one tag.

> **Save**

**Expected result (passed 2026-12-03):** saves with no error; reopened, every field matches the table.

> **Roadblock:** the Recipient Filter saved as `...(objectClass=inetOrgPerson)(|(mail(|(&(objectCla...`: the AD filter had been pasted into the middle of the OpenLDAP default instead of replacing it. Mail for AD users would have been rejected. **Fix:** click in the box, **Ctrl+A**, **Delete**, paste the filter, then press **Home** and **End** to check it starts `(|(&(objectClass=user)` and ends `(mail=?)))`. **Lesson:** when replacing a value in a web form, clear the box completely, then check both ends before saving.

### F7. Switch Stalwart to AD and test

**▶ Run on:** browsers on the admin desktop, then `twmail` (Bash).

**Two settings that look alike:**

| Page | Setting | What it does |
| --- | --- | --- |
| Settings > Authentication > **Directories** | The directory object (F6) | **Defines** the connection to AD. Changes nothing on its own |
| Settings > Authentication > **General** > Directory | **Authentication Directory** | **Chooses** which directory sign-ins use. Empty ("Select...") means the internal directory |

1. **Safety net:** in a **private window**, browse to `https://twmail.techworks.local/admin` and sign in with the username `recovery` (it is a username, not a page). Keep it open until F7 passes.
2. In the normal window:

```
> Settings
> Authentication
> General
> Directory
> Authentication Directory: Active Directory (techworks.local)
> Save
```

**Expected result:** after a page refresh, the field still shows `Active Directory (techworks.local)`.

3. **Apply it. ▶ Run on: `twmail`.** `sudo systemctl restart stalwart`. In this lab, saving alone was **not** enough: the first test after saving still failed, and the test after the restart passed.

4. **Test an AD user over IMAP. ▶ Run on: `twmail` (Bash).** Run `hostname` first. Do **not** add `-v` (see the security roadblock).

```
curl --url "imaps://twmail.techworks.local/" --user "amy.fin@techworks.local"
```

curl prompts for Amy's **AD password**.

**Expected result (passed 2026-12-07):**

```
* LIST (\Trash) "/" "Deleted Items"
* LIST (\Drafts) "/" "Drafts"
* LIST () "/" "INBOX"
* LIST (\Junk) "/" "Junk Mail"
* LIST (\Sent) "/" "Sent Items"
```

**What this proves:** Stalwart searched AD as `svc_stalwart_ldap` over LDAPS, found Amy by UPN, bound as Amy to check her password (bind authentication), and created her mailbox and default folders at first sign-in. Nobody created the account in Stalwart by hand: AD is now the source of truth for mail users.

**Expected side effect:** `admin@techworks.local` may stop working, because it lives in the internal directory. Use the `recovery` window until F8.

**Troubleshooting history (2026-12-04 to 2026-12-07):**

- **TLS to Stalwart passed from the first attempt:** `subject: CN=twmail.techworks.local`, `issuer: ... CN=Techworks Root CA`, valid 2026-11-30 to 2028-11-29, `SSL certificate verify ok` (SAM-ADM-006 Part E).
- Attempt 1: `A002 NO [AUTHENTICATIONFAILED] Authentication failed`. Attempt 2, after resetting Amy's password with "User must change password at next logon" unticked: `curl: (67) Login denied`. Not a password problem.
- The Stalwart log (level **Info**) showed only `admin@techworks.local` sign-ins: Info does not log failed sign-ins. Raising the log tracer (Settings > Telemetry > **Tracers** > log file tracer > Logging level) did not take effect in the time tried. A check of DC-02's Security log (events 4624/4625 for `svc_stalwart_ldap` and `amy.fin`) was planned but not needed.
- **Root cause:** Settings > Authentication > **General** > **Authentication Directory** was empty, so Stalwart used its internal directory, where Amy does not exist. The F6 directory had been created, but never made active.

> **Roadblock (root cause of F7 failures):** the directory was created under **Authentication > Directories**, but the **Authentication Directory** field under **Authentication > General** was still empty ("Select..."), meaning "use the internal directory". Stalwart never contacted AD for sign-ins. **Fix:** set the field, Save, restart Stalwart. **Lesson:** when a sign-in fails with no trace of the back end (no LDAP events, no bind on the DC), check that the integration is actually switched on before debugging the integration itself.

> **Roadblock:** after saving the directory, the next test still returned `Login denied`; it passed after `sudo systemctl restart stalwart`. **Fix:** restart Stalwart after changing the authentication directory.

> **Roadblock (security):** with `curl -v`, the line `> A002 AUTHENTICATE PLAIN <text>` is **base64, not encryption**. It decodes to the username and password. A screenshot of it was shared. **Fix:** reset the user's password in ADUC; test without `-v`, or blank that line in screenshots and tickets.

> **Roadblock:** `https://twmail.techworks.local/login` shows **"Sign in with an app ... This sign-in page cannot be used directly."** It is the OAuth page that mail apps open. **Fix:** test with `curl` over IMAP or a mail client.

> **Roadblock:** `https://twmail.techworks.local/recovery/` returned `404 Not Found`. `recovery` is the recovery admin's **username**, not a page. **Fix:** sign in at `/admin` with username `recovery`.

> **Roadblock:** `sudo tail -n 40 /var/log/stalwart/stalwart.log*` gave `cannot open '/var/log/stalwart/stalwart.log*': No such file or directory`, though it had worked earlier from a root shell. **Cause:** the `*` is expanded by **your** shell before `sudo` runs. A normal user cannot list `/var/log/stalwart/`, so the pattern stays literal. **Fix:** name the file exactly (`stalwart.log.$(date -u +%F)`; files are named by **UTC date**, so after 19:00 Eastern it is already the next day), or let root expand it: `sudo sh -c 'tail -n 40 /var/log/stalwart/stalwart.log.*'`.

> **Roadblock:** Event Viewer on the admin laptop could not connect to DC-02 (`cannot be connected ... enable COM+ Network Access (DCOM-In) and all rules in the Remote Event Log Management group`). **Workaround:** RDP to DC-02 and use Event Viewer there. **Open item:** enable those firewall rules on servers by GPO (needed for observability, SAM-ADM-011).

### F8. AD administrator, retire the recovery admin, mail between two users

**Order (from Stalwart's documentation, "Promoting the first administrator"):** accounts from AD exist in Stalwart only after their first sign-in, so the future admin signs in once, the recovery admin gives it a role, the new admin is tested, and only then is the recovery admin removed.

#### F8a. Create the admin account in Stalwart

**▶ Run on:** desktop, private browser window. Browse to `https://twmail.techworks.local/account` and sign in as `<domain-admin>@techworks.local` with its AD password.

**Expected result (passed 2026-12-07):** the Account Manager opens; Management > Directory > Accounts now lists the account (created at first sign-in), alongside `amy.fin` and the internal `admin@techworks.local`.

**Account choice:** the existing domain admin account (a member of `gg_linux_admins`). A dedicated mail-admin account, or granting the role to an AD group (AGDLP), is tidier and is an open item.

#### F8b. Give it the Administrator role

**▶ Run on:** desktop, the window signed in as **`recovery`** (check the account menu, top right, shows `recovery`).

```
> Management
> Directory
> Accounts
> <domain-admin>@techworks.local
> Groups & Roles
> Roles, TYPE: Administrator role
> Permissions: Inherited permissions (leave)
> Save
```

**Expected result (passed):** reopened, the account shows **Administrator role**.

#### F8c. Test the new admin

**▶ Run on:** desktop, a **new** private window (close older ones, so no session is reused). Sign in at `https://twmail.techworks.local/admin` as `<domain-admin>@techworks.local`.

**Expected result (passed):** the admin console, with **Management** and **Settings** in the Sections menu.

**Side effect (confirmed):** `admin@techworks.local` now returns "Invalid username or password": it lives in the internal directory, which sign-ins no longer use. It stays in the account list, unused.

#### F8d. Retire the recovery admin

**▶ Run on:** `twmail` (Bash).

```
sudo cp -p /etc/stalwart/stalwart.env /etc/stalwart/stalwart.env.bak-$(date +%F)
sudo vim /etc/stalwart/stalwart.env
```

Put `#` at the start of the **`STALWART_RECOVERY_ADMIN=`** line only. Commented rather than deleted: it can be re-enabled in an emergency (the password stays in the password manager, entry "Stalwart recovery - twmail").

**Check every variable, with values hidden, before restarting:**

```
sudo grep -nE 'LDAP_BIND_PASSWORD|STALWART_RECOVERY' /etc/stalwart/stalwart.env | sed 's/=.*/=<hidden>/'
```

**Expected result:** `#STALWART_RECOVERY_ADMIN=<hidden>` (commented) and `LDAP_BIND_PASSWORD=<hidden>` (**not** commented).

```
sudo systemctl restart stalwart
sudo grep -c '^STALWART_RECOVERY_ADMIN' /etc/stalwart/stalwart.env
sudo sh -c 'tr "\0" "\n" < /proc/$(pidof stalwart)/environ' | grep -c '^LDAP_BIND_PASSWORD='
```

**Expected result (passed after the fix below):** `0`, then `1`. The second command reads the **running** process's environment, which proves Stalwart loaded the variable (not just that the file has it). The whole read runs inside `sudo sh -c '...'` because a `<` redirect is opened by your own shell before `sudo` starts (see the G4 roadblock).

**Test (private windows, `/admin`):**

| Username | Expected | Result |
| --- | --- | --- |
| `recovery` | "Invalid username or password" | Rejected |
| `nobody@techworks.local` (does not exist) | "Invalid username or password" | Passed after the fix |
| `<domain-admin>@techworks.local` | Admin console | Passed |

Then delete the backup (it holds the recovery password in clear text): `sudo rm /etc/stalwart/stalwart.env.bak-$(date +%F)`.

> **Roadblock (outage):** after the restart, every new sign-in returned **"Temporary server failure"**, including `recovery` and a made-up user. The open admin window kept working only because its session predated the restart. The log said: `ERROR Store not configured ... "Directory is unavailable because it failed to initialize", "Environment variable 'LDAP_BIND_PASSWORD' not found"`. **Cause:** while commenting out the recovery line in vim, the `LDAP_BIND_PASSWORD` line was commented out too. With the directory unable to start, AD sign-ins failed for everyone. **Fix (no vim needed):**
>
> ```
> sudo sed -i 's/^#[[:space:]]*LDAP_BIND_PASSWORD=/LDAP_BIND_PASSWORD=/' /etc/stalwart/stalwart.env
> sudo systemctl restart stalwart
> ```
>
>If the line had been deleted instead, add it back by hand as in F6a.  **Lessons:** in a file of secrets, change one line, then run the hidden-values `grep` before restarting. "Temporary server failure" at sign-in means the back end is broken, not the password; "Invalid username or password" means the back end answered.

> **Roadblock:** `recovery` was first rejected with "Invalid username or password" **before** it was retired. **Cause:** the wrong password was typed; the line in the file was correct. **Fix:** the password is now recorded in KeePass as "Stalwart recovery - twmail".

> **Roadblock:** `nobody@techworks.local` was typed into the address bar (`/nobody/`, a 404), as `/recovery/` had been earlier. **Fix:** test usernames go in the **Username** box of the `/admin` sign-in page.

#### F8e. Put the log file back to daily, at Info

The log file tracer had been left on **per-minute** rotation (files named `stalwart.log.2026-12-07T20:09`, about 340 bytes each), probably while editing the tracer on 2026-12-04. That is why no file was named for the day.

**▶ Run on:** desktop, Stalwart admin.

```
> Settings
> Telemetry
> Tracers
> the log file tracer (/var/log/stalwart/, stalwart.log)
> Rotate frequency: Daily
> Logging level: Info
> Save
```

`sudo systemctl restart stalwart`, then `sudo ls -lt /var/log/stalwart/ | head -3`.

**Expected result (passed):** a file named `stalwart.log.2026-12-07` (date only) is the newest; no new per-minute files. Files are named by **UTC** date.

**Note:** reading the logs needs `sudo` (`cat` gave `Permission denied`: files are owned by `stalwart`, mode `-rw-r--r--` but the folder is not readable by other users).

#### F8f. Mail between two AD users

**▶ Run on:** `twmail` (Bash), one line at a time. curl asks for Amy's password, then Ben's.

```
printf 'From: amy.fin@techworks.local\r\nTo: ben.gis@techworks.local\r\nSubject: F8 test\r\n\r\nHello Ben, this is a test from Amy.\r\n' > /tmp/f8-test.eml
curl --url "smtps://twmail.techworks.local:465" --user "amy.fin@techworks.local" --mail-from "amy.fin@techworks.local" --mail-rcpt "ben.gis@techworks.local" --upload-file /tmp/f8-test.eml
curl --url "imaps://twmail.techworks.local/INBOX" --user "ben.gis@techworks.local" --request "EXAMINE INBOX"
rm /tmp/f8-test.eml
```

**Expected result (passed 2026-12-07):** the send shows only curl's progress meter (about 117 bytes uploaded) and no error; Ben's mailbox shows `* 1 EXISTS` and `OK [UIDNEXT 2]`.

**What this proves:** Amy authenticated to SMTP submission (465) with her AD password; Stalwart accepted `ben.gis@techworks.local` because the recipient filter found that `mail` attribute in AD; Ben's account was created **when mail arrived for him**, before he had ever signed in; Ben then signed in with his AD password.

**Part F result:** AD is the source of truth for Stalwart. Users sign in with domain accounts over IMAP and SMTP, an AD account administers the server, and no break-glass credential is left active.

---

## Part G: Finish the server (banner, Cockpit, 8080, reboot test, retire VM 400)

**Outcome:** twmail is finished to the same standard as twredhat, the setup listener is closed to the network, everything survives a reboot, and the old VM it replaced is gone.

| Step | What | Date | Result |
| --- | --- | --- | --- |
| G1 | Login banner | 2026-12-07 | Passed |
| G1b | Red Hat registration message turned off | 2026-12-07 | Passed |
| G2 | Cockpit check (installed 2026-11-30 in SAM-ADM-006 E3) | 2026-12-07 | Passed |
| G3 | 8080 listener bound to `127.0.0.1` | 2026-12-07 | Passed |
| G4 | Reboot test | 2026-12-07 | Passed |
| G5 | VM 400 deleted; backup job tidied and retention lowered | 2026-12-07 | Done; first prune at the 2026-12-08 02:00 run |

### G1. The login banner

**▶ Run on:** twmail, over SSH from the desktop as `<domain-admin>@techworks.local`. Remote.

Same script as SAM-ADM-004 G1; only the comment line differs.

```
hostname
sudo vim /etc/profile.d/techworks-info.sh
```

Paste in paste mode (`:set paste`, Enter, `i`, paste, `Esc`, `:wq`):

```
# Techworks: show server facts at sign-in (managed file, see SAM-ADM-005 Part G)
[ -n "$PS1" ] || return 0
printf '\n  %-9s %s\n' "Host:"    "$(hostname -f)"
printf '  %-9s %s\n'   "OS:"      "$(. /etc/os-release && echo "$PRETTY_NAME")"
printf '  %-9s %s\n'   "Address:" "$(hostname -I | awk '{print $1}')"
printf '  %-9s %s\n'   "Domain:"  "$(realm list --name-only 2>/dev/null | head -1)"
printf '  %-9s %s\n'   "Uptime:"  "$(uptime -p)"
printf '  %-9s %s\n\n' "User:"    "$(whoami)"
```

Paste as one line:

```
sudo chmod 0644 /etc/profile.d/techworks-info.sh && bash -n /etc/profile.d/techworks-info.sh && echo "syntax OK"
```

Sign out and back in, then test a non-interactive session from the desktop (PowerShell):

```
ssh -l <domain-admin>@techworks.local twmail.techworks.local hostname
```

**Expected result (passed):** `syntax OK`; at sign-in:

```
  Host:     twmail.techworks.local
  OS:       Red Hat Enterprise Linux 10.3 (Coughlan)
  Address:  <twmail-address>
  Domain:   techworks.local
  Uptime:   up ...
  User:     <domain-admin>@techworks.local
```

The non-interactive `ssh ... hostname` prints only `twmail.techworks.local`, with no banner: the `[ -n "$PS1" ]` line keeps `scp`, scripts and Ansible undisturbed.

### G1b. Turn off the Red Hat registration message

Above the banner, every sign-in showed Red Hat's message about `rhc`, Red Hat Lightspeed (formerly Insights) and registration. It is not from the banner script: it is a message-of-the-day file shipped by `insights-client`. The lab is unregistered by design, so the message is noise.

**▶ Run on:** twmail, over SSH.

```
ls -l /etc/motd.d/ && cat /etc/motd
```

**Expected result:** two links, `cockpit -> ../../run/cockpit/issue` and `insights-client -> /etc/insights-client/insights-client.motd`; `/etc/motd` is empty.

```
sudo ln -sf /dev/null /etc/motd.d/insights-client
ls -l /etc/motd.d/insights-client
```

**Expected result (passed):** the link now points to `/dev/null`; the next sign-in shows only `Last login:` and the Techworks banner. Still gone after the reboot (G4).

**Why a link to `/dev/null` and not `rm`:** the entry stays in place, pointing at an empty file, so it is obvious it was switched off on purpose, and it is one command to undo.

**Rollback:** `sudo ln -sf /etc/insights-client/insights-client.motd /etc/motd.d/insights-client`.

> **Roadblock:** the check `ls -l /etc/motd.d/insights-client` was typed together with the words of the expected result, `shows -> /dev/null`. ls reported `cannot access 'shows'` and `cannot access '-'`, and the `>` sent the real output to `/dev/null`, so nothing useful showed. Harmless. **Lesson:** a command line and its expected result are separate; copy only the command.

### G2. Cockpit (check only)

Cockpit was installed on twmail on 2026-11-30 and given the `twmail.techworks.local` certificate from `Techworks Root CA` (SAM-ADM-006 Part E3: `dnf install cockpit`, `systemctl enable --now cockpit.socket`, certificate and key copied into `/etc/cockpit/ws-certs.d/`). Minimal Install does not include Cockpit, although firewalld allows the `cockpit` service by default.

**▶ Run on:** twmail, over SSH; then a browser on the desktop.

```
systemctl is-active cockpit.socket
sudo firewall-cmd --list-services
sudo /usr/libexec/cockpit-certificate-ensure --check
openssl s_client -connect twmail.techworks.local:9090 </dev/null 2>/dev/null | grep -E "subject=|issuer=|Verify return code"
sudo openssl x509 -in /etc/cockpit/ws-certs.d/twmail.techworks.local.crt -noout -enddate
```

**Expected result (passed):** `active`; services include `cockpit`; `Would use certificate /etc/cockpit/ws-certs.d/twmail.techworks.local.crt`; `subject=CN=twmail.techworks.local`, `issuer=DC=local, DC=techworks, CN=Techworks Root CA`, `Verify return code: 0 (ok)`; `notAfter=Nov 29 21:09:19 2028 GMT`.

Browser: `https://twmail.techworks.local:9090`, sign in as `<domain-admin>@techworks.local`. **Expected result (passed):** no certificate warning; **Administrative access** turns on through the same AD group and sudo rule as Part D. The Health card shows "Not connected to Insights": expected, unregistered by design.

**Why socket activation:** systemd listens on 9090 and starts Cockpit only when someone connects, so it uses no RAM while idle on a 2 GB server.

### G3. Close the setup listener to the network

Stalwart's own security guidance says to disable the 8080 HTTP listener after setup. Until now it was blocked only by the firewall (E6). It was **rebound to `127.0.0.1`**, not deleted (see Design decisions).

**▶ Run on:** Proxmox web UI, then twmail over SSH, then the Stalwart admin in a browser on the desktop.

1. **Snapshot first:**

```
pve02
> 501 (twmail)
> Snapshots
> Take Snapshot
> Name: pre-G3-listener
> Take Snapshot
```

2. **Before:**

```
sudo ss -tlnp | grep stalwart
```

**Expected result:** `*:8080` among the seven listeners.

3. **Rebind:** sign in at `https://twmail.techworks.local/admin`, then:

```
> Settings
> Network
> Listeners
> http (Protocol HTTP, Bind addresses *:8080 or [::]:8080)
> Bind addresses: click × on the 8080 tag, type 127.0.0.1:8080, press Enter
> Save
```

Do not touch the listener named `https` (`[::]:443`): it serves the admin UI.

**Expected result:** the Listeners list shows `http  HTTP  127.0.0.1:8080`; `https`, `sieve`, `pop3s`, `imaps`, `submissions`, `smtp` unchanged.

4. **Apply and check:**

```
sudo systemctl restart stalwart
sudo ss -tlnp | grep stalwart
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8080/admin
```

**Expected result (passed):** `127.0.0.1:8080` and the other six on `*`; `curl` returns `302` (a redirect to the sign-in page: the listener answers locally). The admin UI on 443 still signs in.

**Why:** defence in depth. Before, one firewall rule was all that stood between the network and an unencrypted admin port. Now nothing outside the server can reach it, even if the firewall is later opened wide.

**Emergency access if the 443 admin page breaks** (desktop, one line; keep the window open, then browse to `http://localhost:8080/admin` on the desktop):

```
ssh -L 8080:127.0.0.1:8080 -l <domain-admin>@techworks.local twmail.techworks.local
```

**Rollback:** set Bind addresses back to the value from step 2 and restart, or roll back to the snapshot.

> **Roadblock:** the local `curl` test was first run in **PowerShell on the desktop** and failed with `Invoke-WebRequest : Missing an argument for parameter 'SessionVariable'`. Two causes: in Windows PowerShell, `curl` is an alias for `Invoke-WebRequest`, which does not understand `-s -o -w`; and on the desktop `127.0.0.1` is the desktop itself, not twmail. **Fix:** run it on twmail (check the prompt shows `@twmail`). Being unreachable from the desktop is exactly what this step set out to achieve.

### G4. Reboot test

**▶ Run on:** twmail, over SSH (Proxmox console if SSH does not return); then a browser on the desktop.

```
hostname
sudo systemctl reboot
```

After about a minute, sign in again, then:

```
systemctl is-active stalwart cockpit.socket sssd
sudo ss -tlnp | grep stalwart
sudo sh -c 'tr "\0" "\n" < /proc/$(pidof stalwart)/environ' | grep -c '^LDAP_BIND_PASSWORD='
sudo grep -i 'failed to initialize' /var/log/stalwart/stalwart.log.$(date -u +%F)
curl --url "imaps://twmail.techworks.local/" --user "amy.fin@techworks.local"
realm list | grep -E 'configured|permitted'
findmnt /repo
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8080/admin
```

**Expected result (all passed 2026-12-07):**

| Check | Result | Proves |
| --- | --- | --- |
| SSH sign-in | Banner with `up 0 minutes`; no Red Hat message | Network, `sssd`, sign-in rule, `profile.d`, G1b |
| `is-active` | `active` three times | Stalwart, Cockpit socket and `sssd` start at boot |
| `ss` | `127.0.0.1:8080` plus 25, 465, 993, 995, 4190, 443 on `*` | G3 survives a restart of the whole server |
| `failed to initialize` | No output | The AD directory started (no repeat of the F8d outage) |
| Amy over IMAP | The five `* LIST` lines | Bind password loaded, LDAPS to DC-02, AD sign-in |
| `realm list` | `kerberos-member`; `permitted-groups: dl_twmail_admins@techworks.local` | Domain membership and sign-in rule |
| `findmnt /repo` | `/dev/sr0  iso9660  ro,...` | The `/etc/fstab` line |
| `curl` 8080 | `302` | The local listener answers |
| Browser | `/admin` and `:9090` open with no certificate warning | Both certificates and the admin role |

The `environ` check is optional once Amy signs in: her sign-in already proves the bind password was loaded.

> **Roadblock:** `sudo tr '\0' '\n' < /proc/$(pidof stalwart)/environ | ...` gave `-bash: /proc/909/environ: Permission denied` and a count of `0`. **Cause:** the `<` redirect is opened by **your** shell before `sudo` runs, so it is read without root rights (the same cause as the `stalwart.log*` glob roadblock in F7). **Fix:** run the whole read as root: `sudo sh -c 'tr "\0" "\n" < /proc/$(pidof stalwart)/environ' | grep -c '^LDAP_BIND_PASSWORD='`. F8d and the command reference were corrected.

After G4 passed, VM 501's three snapshots (`Stalwartsnapshot`, `Pre-LDAPs`, `pre-G3-listener`) were removed (Snapshots > select > Remove, one at a time). Snapshots grow as the disk changes and are not backups; the nightly job is the recovery path.

### G5. Retire VM 400 (`locator01`) and tidy the backup job

**▶ Run on:** Proxmox web UI, `pve02`. Remote.

1. **Keep one copy as the rollback:**

```
pve02
> lab-backup
> Backups
> select vzdump-qemu-400-<latest date>.vma.zst
> Change Protection
```

**Expected result (passed):** a shield on that row (2026-12-07 02:07); **Remove** is greyed out while it is selected. "Change Protection" switches at once; no dialog opens.

2. **Delete the VM and its job entries:**

```
400 (locator01)
> More
> Remove
> type 400 to confirm
> tick Purge from job configurations
> tick Destroy unreferenced disks owned by guest
> Remove
```

**Expected result (passed):** 400 gone from the tree; the backup job's included guests list 210, 220, 300, 500, 501.

3. **Check the backup jobs:**

```
Datacenter
> Backup
```

**Found:** two jobs with the same schedule (02:00), storage (`lab-backup`) and selection (All): the active one (`keep-daily=7,keep-weekly=2`) and a **disabled duplicate** with no retention ("Fallback from storage config"), origin unknown. The duplicate was removed (select > **Remove** > Yes); this deletes job settings only, not backups.

4. **Lower retention on the remaining job:**

```
Datacenter
> Backup
> select the job
> Edit
> Retention
> Keep Daily: 3
> Keep Weekly: 1
> (other Keep fields empty)
> OK
```

**Expected result (passed):** one job, Enabled ✔, Retention `keep-daily=3,keep-weekly=1`. The job prunes each guest after backing it up, so the old copies go at the next run (2026-12-08 02:00) with no manual deletion. About four copies per VM instead of nine; one night's set (DC-02, TW-CA01, devops02, RedHat, twmail) is about 47 GiB.

5. **The old 400 copies:** the job no longer backs up 400, so it will not prune them. Remove them with **Prune group qemu/400** (Keep Last `1`, read the preview, then Prune; protected copies are never pruned), removing any leftover unprotected copy by hand. About 99 GiB (8 × 12.3 GiB).

**Why keep three days for Tier 0:** DC-02 and TW-CA01 are on this job. If a bad change goes unnoticed for a day or two, a clean copy still exists. The CA also has its own backup on `TWMGMT` (SAM-ADM-006).

> **Roadblock:** the job's details window showed **`Enabled: No`**, which looked like nightly backups had stopped. **Cause:** it was the disabled duplicate job; the real job was enabled and had run every night. **Lesson:** check the job list, not one job's details, and remove duplicate jobs so the list is unambiguous.

**Part G result:** twmail is finished: banner, Cockpit with a trusted certificate, no network-facing setup port, a clean reboot, and VM 400 retired with one protected copy kept.

---

## Open items

- [x] Part A: VM 501 built, Minimal Install, hostname and static address (2026-11-25).
- [x] Part B: SSH; local DVD repository (2026-11-25).
- [x] Part C: joined to `techworks.local`; A and PTR records registered (2026-11-25).
- [x] Part D: sign-in and sudo limited to `dl_twmail_admins` (2026-11-25).
- [x] Part E: Stalwart 1.2.1 installed; wizard; firewall; ports tested (2026-11-25 to 2026-11-26).
- [x] Scope internal only; mail domain `techworks.local`.
- [x] `TWMAIL` and `TWREDHAT` moved to the `Servers` OU (2026-11-28, SAM-ADM-006 A5).
- [x] Part F blocker (LDAP signing) cleared: LDAPS on both DCs, root trusted on twmail (2026-11-30, SAM-ADM-006 C, D).
- [x] Stalwart serves a certificate from `Techworks Root CA` (2026-11-30, SAM-ADM-006 Part E; verified by curl 2026-12-04).
- [x] Recovery admin set (2026-12-02); F5 LDAPS bind on both DCs (2026-12-02); F6 directory created (2026-12-03).
- [x] F7: Authentication Directory set to AD; `amy.fin` signs in over IMAP; mailbox created (2026-12-07).
- [x] `amy.fin`'s AD password reset after the `curl -v` exposure (2026-12-04).
- [x] `admin@techworks.local` no longer signs in (internal directory unused), as expected.
- [x] F8: AD admin; recovery admin retired; log back to daily at Info; mail from `amy.fin` to `ben.gis` delivered (2026-12-07).
- [x] Part G: banner, Red Hat message off, Cockpit checked, 8080 bound to `127.0.0.1`, reboot test passed (2026-12-07).
- [x] VM 400 deleted and purged from the backup job; newest backup protected; duplicate backup job removed; retention `keep-daily=3,keep-weekly=1` (2026-12-07).
- [ ] 2026-12-08: check `lab-backup` after the 02:00 run (about four copies per VM) and that only the protected 400 copy remains.
- [ ] Unprotect and delete the last `locator01` backup when it is no longer wanted.
- [ ] Enable Remote Event Log Management and COM+ Network Access (DCOM-In) firewall rules on servers by GPO.
- [ ] Grant the Stalwart Administrator role through an AD group (AGDLP), or a dedicated mail-admin account, instead of the domain admin account.
- [ ] Delete the leftover per-minute log files (`stalwart.log.*T*`) from 2026-12-04 to 2026-12-07.
- [ ] No directory failover (free edition): DC-02 down means no AD mail sign-ins. Manual switch to `ldaps://dc-01.techworks.local`.
- [ ] pfSense hands out the domain `ourhom3.arpa` by DHCP: change to `techworks.local` (System > General Setup > Domain, or Services > DHCP Server > LAN > Domain name). Also fixes the DC-02 stray suffix.
- [ ] Apply G1b (Red Hat message off) to twredhat if it shows the same message.
- [ ] Later: owned public domain as a second mail domain and AD UPN suffix; relay for internet mail.

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| RHEL 10 will not boot the installer: `Fatal glibc error: CPU does not support x86-64-v3` | Proxmox CPU type `x86-64-v2-AES` | Processors > Type `x86-64-v3` |
| First boot shows `localhost` and a DHCP address | Installer network settings not saved | A4, A5 |
| Search domain `ourhom3.arpa` | Comes from pfSense DHCP | Static profile with `techworks.local`; fix pfSense (open item) |
| `arp`, `route`: `command not found` | `net-tools` not installed on RHEL 10 | `ip neigh`, `ip route` |
| `vim: command not found` | Minimal Install has `vi` only | Use `vi`; install `vim-enhanced` |
| `findmnt --verify`: `iso9660 seems unsupported` | Driver not loaded until first mount | `mount -a`, then verify again |
| `realm`/`real: command not found` | Typo | `realm` |
| `nslookup <new server>`: `Non-existent domain` | Asked the other DC before it picked up the change | Wait about 3 minutes, or `nslookup <name> <dc02-address>` |
| `sudo: -: command not found` | `sudo -` typed instead of `su -` | `su - <user>@techworks.local` |
| AD user: `su: Permission denied` with the right password | Not in a permitted group | Add to `gg_linux_admins` in AD; `sudo sss_cache -E` |
| `sudo: Sorry, try again` | Mistyped sudo password | Retype |
| No new bootstrap password after restart | Setup already finished; bootstrap mode is over | Use `admin@techworks.local`, or the recovery admin (F4a) |
| `Unknown client id` at `:8080/admin` | Old setup address after setup | `https://twmail.techworks.local/admin` |
| `ldapsearch`: `Invalid credentials (49)`, `data 52e` | Wrong password | Reset in ADUC |
| `ldapsearch`: `Strong(er) authentication required (8)` | DC enforces LDAP signing; simple bind on 389 refused | Use `ldaps://` (636) with a DC certificate (SAM-ADM-006) |
| `ldapsearch` shows `search reference` lines | AD referrals to its other partitions | Normal; ignore |
| `https://.../admin` times out | `https` not allowed in firewalld | `firewall-cmd --permanent --add-service=https`, `--reload` |
| Mail client cannot connect on 587 or 143 | Stalwart listens on 465 and 993 only | Configure the client for 465 (SSL/TLS) and 993 (SSL/TLS) |
| Recovery admin cannot sign in | Wrong password typed; or line starts with `#`, has no `recovery:` username, or no restart | Check the password manager entry; F4a |
| A variable in `stalwart.env` has no effect | Stalwart not restarted since the edit | `systemctl show stalwart -p ActiveEnterTimestamp`; restart |
| Failover Server URLs field locked | Paid-edition feature | Single URL; manual switch to DC-01 |
| Directory saved but mail for AD users rejected | Filter pasted into the OpenLDAP default | Clear the box, paste, check both ends (F6b) |
| `/login` page: "This sign-in page cannot be used directly" | OAuth page for mail apps | Test with `curl` over IMAP |
| Every new sign-in: "Temporary server failure" | Directory failed to start (e.g. `LDAP_BIND_PASSWORD` missing or commented) | Read the log; hidden-values `grep` of `stalwart.env`; fix; restart (F8d) |
| Log files named `stalwart.log.<date>T<hh:mm>`, one per minute | Tracer rotation set to per-minute | Tracers > Rotate frequency: Daily (F8e) |
| `curl imaps`: `NO [AUTHENTICATIONFAILED]` or `(67) Login denied` for an AD user, nothing in the log | Authentication Directory empty (internal directory in use) | Authentication > General > Authentication Directory: AD; Save; restart (F7) |
| Still `Login denied` right after saving the directory | Change not applied yet | `sudo systemctl restart stalwart` |
| `/recovery/` returns 404 | `recovery` is a username, not a page | Sign in at `/admin` as `recovery` |
| Event Viewer cannot connect to a DC remotely | Remote Event Log firewall rules off | RDP to the DC; GPO later (open item) |
| Log shows no failed sign-ins | Log level Info logs successes only | Settings > Telemetry > Tracers > log tracer > Logging level |
| `sudo tail ... stalwart.log*`: `No such file or directory` | Glob expanded by the unprivileged shell | Exact filename, or `sudo sh -c '...'` |
| `sudo tr ... < /proc/<pid>/environ`: `Permission denied` | Redirect opened by the unprivileged shell | `sudo sh -c 'tr "\0" "\n" < /proc/$(pidof stalwart)/environ'` (G4) |
| Feature greyed out with a padlock | Paid-edition feature | Plan without it (Design decisions, Edition) |
| Red Hat registration/Lightspeed text at every sign-in | `insights-client` message-of-the-day file | `sudo ln -sf /dev/null /etc/motd.d/insights-client` (G1b) |
| `curl -s -o ... -w`: `Invoke-WebRequest ... SessionVariable` | Ran in Windows PowerShell, where `curl` is an alias | Run on twmail; on Windows use `curl.exe` |
| Admin UI on 443 broken | Listener or certificate problem | SSH tunnel to `127.0.0.1:8080` (G3) |
| Backup job details show `Enabled: No` | Looking at a second, disabled job | Datacenter > Backup list; remove duplicates (G5) |
| Old backups of a deleted VM never pruned | The job only prunes guests it still backs up | Prune group `qemu/<id>`, or remove by hand (G5) |

## Command reference

| Task | Command |
| --- | --- |
| Set the hostname | `sudo hostnamectl set-hostname twmail.techworks.local` |
| Is an address in use (ARP) | `ip neigh show <address>` |
| Neighbours / MAC table | `ip neigh` |
| Routing table | `ip route` |
| Trace the path to a host | `tracepath <host>` or `traceroute <host>` |
| Listening ports (and which program) | `sudo ss -tlnp` |
| Menu tool for network settings | `sudo nmtui` |
| Static address in one command | `sudo nmcli connection modify ens18 ipv4.method manual ...` |
| Apply a connection | `sudo nmcli connection up ens18` |
| Resolve a name as the system does | `getent hosts <name>` |
| SSH to the server | `ssh <local-admin>@<twmail-address>` |
| SSH as an AD admin | `ssh -l <domain-admin>@techworks.local twmail.techworks.local` |
| Run one command over SSH (no banner) | `ssh -l <domain-admin>@techworks.local twmail.techworks.local hostname` |
| Check `/etc/fstab` | `sudo findmnt --verify` |
| Mount everything in `/etc/fstab` | `sudo mount -a` |
| List repositories | `sudo dnf repolist` |
| Discover / join the domain | `realm discover techworks.local` / `sudo realm join techworks.local` |
| Join status and login policy | `realm list` |
| AD user's groups | `id <user>@techworks.local` |
| Re-register DNS (Linux) | `sudo systemctl restart sssd` |
| Ask a specific DNS server | `nslookup <name> <server-address>` |
| Expire the sssd cache | `sudo sss_cache -E` |
| Allow one group to sign in | `sudo realm deny --all` then `sudo realm permit -g <group>@techworks.local` |
| Edit a sudoers drop-in | `sudo visudo -f /etc/sudoers.d/<file>` |
| Check sudoers | `sudo visudo -c` |
| Switch user / run as root | `su - <user>` / `sudo <command>` |
| Check a shell script's syntax | `bash -n <file>` |
| Message-of-the-day files | `ls -l /etc/motd.d/` |
| Silence one message-of-the-day file | `sudo ln -sf /dev/null /etc/motd.d/<name>` |
| Test outbound HTTPS | `curl -sI https://github.com \| head -1` |
| Is a package installed | `rpm -q <package>` |
| Download a script, then read it | `curl ... -o install.sh` / `less install.sh` |
| Service status | `systemctl is-active stalwart` |
| Several services at once | `systemctl is-active stalwart cockpit.socket sssd` |
| Service log | `sudo journalctl -u stalwart -n 50 --no-pager` |
| Stalwart's own log (today, UTC-dated) | `sudo tail -50 /var/log/stalwart/stalwart.log.$(date -u +%F)` |
| Search the log for sign-in events | `sudo grep -iE 'auth\|ldap\|directory' /var/log/stalwart/stalwart.log.$(date -u +%F) \| tail -30` |
| Restart Stalwart | `sudo systemctl restart stalwart` |
| When the service last started | `systemctl show stalwart -p ActiveEnterTimestamp` |
| Which environment file the unit loads | `systemctl cat stalwart \| grep -i EnvironmentFile` |
| Is a variable set (without printing it) | `sudo grep -c '^<NAME>=' /etc/stalwart/stalwart.env` |
| Open a port until the next reload | `sudo firewall-cmd --add-port=<port>/tcp` |
| Allow services permanently | `sudo firewall-cmd --permanent --add-service={smtp,smtps,imaps,https}` |
| Apply permanent firewall rules | `sudo firewall-cmd --reload` |
| Show allowed services / ports | `sudo firewall-cmd --list-services` / `--list-ports` |
| Test a port from Windows | `Test-NetConnection <host> -Port <port>` |
| Test an LDAP bind over TLS | `ldapsearch -H ldaps://<dc-fqdn> -x -D "<account>@techworks.local" -W -b "DC=techworks,DC=local" "(userPrincipalName=<user>@techworks.local)" userPrincipalName mail` |
| Get a Kerberos ticket (prove an account) | `kinit <account>@TECHWORKS.LOCAL` |
| Test an IMAP sign-in (no `-v`) | `curl --url "imaps://twmail.techworks.local/" --user "<user>@techworks.local"` |
| Show env-file variables, values hidden | `sudo grep -nE 'LDAP_BIND_PASSWORD\|STALWART_RECOVERY' /etc/stalwart/stalwart.env \| sed 's/=.*/=<hidden>/'` |
| Did the running service load a variable | `sudo sh -c 'tr "\0" "\n" < /proc/$(pidof stalwart)/environ' \| grep -c '^<NAME>='` |
| Uncomment one line without an editor | `sudo sed -i 's/^#[[:space:]]*<NAME>=/<NAME>=/' <file>` |
| Send a test mail over SMTPS | `curl --url "smtps://twmail.techworks.local:465" --user "<user>@techworks.local" --mail-from "<user>@techworks.local" --mail-rcpt "<to>@techworks.local" --upload-file <file>.eml` |
| Count messages in a mailbox | `curl --url "imaps://twmail.techworks.local/INBOX" --user "<user>@techworks.local" --request "EXAMINE INBOX"` |
| List log files, newest first | `sudo ls -lt /var/log/stalwart/ \| head -5` |
| Which certificate Cockpit uses | `sudo /usr/libexec/cockpit-certificate-ensure --check` |
| Check a TLS service's certificate | `openssl s_client -connect <host>:<port> </dev/null 2>/dev/null \| grep -E "subject=\|issuer=\|Verify return code"` |
| Certificate expiry date | `sudo openssl x509 -in <file>.crt -noout -enddate` |
| HTTP status code of a local URL | `curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8080/admin` |
| SSH tunnel to the local admin listener | `ssh -L 8080:127.0.0.1:8080 -l <domain-admin>@techworks.local twmail.techworks.local` |
| Reboot | `sudo systemctl reboot` |

## Document history

| Date | Change | By |
| --- | --- | --- |
| 2026-11-25 | First issue: design decisions, Part A (server build and network) | Techworks |
| 2026-11-25 | Added Parts B (SSH, local repository), C (domain join, DNS registration) and D (sign-in and sudo by AD group) | Techworks |
| 2026-11-26 | Added Part E (Stalwart install, wizard, sign-in roadblock, firewall and port tests); scope and mail domain confirmed | Techworks |
| 2026-11-30 | Added Part F progress (F1 to F4: service account, mail attributes, LDAP signing roadblock); "Run on" labels; open items updated | Techworks |
| 2026-12-04 | Added F4a (recovery admin), F5 (LDAPS bind, both DCs), F6 (environment-file secret, AD directory with exact field table, filter roadblock), F7 first test (certificate verified, `AUTHENTICATIONFAILED`, base64 and `/login` roadblocks), F8 plan; failover limit in Design decisions | Techworks |
| 2026-12-04 (late) | F7 second test (`Login denied` after password reset); log-level diagnostic via Telemetry > Tracers; sudo glob roadblock; free-edition limits | Techworks |
| 2026-12-07 | F7 passed: root cause (Authentication Directory never set), restart needed, `/recovery/` and Event Viewer roadblocks; two-settings table; F7 rewritten as the working procedure | Techworks |
| 2026-12-07 | Added F8 (AD admin via recovery admin, recovery retired, `LDAP_BIND_PASSWORD` outage and fix, log rotation fix, Amy-to-Ben mail test). **Part F complete** | Techworks |
| 2026-12-07 | Added Part G (banner, Red Hat message off, Cockpit check, 8080 bound to `127.0.0.1`, reboot test, VM 400 retired, backup job tidied, retention lowered); corrected the `/proc/<pid>/environ` command in F8d and the command reference; setup-listener design decision. **Document complete** | Techworks |
