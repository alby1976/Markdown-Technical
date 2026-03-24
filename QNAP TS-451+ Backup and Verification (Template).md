---
title: QNAP TS-451+ Backup and Verification SOP
tags:
  - qnap
  - backup
  - hbs
  - verification
  - obsidian-template
type: sop
status: active
review_frequency: monthly
device: QNAP TS-451+
os: QTS
---

# QNAP TS-451+ (QTS)

> [!summary]
> This template is for a **QNAP TS-451+ running QTS** using:
> - **Snapshots**
> - **Local HBS versioned backup**
> - **Offsite HBS versioned backup**
> - **Monthly verification and restore testing**

---

# 1. Purpose

Use this template to:
- protect important files from deletion, corruption, ransomware, and hardware failure
- verify that backups are not just present, but actually restorable
- keep a repeatable monthly backup-check process

---

# 2. Backup Strategy Overview

## Protection Layers
- [ ] Snapshots enabled on main storage
- [ ] Local HBS versioned backup configured
- [ ] Offsite HBS versioned backup configured
- [ ] Monthly Content Check scheduled
- [ ] Monthly restore testing routine in place
- [ ] Disk health checks being reviewed

## Recovery Goal
- **Quick rollback:** snapshots
- **Fast restore:** local backup
- **Disaster recovery:** offsite backup
- **Trust but verify:** Content Check + restore testing

---

# 3. System Information

## NAS Details
- **Model:** QNAP TS-451+
- **Operating System:** QTS
- **Firmware Version:** ``
- **HBS Version:** ``
- **Storage Pool / Volume:** ``
- **Primary Shared Folders:**  
  - ``
  - ``
  - ``

## Backup Targets
### Local Backup Destination
- **Type:** `USB drive / second NAS / other`
- **Name:** ``
- **Path / Job Target:** ``

### Offsite Backup Destination
- **Type:** `Cloud / remote NAS`
- **Name:** ``
- **Path / Job Target:** ``

---

# 4. Data Scope

## Critical Data to Back Up
- [ ] Documents
- [ ] Scans
- [ ] Photos
- [ ] Project folders
- [ ] App configs
- [ ] Database exports
- [ ] Persistent app data
- [ ] Other: ``

## Exclude / Do Not Back Up Live
- [ ] Temp folders
- [ ] Cache folders
- [ ] Re-creatable downloads
- [ ] Live container runtime folders
- [ ] Other unstable paths: ``

## Notes
```text
Example:
Do not directly back up live Docker overlay2/runtime data.
Back up exports, configs, database dumps, and persistent mounted volumes instead.
```
