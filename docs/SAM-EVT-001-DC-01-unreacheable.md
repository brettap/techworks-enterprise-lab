# SAM-EVT-001: DC-01 unreachable, VM paused by a full Proxmox root disk

| Field | Value |
| --- | --- |
| Document ID | SAM-EVT-001 |
| Title | DC-01 (VM 120) paused with `io-error` because the `local` storage on `pve` filled up |
| Owner / Author | Techworks |
| Status | **Resolved** (2026-12-14). Follow-up items open |
| Last updated | 2026-12-14 |
| Affects | VM 120 `DC-01` on node `pve`. Domain `techworks.local` stayed up on DC-02 |
| Related | SAM-ADM-008 (same Move Storage / snapshot restriction, roadblock B4) |

**Search keywords:** `incident`, `io-error`, `VM paused`, `yellow warning triangle`, `No space left on device`, `pve-root 100%`, `local full`, `/var/lib/vz`, `qcow2 growth`, `snapshots block Move Storage`, `qm disk move`, `local-lvm`, `unexpected shutdown 6008`, `Kernel-Power 41`, `dcdiag`, `Expected notification link is missing`, `DFSR 2213`, `VBS SVM not present`

## How to read this document

| If you are | Read |
| --- | --- |
| Level 1 / Level 2 technician | Incident record, Part A (how to recognise it), Part C steps and Expected results, Troubleshooting, Command reference |
| Systems administrator / engineer | All of the above, plus the **Why** notes and Part D (dcdiag review) |
| Architect / reviewer | Incident record, Root cause, Lessons, Open items |

Conventions as in SAM-ADM-005 to 008: click paths one click per line starting with `>`; every step has an **Expected result**; **▶ Run on** says which machine and shell each block runs on. Angle brackets mark the part to replace; never type them.

---

## 1. Incident record

| Field | Value |
| --- | --- |
| Ticket | INC-20261214-01. Logged in this doc until GLPI exists (SAM-ADM-010) |
| Summary | DC-01 unreachable on the network while Proxmox showed it as on |
| Priority | P3: one of two DCs down, the domain was still served by DC-02. Lab only |
| Started | About 2026-12-10 19:10. DC-01's event 6008 shows the last time Windows was running normally |
| Found | 2026-12-14 ~13:30 |
| Symptoms | No response from DC-01. In the Proxmox tree, `120 (DC-01)` had a yellow ⚠. Hardware tab: `scsi0` = `local:120/vm-120-disk-0.qcow2`, size 64G |
| First theory | The Windows disk (64 GB) was full, so grow the disk. **Wrong.** Resizing the disk would not have helped (see Root cause) |
| Investigation | `qm status 120 --verbose` → `qmpstatus: io-error`. `pvesm status` → `local` and `local-iso` at 99.98%, 0 available; `local-lvm` 13.33% used (~293 GiB free). `df -h /var/lib/vz` → `/dev/mapper/pve-root` 94G, 100% used. `du` → 91G of it in `/var/lib/vz` (11G of ISOs, the rest VM images) |
| Root cause | DC-01's disk was a **qcow2 file on `local`**, which is a folder on the host's 94 GB root partition. qcow2 files start small and grow as the guest writes. With snapshots kept inside the file, it grew until the root partition was full. QEMU could not write and **paused the VM** (`io-error`). The 525 GiB shown in the Datacenter summary was the total of all storage, mostly `local-lvm`, which `local` cannot use |
| Resolution | Freed space on `local`, stopped VM 120, dealt with the snapshots, moved `scsi0` to `local-lvm`, started the VM (Part C) |
| Resolved | 2026-12-14 ~14:05: DC-01 booted; admin sign-in OK; `dcdiag` passed everything except SystemLog, which only flagged the expected unclean shutdown (Part D) |
| Impact | DC-01 down about 4 days. Authentication, DNS and GPO continued from DC-02. No data loss found |
| Lessons | (1) A VM shown as "on" can be **paused**. Check `qm status --verbose` before changing anything in the guest. (2) `local` (the root partition) is for ISOs and templates, not VM disks; use `local-lvm`. (3) Snapshots in a qcow2 file use space on the host and block Move Storage with Delete source. (4) The Datacenter storage total is the sum of every storage, not the space one VM can use. (5) Two DCs is why this was P3 and not an outage |

## 2. Root cause in one picture

```
pve host, 94 GB root partition (/dev/mapper/pve-root)
└── local storage = /var/lib/vz
    ├── template/iso       11 GB   (Server 2025, Ubuntu, pfSense, virtio ISOs)
    └── images/120         qcow2 for DC-01, grown with snapshots  → partition 100% full
                                                                  → QEMU write fails
                                                                  → VM 120 paused (io-error)

local-lvm (thin pool on its own LV): ~293 GiB free; EFI + TPM for DC-01 were already here
```

---

## Part A: Recognise it

**▶ Run on:** desktop browser, Proxmox web UI.

- Tree: a VM icon with a yellow ⚠ while it is still listed as running.
- VM > Summary: Status `io-error` (or `paused`).

**▶ Run on:** `pve` host shell (web UI > `pve` > Shell, or SSH as root).

```
qm status 120 --verbose | grep -i status
```

**Expected result (when this incident happens):** `qmpstatus: io-error`. `status: running` only means the QEMU process exists. **Why:** QEMU pauses the guest instead of letting it write to a disk it cannot grow, which protects the file system inside the VM.

```
pvesm status
```

```
df -h /var/lib/vz
```

**Expected result (when this incident happens):** `local` at ~100% with 0 available; `/dev/mapper/pve-root` 100% used.

---

## Part B: Decision

| Option | Result |
| --- | --- |
| Resize the VM disk (Disk Action > Resize) | **Rejected.** It only changes the qcow2's maximum size; the host still has nowhere to write it |
| Free space on `local` only | Gets the VM running again but leaves the disk to fill `local` again |
| **Move `scsi0` to `local-lvm`** | **Chosen.** ~293 GiB free there, thin-provisioned, and the EFI and TPM disks are already there |

---

## Part C: Recovery

| Step | What | Date | Result |
| --- | --- | --- | --- |
| C1 | Free space on `local` | 2026-12-14 | Passed |
| C2 | Stop VM 120 | 2026-12-14 | Passed |
| C3 | Snapshots: remove (or keep, see roadblock) | 2026-12-14 | Passed. *Path taken to be confirmed* |
| C4 | Move `scsi0` to `local-lvm` | 2026-12-14 | Passed |
| C5 | Start and verify | 2026-12-14 14:05 | Passed |

### C1. Free space on `local`

**▶ Run on:** `pve` host shell.

```
apt clean
journalctl --vacuum-size=200M
ls -lh /var/lib/vz/template/iso /var/lib/vz/dump
du -xh / --max-depth=3 2>/dev/null | sort -h | tail -15
```

**Why first:** with the root partition at 100%, Proxmox may not be able to write task logs or config, so even a disk move can fail.

Before deleting an ISO that a VM still has attached, detach it:

```
> 120 (DC-01)
> Hardware
> CD/DVD Drive (ide2)
> Edit
> Do not use any media
> OK
```

**Expected result:** a few GB available in `pvesm status` for `local`. **Why detach first:** a VM will not start if an attached ISO file is missing.

### C2. Stop the VM

```
qm stop 120
```

**Expected result:** `qm status 120` → `status: stopped`. A paused VM cannot be shut down from inside Windows, and it was already frozen mid-write, so a hard stop adds little risk.

### C3. Snapshots

```
qm listsnapshot 120
```

> **Roadblock:** Move Storage with **Delete source** is refused while the VM has snapshots. The snapshots are stored inside the qcow2 file, so Proxmox will not delete the file they depend on (same restriction as SAM-ADM-008 B4).

**Recommended: remove them.**

```
qm delsnapshot 120 <snapname>
```

Repeat for each snapshot (or GUI: `120 (DC-01)` > Snapshots > select > Remove > Yes).

**Why:** rolling a domain controller back to a snapshot can cause USN rollback (replication damage) once there is a second DC. For a DC, use backups (SAM-ADM-011), not snapshots. Removing snapshots does not shrink the qcow2 file on the host; the move in C4 is what frees the space.

**Alternative: keep them.** Move without Delete source. The VM runs from `local-lvm`; the old qcow2 stays as `unused0` with the snapshots in it, still using space on `local`, and a rollback would point the VM back at the old disk. This only puts off the cleanup.

### C4. Move the disk

```
> 120 (DC-01)
> Hardware
> Hard Disk (scsi0)
> Disk Action
> Move Storage
> Target Storage: local-lvm
> tick Delete source
> Move disk
```

Same in the shell:

```
qm disk move 120 scsi0 local-lvm --delete 1
```

**Expected result:** Hardware shows `Hard Disk (scsi0)  local-lvm:vm-120-disk-2,iothread=1,size=64G` (the number may differ); no `Unused Disk` lines; `pvesm status` shows `local` well under 100%. The disk is converted from qcow2 to raw on the thin pool; only written blocks use space.

### C5. Start and verify

```
qm start 120
qm status 120 --verbose | grep -i status
```

**Expected result (passed):** `qmpstatus: running`; no ⚠ in the tree; DC-01 answers ping and RDP; admin sign-in works. On first sign-in Windows asks why it shut down unexpectedly: logged as *Other (Unplanned)* (event 1076).

---

## Part D: Post-recovery health check (dcdiag)

**▶ Run on:** DC-01, PowerShell as domain admin.

```
dcdiag
```

Result 2026-12-14 ~14:10: every test passed except **SystemLog**.

| Finding | Meaning | Action |
| --- | --- | --- |
| SystemLog: 6008 *previous shutdown at 7:10:53 PM on 12/10/2026 was unexpected*; 41 Kernel-Power; 1076 shutdown reason | The expected result of the forced stop. 6008 dates when the outage started | None. SystemLog will pass once these are older than 24 hours |
| Replications: *Expected notification link is missing. Source DC-02* | DC-01 was offline 4 days; the change-notification link to DC-02 is rebuilt by the KCC on its next run | `repadmin /replsummary` should show 0 fails. To force a sync: `repadmin /syncall DC-01 /AdeP` |
| DFSREvent: warning or error events after SYSVOL was shared | After an unclean shutdown, DFSR may pause SYSVOL replication and log event **2213** | Check (command below); if 2213 is present, resume replication |
| KccEvent 3051 / 3054 (0x80000BEB / 0x80000BEE) | Audit-mode warnings from the November 2021 AD security hardening (CVE-2021-42291): the directory logs but does not block | None now. Open item to enforce later |
| SystemLog 156 / 42 / 124: VBS disabled; *Hypervisor launch failed; Either SVM not present* | The VM's CPU type `x86-64-v2-AES` does not pass AMD virtualisation (SVM) to the guest, so VBS / Credential Guard cannot start | Not related to the incident. Open item |
| 10016 DCOM *Local Activation permission* | Common harmless Windows noise | None |

**DFSR check:**

```
Get-WinEvent -FilterHashtable @{LogName='DFS Replication'; Id=2213} -MaxEvents 5 -ErrorAction SilentlyContinue
```

**Expected result:** no output (nothing to do). If 2213 events are listed:

```
Get-CimInstance -Namespace root\microsoftdfs -ClassName dfsrVolumeConfig | Invoke-CimMethod -MethodName ResumeReplication
```

Then look for event **2214** (*replication resumed*) in the DFS Replication log.

**Replication check:**

```
repadmin /replsummary
repadmin /showrepl DC-01
```

**Expected result:** 0 fails, last successful replication from DC-02 within minutes.

---

## Open items

- [ ] Confirm which C3 path was taken. If the snapshots were kept, remove the snapshots and the `unused0` disk, then check `local` space.
- [ ] Run the DFSR 2213 check and `repadmin /replsummary`; record the results here.
- [ ] Check the other VMs on `pve` for disks on `local`: `qm config 100 | grep -E 'scsi|virtio|sata|ide'` (pfSense). VM 110 is already on `local-lvm`.
- [ ] Rule: VM disks only on `local-lvm` (or other LVM-thin / ZFS storage). Restrict `local` to ISO, template and backup content: `pve` > Datacenter > Storage > `local` > Edit > Content.
- [ ] Monitor host disk use: alert when `pve-root` passes 80% (Grafana in the lab, or a cron `df` check with a Proxmox notification).
- [ ] Remove ISOs that are no longer needed (Server 2025 and Ubuntu once all builds are done).
- [ ] Backups for DC-01 to a separate storage target (SAM-ADM-011) instead of relying on snapshots.
- [ ] Optional: CPU type `host` for DC-01 (needs nested virtualisation on `pve`) to enable VBS / Credential Guard.
- [ ] Later: move the AD hardening from audit to enforcement (dsHeuristics, CVE-2021-42291) after reviewing events 3051/3054.

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| VM listed as running but unreachable, ⚠ in the tree | Paused with `io-error`: host storage full | `qm status <vmid> --verbose`; free space; move disk to storage with room |
| Datacenter shows plenty of free space but a VM's storage is full | The Datacenter total adds up every storage | `pvesm status` per storage |
| Resizing the disk did not help | The host is full, not the guest | Free host space or move the disk |
| Move Storage with Delete source refused | The VM has snapshots | Remove the snapshots, or move without Delete source and clean up later |
| VM will not start after deleting an ISO | The ISO is still attached to a CD drive | CD/DVD Drive > Edit > Do not use any media |
| A CD drive in Windows shows 0 bytes free | Normal: an ISO is a read-only, full image | None |
| dcdiag SystemLog failed after recovery | 6008 / 41 from the unclean stop | Expected; recheck after 24 hours |
| dcdiag *Expected notification link is missing* | DC was offline; KCC has not rebuilt the link yet | `repadmin /syncall <dc> /AdeP`; recheck |

## Command reference

| Task | Command (machine) |
| --- | --- |
| Real VM state, including paused / io-error | `qm status <vmid> --verbose` (pve shell) |
| Usage of each storage | `pvesm status` (pve shell) |
| Root partition usage | `df -h /var/lib/vz` (pve shell) |
| Largest folders on the root partition | `du -xh / --max-depth=3 2>/dev/null \| sort -h \| tail -15` (pve shell) |
| Clear apt cache / shrink journal | `apt clean`; `journalctl --vacuum-size=200M` (pve shell) |
| Which storage a VM's disks use | `qm config <vmid> \| grep -E 'scsi\|virtio\|sata\|ide'` (pve shell) |
| List / delete snapshots | `qm listsnapshot <vmid>`; `qm delsnapshot <vmid> <name>` (pve shell) |
| Move a disk and delete the source | `qm disk move <vmid> scsi0 local-lvm --delete 1` (pve shell) |
| Stop / start a VM | `qm stop <vmid>`; `qm start <vmid>` (pve shell) |
| DC health | `dcdiag` (DC, PowerShell) |
| Replication summary | `repadmin /replsummary`; `repadmin /showrepl <dc>` (DC) |
| Force replication | `repadmin /syncall <dc> /AdeP` (DC) |
| DFSR paused after dirty shutdown | `Get-WinEvent -FilterHashtable @{LogName='DFS Replication'; Id=2213}` (DC) |
| Resume DFSR | `Get-CimInstance -Namespace root\microsoftdfs -ClassName dfsrVolumeConfig \| Invoke-CimMethod -MethodName ResumeReplication` (DC) |

## Document history

| Date | Change | By |
| --- | --- | --- |
| 2026-12-14 | First issue: INC-20261214-01, investigation, recovery, dcdiag review, open items | Techworks |