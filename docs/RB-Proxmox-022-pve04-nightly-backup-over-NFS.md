# RB-Proxmox-022: Nightly backup of pve04 to pve02 over NFS

| | |
| --- | --- |
| Author / Owner | Techworks |
| Date | 2026-12-17 |
| Status | Complete: job created, first backup run, restore tested |
| Hosts | `pve04` (source), `pve02` (holds the USB backup disk) |
| Guest protected | VM 601 `TW-FS01` (file server), plus any VM later created on `pve04` |
| Related | RB-Proxmox-019 (backup and retention), RB-Proxmox-020 (Proxmox Backup Server design), SAM-ADM-008 (file server), SAM-ADM-011 (backup and recovery) |

## Summary

`TW-FS01` holds the department shares and had no backup. `pve04` has no separate backup disk, and a backup kept on the same host would be lost with it. One folder on the USB backup disk attached to `pve02` is now shared to `pve04` over NFS, and a nightly job writes there. The backup was restored as a separate VM, started with its network disconnected, checked, and deleted.

```mermaid
flowchart LR
    subgraph pve04
        VM[601 TW-FS01] --> JOB[Backup job 04:00]
    end
    subgraph pve02
        NFS[NFS export, pve04 only] --> USB[(USB disk<br/>/mnt/lab-backup/pve04)]
        OWN[pve02 job 02:00] --> USB2[(/mnt/lab-backup/dump)]
    end
    JOB -->|NFS storage pve02-backup| NFS
```

`/mnt/lab-backup/pve04` and `/mnt/lab-backup/dump` are on the same physical disk.

## Change record

| Field | Detail |
| --- | --- |
| Reason | Single point of loss: the file server and its only copy were on one host |
| Risk | Low. No restart of any host or production VM. Main risk: the restored copy clashing with the live server on the network |
| Mitigation | Export limited to one address; test VM started only after its network link was disconnected |
| Implementation | Steps 1 to 5 |
| Validation | Steps 6 to 8 (first run, restore, data check), and the live shares checked in step 9 |
| Communication | None needed: no user downtime |
| Rollback | Remove the job and the `pve02-backup` storage on `pve04`; on `pve02`, delete `/etc/exports.d/pve04.exports` and run `exportfs -ra`. Existing `pve02` backups are not affected |

## Design decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Target | USB disk on `pve02` | A different host, with 646 GiB free |
| Protocol | NFS | Built into Proxmox as a storage type; simple between two Linux hosts |
| Export scope | One folder, one client address | Other machines cannot mount it |
| `no_root_squash` | On | Lets Proxmox on `pve04` write as root. `pve04` must therefore be treated as a trusted host |
| `mp=/mnt/lab-backup` | On | Exports only while the USB disk is mounted, so backups fail visibly instead of filling the `pve02` system disk |
| Storage content | Backup only | Stops a VM disk being placed on a slow USB disk by accident |
| Selection | All | New VMs are covered automatically. Exclude temporary lab VMs |
| Time | 04:00 | `pve02` starts its own job to the same disk at 02:00 |
| Retention | 3 daily, 1 weekly | Same as the `pve02` job |

## Procedure

| Step | What | Result |
| --- | --- | --- |
| 1 | Check the backup disk | Passed 2026-12-16 |
| 2 | Install the NFS server | Passed 2026-12-16 |
| 3 | Export one folder | Passed after fix (roadblock) 2026-12-16 |
| 4 | Add the storage on `pve04` | Passed 2026-12-17 |
| 5 | Create the job | Passed 2026-12-17 |
| 6 | Run the first backup | Passed 2026-12-17, 6 min 39 s |
| 7 | Restore as VM 699 | Passed 2026-12-17, 76 s |
| 8 | Start it isolated and check the data | Passed 2026-12-17 |
| 9 | Delete the test VM | Passed 2026-12-17 |

### 1. Check the backup disk

**▶ Run on:** `pve02` shell.

```
df -h /mnt/lab-backup
```

**Expected result:** Mounted on `/mnt/lab-backup` (here 916G, 646G available). If it shows `/`, the USB disk is not mounted: stop.

### 2. Install the NFS server

**▶ Run on:** `pve02` shell.

```
apt update
```

```
apt install nfs-kernel-server
```

```
systemctl is-active nfs-server
```

**Expected result:** `active`. Before confirming the install, check that nothing is to be removed.

### 3. Export one folder

**▶ Run on:** `pve04` shell, to find its address.

```
hostname -I
```

**▶ Run on:** `pve02` shell. Replace `<pve04-address>`, angle brackets included. Paste the `echo` as one line, with **no space before the `(`**.

```
mkdir -p /mnt/lab-backup/pve04 /etc/exports.d
```

```
echo '/mnt/lab-backup/pve04 <pve04-address>(rw,sync,no_subtree_check,no_root_squash,mp=/mnt/lab-backup)' > /etc/exports.d/pve04.exports
```

```
exportfs -ra
```

```
exportfs -v
```

**Expected result:** `exportfs -ra` prints nothing. `exportfs -v` shows one entry, for the `pve04` address, with `rw` and `no_root_squash`, and no `<world>`.

> **Roadblock:** a space between the address and the `(`. `exportfs -ra` warned `No host name given ... suggest *(rw,...)`, and `exportfs -v` showed two entries: the `pve04` address read-only, and **`<world>` with read/write and `no_root_squash`**. **Cause:** NFS reads a space as the end of one client and the start of another, so the options applied to every machine. **Fix:** `sed -i 's/ *(/(/' /etc/exports.d/pve04.exports`, then `exportfs -ra`. No backup had been written to the share yet.

> **Roadblock:** after the file was corrected, `exportfs -v` still showed the old entries. **Cause:** editing the file changes nothing until it is reloaded. **Fix:** run `exportfs -ra` after every edit.

### 4. Add the storage on pve04

**▶ Run on:** desktop browser, `pve04` web UI.

```
> Datacenter
> Storage
> Add
> NFS
> ID: pve02-backup
> Server: <pve02-address>
> Export: /mnt/lab-backup/pve04
> Content: Backup only
> Add
```

**Expected result:** `pve02-backup (pve04)` > Summary shows Enabled Yes, Active Yes, Content Backup, Type NFS, 983 GB total. `df -h` shows the same disk as 916G because it counts in binary units.

### 5. Create the job

**▶ Run on:** desktop browser, `pve04` web UI.

```
> Datacenter
> Backup
> Add
> General: Node All, Storage pve02-backup, Schedule 04:00, Selection mode All, Compression ZSTD, Mode Snapshot, Enable ticked
> Retention: Keep all backups unticked, Keep Daily 3, Keep Weekly 1
> Create
```

**Expected result:** one enabled row, `keep-daily=3,keep-weekly=1`, with the next run at 04:00.

### 6. Run the first backup

```
> Datacenter
> Backup
> select the job
> Run now
> Yes
```

**Expected result:** the log shows `include disk` for `scsi1` (Windows) and `scsi2` (data), the guest agent `fs-freeze` and `fs-thaw` commands, and `Backup job finished successfully`. Here 400 GiB was read in 200 s because 93% of it was empty. `snapshots found (not included into backup)` is information, not an error.

### 7. Restore as a separate VM

**▶ Run on:** desktop browser, `pve04` web UI.

```
> pve02-backup (pve04)
> Backups
> select the vzdump-qemu-601 file
> Restore
> Storage: local-lvm
> VM: 699
> Unique: ticked
> Start after restore: unticked
> Name: restore-test
> Restore
```

**Expected result:** `TASK OK`; 699 stopped, 601 still running.

**Why not start it yet:** it has the same name, address and domain identity as the live server.

### 8. Start it isolated and check the data

```
> 699 (restore-test)
> Hardware
> Network Device (net0)
> Edit
> Disconnect: ticked
> OK
```

**Expected result:** the line includes `link_down=1`. Only then start it, open Console and sign in.

**Expected result:** Windows starts with no network; `D:\Shares` holds `Finance`, `GIS` and `Operations`; `D:\Software\Thunderbird` holds the Thunderbird installer.

### 9. Delete the test VM

Delete it before the next 04:00 run, or the job backs it up as well.

```
> 699 (restore-test)
> Stop
> More
> Remove
> type 699
> Purge from job configurations: ticked
> Destroy unreferenced disks owned by guest: ticked
> Remove
```

**▶ Run on:** `TWMGMT`, PowerShell, to confirm the live server still answers.

```
Get-ChildItem \\techworks.local\shares
```

**Expected result:** `Finance`, `GIS`, `Operations`.

## What the test proved, and what it did not

| Proved | Not tested |
| --- | --- |
| The backup file restores | Restoring to a different host |
| Windows starts and accepts a sign-in | Share and NTFS permissions on the copy |
| The data disk and folders are present | Opening individual department files |
| Image restore time: 76 s | Full recovery time with the network, DFS and users |

## Known limits and follow-ups

- [ ] Check the first scheduled run (2026-12-18 04:00), and that the `pve02` 02:00 job finishes before it starts.
- [ ] **Failure alerts do not arrive.** `pve04` sends job mail straight to the internet on port 25 and the connection times out. Use an authenticated relay or the lab mail server.
- [ ] **NVMe PCIe errors on `pve04`**, logged as `severity=Correctable ... RxErr` during and after the backup. Check drive health (SMART) and the slot.
- [ ] DC-01 on `pve` has no backup on separate storage: use the same method with its own folder and export.
- [ ] All `pve02` and `pve04` backups share one USB disk in one building. There is no off-site copy (SAM-ADM-011).
- [ ] NFS traffic is not encrypted, and access depends on the client address. Acceptable on the lab LAN; revisit in SAM-ADM-030.
- [ ] RB-Proxmox-020 (Proxmox Backup Server) remains the long-term design: deduplication, verification and encryption.

## Command reference

| Command | Run on | What it does |
| --- | --- | --- |
| `df -h /mnt/lab-backup` | `pve02` | Free space, and whether the disk is mounted |
| `systemctl is-active nfs-server` | `pve02` | Is the NFS server running |
| `cat /etc/exports.d/pve04.exports` | `pve02` | Show the export rule |
| `exportfs -ra` | `pve02` | Reload the rules after any edit |
| `exportfs -v` | `pve02` | Show what is shared, to whom, with which options |
| `hostname -I` | `pve04` | Show the host's addresses |
| `pvesm status` | `pve04` | Storage state and space (not run in this lab) |
| `vzdump 601 --storage pve02-backup --mode snapshot --compress zstd` | `pve04` | Back up one VM from the shell (not run in this lab) |
| `Get-ChildItem \\techworks.local\shares` | `TWMGMT` | Check the live shares answer |
