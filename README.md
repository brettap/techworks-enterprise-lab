# Techworks Enterprise Lab

A home lab that runs like a small company. Three simulated employees sign in every weekday morning, type, work with files on department shares, open an accounting system, and occasionally try to get into folders they shouldn't. Everything they do is audited, and the problems that come up are investigated and documented the way a support team would.

This repository holds the build documentation, scripts, and sample data for that environment.

> **Status:** active. Windows user simulation, file shares with auditing, desktop accounting, Red Hat Enterprise Linux joined to Active Directory, an internal mail server and an enterprise certificate authority are built and verified. Mail clients and Windows patching (WSUS) are next. See [Roadmap](#roadmap).

---

## What this demonstrates

| Area | What was done | Where |
| --- | --- | --- |
| Active Directory | OU design, users, AGDLP security groups, a dedicated share-admin group | [SAM-ADM-001](docs/SAM-ADM-001-Simulating-winuser-activity.md) |
| Group Policy | Computer vs user scope, item-level targeting, Group Policy Preferences, troubleshooting with `gpresult` and event 4098 | SAM-ADM-001 |
| Security auditing | Advanced Audit Policy, folder SACLs, reading events 4663, 4656 and 5145, saved Event Viewer views | SAM-ADM-001, [SAM-ADM-002](docs/SAM-ADM-002-GnuCash-shared-book-and-file-locks.md) |
| Automation | PowerShell remoting, scheduled tasks, VM power scheduling with `vmrun`, DPAPI-protected secrets | SAM-ADM-001 |
| File services | NTFS vs share permissions, access-based enumeration, drive maps by group, UAC behaviour on servers | SAM-ADM-001 |
| Application support | Deploying desktop accounting software, importing data, diagnosing and clearing stale file locks from evidence | SAM-ADM-002 |
| Linux administration (RHEL) | Minimal and GUI installs, local DVD repository, joining AD with `realm`, sign-in and sudo by AD group, Cockpit, firewalld, systemd | [SAM-ADM-004](docs/SAM-ADM-004-Red-Hat-foundation.md), [SAM-ADM-005](docs/SAM-ADM-005-Email.md) |
| Email | Self-hosted mail server, AD as the user directory over LDAPS, service accounts, IMAP and SMTP over TLS, backups and retention | [SAM-ADM-005](docs/SAM-ADM-005-Email.md) |
| PKI and certificates | Enterprise root CA, auto-enrollment by GPO, LDAPS, trusting the root on Linux, CSRs and `certreq` for Linux servers | [SAM-ADM-006](docs/SAM-ADM-006-Certificate-Services.md) |
| Linux administration Ubuntu | apt signing-key rotation, fingerprint verification | [SAM-016](docs/SAM-016-NO_PUBKEY-error.md) |
| Documentation | A layered runbook standard written for Level 1 technicians through architects | [Documentation standard](#documentation-standard) |

## Lab architecture

| Component | Platform | Role |
| --- | --- | --- |
| `Techworks-DC01`, `DC-02` | Windows Server 2025 on Proxmox | Domain controllers, DNS, file shares, audit log |
| `TW-CL00`, `TW-CL01`, `TW-CL02` | Windows 11 on VMware Workstation | Simulated employee workstations |
| Linux servers | Ubuntu on Proxmox | DevOps tooling |
| `twredhat`, `twmail` | Red Hat Enterprise Linux 10 on Proxmox | RHEL server joined to AD; internal mail server (Stalwart) |
| `TW-CA01` | Windows Server 2025 on Proxmox | Enterprise root certificate authority (AD CS) |
| `TWMGMT` | Windows 11 on a Dell 16 Plus laptop, joined to the domain | Admin workstation: RSAT (AD, Group Policy, certificates), SSH to the Linux servers |
| Network | Netgate (pfSense), UniFi switching and wireless | Firewall, VLANs, segmentation |

<!-- Add diagrams/lab-architecture.png here -->

### A simulated weekday

| Time | What happens |
| --- | --- |
| 8:00 AM | Scheduled task on the VMware host starts the three clients, staggered |
| 8:02 AM | Each client signs in as its employee (Finance, GIS, Operations) and maps its department drive |
| 8:03 AM onward | Each employee types in Notepad, then creates, reads or edits a file on their share. Now and then they try another department's share and are refused |
| All morning | The file server records every access and every refusal |
| 12:00 PM | The clients shut down cleanly |

## Documents

| ID | Title | Type |
| --- | --- | --- |
| [SAM-ADM-001](docs/SAM-ADM-001-Simulating-winuser-activity.md) | Simulating Windows user activity | Build guide |
| [SAM-ADM-002](docs/SAM-ADM-002-GnuCash-shared-book-and-file-locks.md) | GnuCash shared book and file locks | Build guide and support scenario |
| [SAM-ADM-003](docs/SAM-ADM-003-Automated-lab-diagrams.md) | Automated lab diagrams | Build guide |
| [SAM-ADM-004](docs/SAM-ADM-004-Red-Hat-foundation.md) | Red Hat foundation: RHEL 10 build, local repository, domain join, sign-in and sudo by AD group | Build guide |
| [SAM-ADM-005](docs/SAM-ADM-005-Email.md) | Email: Stalwart mail server on RHEL with AD sign-in over LDAPS | Build guide and support scenarios |
| [SAM-ADM-006](docs/SAM-ADM-006-Certificate-Services.md) | Certificate Services: enterprise root CA (AD CS), LDAPS on the DCs, certificates for Linux servers | Build guide |
| [SAM-016](docs/SAM-016-NO_PUBKEY-error.md) | apt NO_PUBKEY after a vendor key rotation | Incident fix |

## Documentation standard

Every document here follows the same structure, so that each reader can stop at the depth they need without the content being simplified:

| Section | Written for |
| --- | --- |
| Purpose and outcome, with a "you know it works when" test | Everyone |
| Numbered steps, one click per line, each with an expected result | Level 1 and Level 2 |
| A "why" for each step, set apart so it can be skipped | Engineers |
| Roadblocks: problems actually hit, with cause, proof and fix | Everyone |
| Verification, rollback and a symptom-based troubleshooting table | Level 1 and Level 2 |
| Automation equivalent, shown after the manual method | Engineers |
| Design notes and open items | Architects and reviewers |

**Naming:** `SAM-<nnn>` for administration plans and incident write-ups, `SAM-ADM-<nnn>` for the Windows administration lab series, `RB-<Platform>-<nnn>` for runbooks.

## Repository layout

```
.
├── README.md
├── docs/                 SAM and SAM-ADM documents
├── runbooks/             RB-<Platform>-<nnn> runbooks
├── scripts/
│   ├── powershell/       Activity script, VM power scripts, deployment snippets
│   └── bash/             Linux maintenance scripts
├── data/                 Sample data (fictional company and customers)
├── diagrams/             Architecture and flow diagrams
└── CHANGELOG.md
```

## Roadmap

- [x] Windows user activity simulation
- [x] Department shares, permissions and auditing
- [x] Desktop accounting application and file-lock support scenario
- [x] Red Hat Enterprise Linux joined to Active Directory
- [x] Internal email server with directory sign-in
- [x] Enterprise certificate authority, LDAPS and server certificates
- [ ] Mailboxes and mail clients for the simulated employees
- [ ] Windows patching with WSUS
- [ ] IP address management with NetBox
- [ ] Ticketing with GLPI, fed by a helpdesk mailbox
- [ ] Monitoring, central logs and alerts
- [ ] Fault-injection engine: a database of support tickets from Level 1 to Level 3, injected on a schedule, each with a verify and rollback script
- [ ] CRM (SuiteCRM) with directory logins
- [ ] Ansible for configuration across Windows and Linux
- [ ] SIEM with Wazuh and Suricata
- [ ] Security baselines and compliance reporting
- [ ] Governance, risk and compliance: policies, risk register, NIST CSF mapping

## How this was built

Built and operated by hand in my own lab. I used Claude (Anthropic) as a mentor throughout: to plan each phase, explain concepts, and help write the scripts and documentation. Every step was carried out and verified in the lab, and the roadblocks in each document are problems I actually ran into and worked through.

## Notes

- This is a lab. Auto logon, file services on a domain controller, and similar shortcuts are documented as such in each document's design notes.
- All company, customer and employee names are fictional.
- No passwords, keys or secrets are stored in this repository.
