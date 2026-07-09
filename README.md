# Kindle Paperwhite Signature Edition (11th Gen) — Jailbreak Guide

> **Device:** Kindle Paperwhite Signature Edition, 11th Generation (2021, PW5SE)
> **Date compiled:** 2026-07-09
> **Sources:** kindlemodding.org, GitHub KindleModding repos, r/kindlejailbreak

---

## ⚠️ Before You Start — Check Your Firmware

On your Kindle: **Settings → Device Options → Device Info**

| Your Firmware | Jailbreak Method | Guide |
|---|---|---|
| **Below 5.18.1** | **WinterBreak** ✅ | This guide |
| **5.18.1 – 5.18.5.x** | **AdBreak** | kindlemodding.org/jailbreaking/AdBreak/ |
| **5.18.6** | **Nosebleed** | kindlemodding.org/jailbreaking/Nosebleed/ |
| **5.19+** | **SpringBreak** | kindlemodding.org/jailbreaking/SpringBreak/ |

**If your firmware is 5.18.1+, STOP — WinterBreak won't work. Use the method above for your version.**

---

## Phase 0: Prerequisites

- [ ] PC (Windows recommended; Mac/Linux need extra care with hidden files)
- [ ] USB cable for Kindle
- [ ] Kindle registered to an Amazon account
- [ ] A saved Wi-Fi network that reaches the internet
- [ ] 7-Zip or WinRAR (to extract `.tar.gz`)
- [ ] Back up any important sideloaded books/notes

**Risks:** Low but real chance of bricking if steps are skipped. Voids warranty. OTA updates can break the jailbreak. Legal in the US under DMCA exemptions but violates Amazon ToS.

---

## Phase 1: Prevent Auto-Updates (CRITICAL — Do This First)

Amazon can silently push firmware updates that kill your jailbreak. You must block this.

### 1.1 Enable Airplane Mode
On your Kindle → **Settings → Airplane Mode → ON**

### 1.2 Delete Any Pending Updates
1. Connect Kindle to PC via USB
2. In the root of Kindle storage, **delete** any files matching:
   - `update*.bin`
   - `update.bin.tmp.partial`

### 1.3 Fill Storage (Leave Only 50–90 MB Free)

**Option A — Automated Script:**
```bash
# Clone the filler tool
git clone https://github.com/iiroak/Kindle-Filler-Disk.git
cd Kindle-Filler-Disk

# macOS/Linux
chmod +x Filler.sh && ./Filler.sh

# Windows (PowerShell)
powershell -ExecutionPolicy Bypass -File .\Filler.ps1
```

**Option B — Manual:**
- Download pre-built filler ZIPs from https://github.com/iiroak/Kindle-Filler-Disk (check `Zips/` folder)
- Extract and copy dummy files to Kindle root until ~50–90 MB remains

### 1.4 Verify
Settings → Device Options → Device Info → available storage should show **≤ 90 MB**

---

## Phase 2: WinterBreak Jailbreak

### 2.1 Download WinterBreak
```
https://github.com/KindleModding/WinterBreak/releases/latest/download/WinterBreak.tar.gz
```

### 2.2 Extract on Your PC (Not on Kindle!)
Use 7-Zip to extract `WinterBreak.tar.gz` → you'll get a folder with files including a hidden `.active_content_sandbox` directory.

### 2.3 Copy to Kindle
1. Kindle should still be connected via USB with **Airplane Mode ON**
2. Copy **ALL** extracted files/folders to the **root** of Kindle storage
3. **macOS/Linux users:** Ensure the hidden `.active_content_sandbox` folder is copied:
   ```bash
   # Verify it's there
   ls -la /Volumes/Kindle/.active_content_sandbox
   ```
4. Replace any existing files if prompted

### 2.4 Reboot
1. **Safely eject** the Kindle from your PC
2. **Reboot** the Kindle (hold power → Restart)

### 2.5 Trigger the Jailbreak
1. Open the **Kindle Store** (shopping cart icon on home screen)
2. When prompted to turn off Airplane Mode → tap **Yes**
3. The device will connect to Wi-Fi and load the store
4. Look for the **WinterBreak** icon (may appear as "Mesquito" or show garbled text)
5. **Tap it**
6. Wait ~30 seconds — you should see: *"Now you are ready to install the hotfix"*

### 2.6 Secure the Device
1. **Immediately turn Airplane Mode back ON**
2. Connect to PC and **delete** any `update.bin.tmp.partial` from root

### Troubleshooting
If you see "Unexpected error" or only the normal store:

**LocalStorage Replacement method:**
1. Connect to PC → delete `.active_content_sandbox` folder
2. Reboot, disable Airplane Mode, connect to Wi-Fi
3. Browse the Kindle Store for a few minutes (view categories, download a free sample)
4. Re-enable Airplane Mode, reconnect to PC
5. Delete `.active_content_sandbox/store/resource/LocalStorage`
6. Re-copy WinterBreak files, delete stray update files
7. Reboot and retry opening the Store

---

## Phase 3: Install the Hotfix (Persist Jailbreak)

The hotfix makes the jailbreak survive reboots and (most) updates.

### 3.1 Download
```
https://github.com/KindleModding/Hotfix/releases/latest
```
Download `Update_hotfix_universal.bin`

### 3.2 Install
1. Connect Kindle to PC
2. Copy `Update_hotfix_universal.bin` to the **root** of Kindle storage
3. Remove any other `.bin` files
4. Safely eject
5. On Kindle: **Settings → Menu (⋮) → Update Your Kindle**
6. Confirm the update — it will process like a firmware update but installs the hotfix
7. A **"Run Hotfix"** booklet should appear in your library → open it and let it run

> **Note:** Re-run the hotfix booklet after any future OTA updates.

---

## Phase 4: Install KUAL + MRPI (App Launcher)

### 4.1 Download MRPI
```
https://fw.notmarek.com/khf/
```
Download the latest `kual-mrinstaller-khf.tar.xz`

### 4.2 Download KUAL/PEKI
```
https://github.com/KindleTweaks/PEKI/releases/latest/download/PEKI.zip
```

### 4.3 Install
1. Connect Kindle to PC
2. Extract `kual-mrinstaller-khf.tar.xz` on your PC
3. Copy the `extensions/` and `mrpackages/` folders to the **root** of Kindle storage
4. Extract `PEKI.zip` → copy `KUAL.sh` and `KUAL.jar` to the **`documents/`** folder on Kindle
5. Safely eject

### 4.4 Verify
- KUAL should appear as an item in your Kindle library → open it
- Alternative: type `;log` in the Kindle search bar → select `mrpi`
- If KUAL shows white/blank screen → restart the device

---

## Phase 5: Disable OTA Updates (Permanent)

Now that KUAL is installed, use the permanent OTA blocker:

1. Download `renameotabin` extension
2. Copy the `renameotabin` folder to `extensions/` on Kindle
3. Open KUAL → find "Rename OTA binaries" → tap **Rename**
4. You can now **delete the filler files** (`fill_disk/` folder) to reclaim storage

---

## Phase 6: Install KOReader — The Ultimate E-ink Reader

Your Kindle is now jailbroken with KUAL installed. KOReader replaces Amazon's
limited reader with an open-source document viewer supporting 30+ formats.

### 6.1 Download the Correct Build

Your firmware (5.17.1.0.3) requires the **`kindlehf`** build (HardFloat,
for FW ≥ 5.16.3).

```
https://github.com/koreader/koreader/releases/latest
```
Download: `koreader-kindlehf-arm-linux-gnueabihf-v20XX.XX.zip`

> ⚠️ Do NOT use `kindle`, `kindlepw2`, or `kindle-legacy` — those are for
> older firmware/hardware.

### 6.2 Extract on Mac (Not on Kindle)
```bash
cd ~/Downloads
unzip koreader-kindlehf-*.zip
# This produces two directories: koreader/ and extensions/koreader/
```

### 6.3 Copy to Kindle
1. Connect Kindle via USB
2. Copy the **`koreader/`** folder to the **root** of Kindle storage
3. Copy the **`extensions/koreader/`** folder into the existing `extensions/` folder
4. Safely eject

### 6.4 Launch
Open **KUAL** → you'll see a new **"KOReader"** dropdown → tap **"Start KOReader"**

### 6.5 Launch Options (via KUAL)

| Option | What it does |
|---|---|
| **Start KOReader** | Normal launch — Amazon framework keeps running |
| **Start KOReader (no framework)** | Kills Amazon UI first — more RAM, no multitask back |
| **Start KOReader (ASAP)** | Faster launch, skips sleep workarounds |

### 6.6 Verify
- KOReader should open to a file manager showing `/mnt/us/` contents
- Navigate to `documents/` — your books should be visible
- Open any book to verify the reader works
- To return to stock Kindle: use KOReader's menu → Quit (or reboot)

### 6.7 Auto-Launch KOReader on Boot (Optional but Recommended)

By default, you must manually open KUAL → Start KOReader after every
reboot. To make KOReader launch automatically:

1. Download **Kindle-KOReader-On-Boot**:
   ```
   https://github.com/meepcat55/Kindle-KOReader-On-Boot
   ```
2. Copy the folder to `extensions/` on Kindle
3. Eject Kindle, open **KUAL** → **KOReader autolaunch** → **Install**
4. Kindle reboots. After ~85 seconds, KOReader launches automatically.

> **To disable:** KUAL → KOReader autolaunch → Remove
> **Emergency:** Plug in USB, rename `koreader/koreader.sh` to disable

### 6.8 Custom Anime Screensavers (via KOReader)

Replace Amazon's stock screensaver with anime pixel art when using KOReader.

**What we used:** 18 Waneella pixel art PNGs from
`github.com/felipe-juan/jailbroken-kindle-stuff` — pre-sized at 1236×1648.

1. Connect Kindle via USB
2. Create folder: `screensavers/` in Kindle root
3. Copy all PNG images into it
4. Clean macOS junk: `find /Volumes/Kindle/screensavers -name '._*' -delete`
5. Safely eject Kindle
6. Open **KOReader** → top menu → ☰ → **Settings** → **Screen** → **Sleep screen**
7. Set **Wallpaper** → **Random image from folder**
8. Browse to `/mnt/us/screensavers/` → long-press to select
9. Disable "Show message on sleep screen" (optional)
10. Press power button to sleep — anime pixel art appears!

> **Note:** Only works while KOReader is the active app. Sleeping from
> the native Kindle UI shows Amazon's default screensaver.

> **Add more images later:** Drop PNGs (1236×1648) into the
> `screensavers/` folder via USB, then restart KOReader.

---

## Key Links

| Resource | URL |
|---|---|
| WinterBreak guide | https://kindlemodding.org/jailbreaking/WinterBreak/ |
| WinterBreak repo | https://github.com/KindleModding/WinterBreak |
| Hotfix releases | https://github.com/KindleModding/Hotfix/releases |
| PEKI/KUAL | https://github.com/KindleTweaks/PEKI |
| MRPI (KHF) | https://fw.notmarek.com/khf/ |
| Disk filler | https://github.com/iiroak/Kindle-Filler-Disk |
| Prevent auto-update | https://kindlemodding.org/jailbreaking/prevent-auto-update/ |
| Disable OTA | https://kindlemodding.org/jailbreaking/post-jailbreak/disable-ota.html |
| KOReader releases | https://github.com/koreader/koreader/releases |
| KOReader source | https://github.com/koreader/koreader |
| KOReader user guide | https://koreader.rocks/user_guide/ |
| KOReader install (kindlemodding) | https://kindlemodding.org/jailbreaking/post-jailbreak/koreader.html |
| Marek's scriptlets | https://scriptlets.notmarek.com/ |
| r/kindlejailbreak | https://reddit.com/r/kindlejailbreak |
| Kindle models list | https://kindlemodding.org/kindle-models.html |
| Screensaver images repo | https://github.com/felipe-juan/jailbroken-kindle-stuff |
| Waneella (artist) | https://waneella.com |
| Kindle image converter | https://crowned.github.io/kindlesaver/ |
| Reader Backdrop (more wallpapers) | https://readerbackdrop.com/ |

## Local Files (gitignored — not in repo)

These were downloaded/extracted during the jailbreak. Re-downloadable from the links above.

| Path | What |
|---|---|
| `WinterBreak.tar.gz` | WinterBreak jailbreak archive (Mesquito WebKit exploit) |
| `winterbreak-staging/` | Extracted WinterBreak — HTML/JS exploit + dialoger |
| `Update_hotfix_universal.bin` | Hotfix installer to persist jailbreak across reboots |
| `PEKI.zip` | KUAL launcher (Kindle Unified Application Launcher) |
| `peki-staging/` | Extracted PEKI — KUAL.jar + KUAL.sh |
| `kual-mrinstaller-khf.tar.xz` | MobileRead Package Installer for hard-float firmware |
| `mrpi-staging/` | Extracted MRPI — extensions/MRInstaller + mrpackages |
| `renameotabin.zip` | OTA blocker — renames system update binaries |
| `renameotabin-staging/` | Extracted renameotabin — KUAL extension with rename.sh/restore.sh |
| `koreader-kindlehf-v2026.03.zip` | KOReader v2026.03 hard-float build (38 MB) |
| `koreader-staging/` | Extracted KOReader — full app (82 MB, ~2195 files) + KUAL extension |
| `kdashboard/` | Cloned kdashboard repo (not used — switched to KOReader) |
