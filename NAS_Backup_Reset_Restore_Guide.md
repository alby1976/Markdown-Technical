# 🧾 NAS FULL BACKUP → RESET → RESTORE GUIDE
## (QNAP — Dummies Version)

---

# 🧠 OVERVIEW

You are doing:

1. ✅ Backup ALL data
2. 🔄 Reset NAS
3. 🧱 Rebuild clean storage
4. 📥 Restore data
5. 🔁 Recreate backups

---

# ⚠️ RULES (DO NOT SKIP)

- ❌ Do NOT reset until backup is VERIFIED
- ❌ Do NOT restore before volumes are rebuilt
- ❌ Do NOT trust “backup completed” blindly
- ✅ Always test with small sample first

---

# PHASE 0 - Copying of Setting

## Shared Folders

![[Directory Structure.png]]
## HBS 3  AMC -> HOME

![[HBS AMC Backup.png]]

---

![[HBS AMC Backup - Methods.png]]

---

![[HBS AMC Backup - Policies.png]]

---

![[HBS AMC Backup - File History Settings.png]]
## HBS Setting - Lunch -> AMC

![[HBS Active Sync.png]]

---

![[HBS Active Sync - Scheduler.png]]

---

![[HBS Active Sync - Methods.png]]

---

![[HBS Active Sync - Policies.png]]



## HBS Storage Space

### Remote NAS

![[HBS Remote NAS Storage Spaces.png]]

----

![[HBS Remote NAS Usage.png]]
### SMB Server

![[HBS Remote SMB Server Storage Spaces.png]]

---

![[HBS Remote SMB Usage.png]]

## QuFirewall

![[QuFirewall Settings.png]]


# 🟢 PHASE 1 — BACKUP YOUR NAS

## 🎯 Goal:
Get 100% copy of your data onto:
- Home NAS OR
- External drive

---

## 🧰 METHOD A — HBS3

### Step 1 — Open HBS3
Backup & Restore → Create → Backup Job

### Step 2 — Configure job

**Source:**
- Select: DataVol1 (main volume)

**Destination:**
- Remote NAS (rsync or RTRR)
- OR External USB drive

### Step 3 — Critical settings

Enable:
- ✔ Copy ACL / permissions
- ✔ Include hidden files
- ✔ Use checksum

### Step 4 — Run backup
- Run job
- Wait until COMPLETED

---

## 🧰 METHOD B — FILE COPY (SAFEST)

### Option 1 — File Station
- Copy all folders to destination

### Option 2 — Windows
- Map NAS drive
- Drag & drop everything

---

# 🧪 PHASE 1.5 — VERIFY BACKUP

## Check manually:

- Folder sizes match
- File counts match
- Open random files:
  - PDFs
  - Images
  - Documents

---

## ✅ TEST SAMPLE RESTORE

- Restore ONE folder
- Confirm it opens correctly

👉 If this fails → STOP

---

# 🔵 PHASE 2 — EXPORT SETTINGS

## System settings:
Control Panel → System → Backup/Restore → Export

Save:
- system_settings.bin

---

## Manual capture (IMPORTANT)

Take screenshots of:
- HBS jobs
- QuFirewall rules
- Shared folders

---

# 🔴 PHASE 3 — RESET NAS

Control Panel → System → Reset → Reinitialize NAS

⚠️ This wipes EVERYTHING

---

# 🧱 PHASE 4 — REBUILD STORAGE

## Step 1 — Create Storage Pool
Storage & Snapshots → Create Pool

---

## Step 2 — Create volumes

### Volume 1 — SYSTEM
- Name: System_Vol
- Size: 100–200GB
- Type: Thick
- Encryption: OFF

---

### Volume 2 — IMPORTANT
- Name: Secure_Data
- Encryption: ON

---

### Volume 3 — BULK
- Name: Bulk_Data
- Encryption: OFF

---

# 📁 PHASE 5 — CREATE SHARED FOLDERS

## On Secure_Data:
/Critical  
/Documents  
/Research  

---

## On Bulk_Data:
/Media  
/Downloads  
/Backups  

---

# 📥 PHASE 6 — RESTORE DATA

---

## 🟢 METHOD A — HBS3 RESTORE

### Step 1:
Install HBS3

### Step 2:
Restore → Create Restore Job

### Step 3 — Map folders

| Backup | Restore to |
|--------|-----------|
| Critical | Secure_Data |
| Media | Bulk_Data |
| Backups | Bulk_Data |

---

### Step 4 — Enable:
- ✔ Overwrite existing files (if empty)
- ✔ Restore permissions
- ✔ Include hidden files

---

### Step 5:
Run restore job

---

## 🔵 METHOD B — FILE COPY

### File Station:
- Copy backup → correct volumes

### Windows:
- Map NAS → drag folders back

---

# 🧪 PHASE 6.5 — VERIFY RESTORE

Check:

- File sizes match
- Files open correctly
- No missing folders

👉 If something is wrong → STOP

---

# ⚙️ PHASE 7 — FIX PERMISSIONS

Control Panel → Shared Folders → Edit Permissions

- Reapply users/groups if needed

---

# 🔁 PHASE 8 — REBUILD BACKUPS

## Create HBS job:

**Source:**
- Secure_Data + Bulk_Data

**Destination:**
- Home NAS OR external drive

---

## Schedule:
- Daily incremental
- Weekly full check

---

# 🔐 PHASE 9 — FIREWALL + APPS

## Reinstall:
- HBS3
- Tailscale
- Container Station

---

## Recreate:
- Firewall rules (from screenshots)

---

# 🧠 FINAL CHECKLIST

- [ ] Backup verified
- [ ] Restore verified
- [ ] Volumes structured correctly
- [ ] Apps installed on System_Vol
- [ ] Backup job running
- [ ] Test restore works

---

# 🚀 BONUS

Create file:
NAS_Config.md

Include:
- Folder structure
- Backup setup
- Firewall rules
- Volume layout

---

# 💬 FINAL NOTE

If something feels off:

👉 STOP immediately  
👉 Do NOT keep clicking randomly  

Fix it before proceeding.

---
