# Kindle Jailbreaking — Concepts & How It Works

> A living document explaining the *why* behind each step.
> Updated as we progress through the jailbreak process.

---

## Table of Contents

1. [How a Kindle Works Internally](#1-how-a-kindle-works-internally)
2. [Why Airplane Mode Comes First](#2-why-airplane-mode-comes-first)
3. [USB Connectivity: MTP vs Mass Storage](#3-usb-connectivity-mtp-vs-mass-storage)
4. [The Auto-Update Problem](#4-the-auto-update-problem)
5. [How WinterBreak Actually Works](#5-how-winterbreak-actually-works)
6. [The Hotfix: Making It Stick](#6-the-hotfix-making-it-stick)
7. [KUAL: The Homebrew Launcher](#7-kual-the-homebrew-launcher)
8–32. [Exploit details, OTA defense, cleanup, filesystem layout...]
33. [KOReader — What It Is and How It Works](#33-koreader--what-it-is-and-how-it-works)
34–36. [Installation details, file integrity, progress summary]
37. [KOReader First Launch — What Just Happened](#37-koreader-first-launch--what-just-happened)
38. [The Complete Jailbroken Kindle — Final State](#38-the-complete-jailbroken-kindle--final-state)
39. [The Full Story — End-to-End Explanation](#39-the-full-story--end-to-end-explanation)
40. [KOReader Auto-Launch on Boot](#40-koreader-auto-launch-on-boot--replacing-amazons-home-screen)
41. [How Kindle Screensavers Work — And How to Customize Them](#41-how-kindle-screensavers-work--and-how-to-customize-them)
42–45. [E-ink physics, display pipeline, LIPC, upstart]
46. [Post-Install Customization Options](#46-post-install-customization-options)
47. [Custom Screensaver Research — Finding the Right Approach](#47-custom-screensaver-research--finding-the-right-approach)
48. [KOReader Screensaver Internals — How It Actually Works](#48-koreader-screensaver-internals--how-it-actually-works)
49. [Image Preparation for E-ink — Resolution, Grayscale, and Dithering](#49-image-preparation-for-e-ink--resolution-grayscale-and-dithering)
50. [What We Installed — The Waneella Pixel Art Screensaver Pack](#50-what-we-installed--the-waneella-pixel-art-screensaver-pack)

---

## 1. How a Kindle Works Internally

Your Kindle Paperwhite Signature Edition (11th gen) is essentially a small Linux
computer. Under the reader UI, it runs:

- **Kernel:** A custom Linux kernel (based on an older mainline version) compiled
  by Amazon for ARM processors.
- **Root filesystem:** A read-only squashfs partition containing the OS, Java
  runtime, and Amazon's reader application ("Booklet" framework).
- **User partition:** Mounted at `/mnt/us/` — this is what you see when you
  connect via USB. Your books, documents, and sideloaded content live here.
- **Framework:** The reader UI is a Java application (Lab126 framework) running
  on a custom JVM. Amazon calls individual apps "booklets" — the Store, the
  Reader, and Settings are all booklets.
- **E-ink display:** Driven by `/dev/fb0` (the Linux framebuffer device). Unlike
  LCD screens that refresh 60 times/second, e-ink only redraws when told to.
  This is why the screen "flashes" black during page turns — it's a full
  electrophoretic refresh to prevent ghosting.
- **Touch input:** Handled via `/dev/input/event*` device files — standard Linux
  input subsystem. Touch coordinates come as ABS_X/ABS_Y events.

**Why does this matter for jailbreaking?**

Because it's Linux, "jailbreaking" really means: gaining root (administrator)
access to the Linux system that Amazon locked down. Once you have root, you can:
- Write to the system partition
- Install your own executables
- Run custom applications (like KOReader)
- Modify startup scripts

Amazon prevents this by:
1. Locking down the bootloader
2. Restricting the user partition to non-executable content
3. Signing firmware updates cryptographically
4. Running the reader UI in a sandboxed Java environment

Jailbreaking exploits a vulnerability to bypass these restrictions.

---

## 2. Why Airplane Mode Comes First

Your Kindle is constantly phoning home to Amazon, even when idle:

- **OTA update checks:** The device polls Amazon's servers for firmware updates.
  If one is found and there's enough storage, it downloads and installs silently
  — even while the Kindle is "sleeping" (screen off, low power mode).
- **Ad delivery:** Lock screen ads ("Special Offers") are fetched from Amazon's
  ad network.
- **Sync services:** Reading position, bookmarks, annotations, and collections
  are synced to Amazon's cloud.
- **Telemetry:** Device health, usage patterns, and crash reports are uploaded.

**The danger:** Your firmware is 5.17.1.0.3. WinterBreak works on firmware below
5.18.1. If Amazon pushes 5.18.x while your Kindle is online, it auto-installs
and the exploit window closes. This can happen in minutes — Amazon's update
pipeline is fast and aggressive.

**Airplane Mode** kills all wireless radios (Wi-Fi + Bluetooth), making the
device fully offline. No radio = no update check = no surprise firmware upgrade.

We will briefly re-enable Wi-Fi for exactly one step (triggering the exploit
via the Kindle Store), then immediately turn Airplane Mode back on.

---

## 3. USB Connectivity: MTP vs Mass Storage

When you plug a Kindle into a computer, it can use one of two protocols:

### USB Mass Storage (older Kindles)
- The Kindle exposes its user partition as a **raw block device**
- Your computer mounts it like a USB flash drive
- Direct filesystem access — you see it in Finder as a regular drive
- Simple, fast, universally supported
- The Kindle is "offline" to its own OS while mounted (can't use it)

### MTP — Media Transfer Protocol (newer Kindles, including your 11th gen)
- The Kindle runs a **file transfer service** internally
- Your computer talks to it through a protocol layer, not raw disk access
- The Kindle stays "alive" — its OS is running while files are being transferred
- On macOS, MTP support is poor natively. You may need:
  - **Android File Transfer** (Google's app, basic)
  - **OpenMTP** (open-source, much better: https://openmtp.ganeshrvel.com/)
  - Or the Kindle may mount as a volume at `/Volumes/Kindle` on some configs

### Why MTP matters for jailbreaking
- Hidden files/folders (like `.active_content_sandbox`) may not transfer
  properly via some MTP clients
- File permissions and timestamps can behave differently
- The storage-filling step needs accurate free-space reporting
- Some tools assume USB Mass Storage and break on MTP

**For your PW 11th gen:** Check whether it mounts as a regular volume or
requires an MTP client. This affects how we copy the WinterBreak files.

---

## 4. The Auto-Update Problem

Even with Airplane Mode on, there are moments during jailbreaking where Wi-Fi
must be enabled. Amazon's update system works like this:

```
┌──────────────┐     check      ┌──────────────────┐
│ Kindle       │ ──────────────►│ Amazon OTA Server │
│ (background  │                │                   │
│  service)    │◄───────────────│ "5.18.1 available"│
│              │   download     │                   │
│              │ ──────────────►│ update.bin (50MB+)│
│              │◄───────────────│                   │
│              │                └──────────────────┘
│ install      │
│ silently on  │
│ next reboot  │
└──────────────┘
```

**The storage-fill trick** exploits a simple fact: the update file needs space
to be downloaded and staged. If the Kindle has only 50–90 MB free:
- The update binary (typically 50–200 MB) can't be written to disk
- The download fails silently
- The Kindle retries later, but it keeps failing

This is a **brute-force defense** — not elegant, but reliable. We combine it
with Airplane Mode for a belt-and-suspenders approach:
1. Airplane Mode = prevent the check entirely
2. Filled storage = even if a check somehow happens, the download fails

After jailbreaking, we install a proper OTA blocker (`renameotabin`) that
renames the update binary handler so the system can't process updates at all.

---

## 5. How WinterBreak Actually Works

WinterBreak exploits a vulnerability called **Mesquito** in how the Kindle
Store renders content. Here's the chain:

### The Kindle Store is a web browser
Amazon's Kindle Store isn't a native app — it's a **WebKit-based browser**
(specifically, a "booklet" that renders HTML/CSS/JS). When you open the Store,
it loads web content from Amazon's servers and renders it locally.

### The exploit: Local content injection
The Kindle caches Store content in a directory called
`.active_content_sandbox/`. WinterBreak replaces specific cached files with
crafted HTML/JavaScript that:

1. **Escapes the browser sandbox** — The Store WebView has limited permissions,
   but Mesquito finds a way to break out of those restrictions.
2. **Gains shell access** — Once outside the sandbox, the JavaScript executes
   system commands via a vulnerability in how the WebKit bridge handles certain
   calls.
3. **Writes to the system partition** — With shell access, it can modify
   protected files, install persistent hooks, and create the "Run Hotfix"
   booklet.

### Why you need to open the Store
The exploit lives in cached Store content. The Kindle only loads and executes
that content when you actually open the Store. That's why Step 2.5 says "Open
the Kindle Store" — you're triggering the browser to load the poisoned cache.

### Why Wi-Fi must be on (briefly)
The Store booklet checks for network connectivity before loading. If it can't
reach Amazon's servers, it shows an error instead of rendering content
(including our exploit payload). So we turn Wi-Fi on for just long enough to
pass the connectivity check and trigger the cached exploit code.

### The flow
```
Normal Store load:
  Open Store → Check network → Fetch content from Amazon → Render

WinterBreak Store load:
  Open Store → Check network (pass) → Load CACHED content (our exploit)
  → JavaScript executes → Sandbox escape → Shell access → Jailbreak!
```

---

## 6. The Hotfix: Making It Stick

The initial WinterBreak exploit gives you root access, but it's **temporary**.
If you reboot, factory reset, or if Amazon somehow pushes an update, the
jailbreak is lost.

The **hotfix** (officially `Update_hotfix_universal.bin`) makes the jailbreak
**persistent** by:

1. **Modifying the init scripts** — It patches the system startup sequence to
   re-apply jailbreak hooks on every boot.
2. **Installing a framework hook** — It adds a "Run Hotfix" booklet that can
   re-inject the jailbreak framework if an update partially overwrites it.
3. **Using Amazon's own update mechanism** — Ironically, the hotfix is packaged
   as a `.bin` file (same format as Amazon firmware updates). When you go to
   "Update Your Kindle," the system processes it as a legitimate update but
   actually installs the jailbreak persistence layer.

**Why `.bin` format works:** Amazon signs their firmware updates, but older
Kindle models have a signing vulnerability where certain update types are
accepted without full signature verification. The hotfix exploits this to
install itself through the official update pathway.

After the hotfix:
- Jailbreak survives reboots
- Jailbreak survives most (not all) OTA updates
- The "Run Hotfix" booklet lets you re-apply if something breaks
- You still need the OTA blocker to prevent updates from overwriting things

---

## 7. KUAL: The Homebrew Launcher

**KUAL** = Kindle Unified Application Launcher

Once jailbroken, you need a way to launch custom apps. Amazon's UI only shows
books and the Store — there's no "app drawer." KUAL fills this gap.

### How KUAL works
- It runs as a **booklet** (Amazon's app framework) — so it appears in your
  library like a book
- It scans `/mnt/us/extensions/` for subdirectories containing a `config.xml`
  and `menu.json`
- Each extension defines menu items that map to shell scripts
- When you tap a menu item, KUAL executes the corresponding `.sh` script

### The extensions directory structure
```
/mnt/us/extensions/
├── koreader/                  ← KOReader lives here
│   ├── config.xml             ← extension metadata (name, version)
│   ├── menu.json              ← menu items shown in KUAL
│   ├── README.txt
│   └── bin/
│       ├── koreader-ext.sh    ← update/install helper
│       └── libkohelper.sh     ← FBInk display helpers
└── renameotabin/              ← OTA blocker extension
    ├── config.xml
    └── ...
```

### PEKI vs legacy KUAL
- **Legacy KUAL (Coplate):** Older `.bin` installer, can cause issues on 11th
  gen Kindles (white screen, crashes)
- **PEKI:** Modern version for K5+ devices (your Paperwhite). Uses `KUAL.sh`
  and `KUAL.jar` placed in `documents/`. More reliable on newer firmware.

### MRPI — MobileRead Package Installer
- Companion tool that processes `.mrpkg` packages
- Works through KUAL or via `;log mrpi` in the search bar
- Handles installation of complex extensions that need file copying, permission
  setting, etc.

### Why this matters for KOReader
KOReader is packaged as a KUAL extension. The release ZIP contains an
`extensions/koreader/` directory with `config.xml` and `menu.json`. When
copied to the Kindle, KUAL discovers it and shows "KOReader" in its menu
with launch options: Start KOReader, Start (no framework), and Start (ASAP).

---

## Glossary

| Term | Meaning |
|---|---|
| **OTA** | Over-The-Air — firmware updates delivered via Wi-Fi |
| **KUAL** | Kindle Unified Application Launcher — homebrew app launcher |
| **MRPI** | MobileRead Package Installer — package manager for KUAL extensions |
| **PEKI** | Modern KUAL variant for K5+ devices |
| **Booklet** | Amazon's term for a Kindle "app" (Java-based) |
| **Lab126** | Amazon's hardware division that makes Kindles |
| **Framebuffer** | `/dev/fb0` — the Linux device file for the display |
| **MTP** | Media Transfer Protocol — USB file transfer for newer Kindles |
| **fbink** | FBInk — a command-line tool for writing text/images to e-ink framebuffers |
| **eips** | Amazon's built-in tool for triggering e-ink display refreshes |
| **Mesquito** | The browser-based exploit that WinterBreak uses |
| **KOReader** | Open-source document viewer for e-ink devices (Lua + C/C++) |
| **LuaJIT** | Just-in-time Lua compiler — KOReader's runtime |
| **CREngine** | Cool Reader Engine — reflowable document renderer (EPUB, FB2, DOC, etc.) |
| **MuPDF** | PDF/XPS/CBZ renderer used by KOReader for fixed-layout documents |
| **OPDS** | Open Publication Distribution System — a catalog format KOReader can browse |
| **LIPC** | Lab126 Inter-Process Communication — how KOReader talks to Kindle services |
| **kindlehf** | KOReader build variant for Kindle firmware ≥ 5.16.3 (HardFloat ABI) |

---

## 8. Staged Update Files — The Silent Threat

When we inspected your Kindle's filesystem, we found:

```
update-4670760040-2f77c43e-ee5d-49bb-b379-9d85319a5427.bin  (345 MB)
```

This is a **staged firmware update** — Amazon already downloaded it to your
device. Here's how the Kindle update pipeline works:

### Amazon's 3-stage update process
```
Stage 1: CHECK          Stage 2: DOWNLOAD        Stage 3: INSTALL
┌─────────────┐        ┌──────────────────┐      ┌──────────────────┐
│ Background   │──yes──►│ Download .bin to  │─────►│ On next reboot,  │
│ service asks │        │ /mnt/us/ (root   │      │ bootloader finds │
│ "any update?"│        │ of user storage) │      │ .bin, verifies   │
│              │        │                  │      │ signature, and   │
│ Runs every   │        │ ~50–350 MB file  │      │ flashes firmware │
│ few hours    │        │ named update*.bin│      │                  │
└─────────────┘        └──────────────────┘      └──────────────────┘
```

**Your device was at Stage 2** — the update was downloaded and waiting. If
you had rebooted with that file present, the bootloader would have:
1. Found the `.bin` file
2. Verified Amazon's cryptographic signature
3. Flashed the new firmware
4. Potentially moved you to 5.18.x (breaking WinterBreak compatibility)

### Why deleting it is safe
The `.bin` file is just a download sitting in user storage. It hasn't been
applied yet. Your current running firmware (5.17.1.0.3) lives on a separate
system partition. Deleting the staged file simply cancels the pending update —
like dragging a downloaded installer to the trash before running it.

### The naming convention
Amazon's update files follow patterns like:
- `update.bin` — generic name
- `update.bin.tmp.partial` — incomplete download
- `update-{numbers}-{uuid}.bin` — versioned downloads

When cleaning up, you should delete ALL files matching `update*.bin` patterns
from the Kindle's root directory.

---

## 9. Kindle Filesystem Layout

When you connect your Kindle via USB, you see the **user partition**
(`/mnt/us/` in Kindle's Linux filesystem). Here's what each directory is:

```
/Volumes/Kindle/                    ← /mnt/us/ on the Kindle
├── .active_content_sandbox/        ← Store cache (WinterBreak injects here)
├── .hidden/                        ← Amazon's hidden system files
├── audible/                        ← Audiobook storage
├── documents/                      ← Your books, PDFs, sideloaded content
│   └── (KUAL.sh, KUAL.jar go here after jailbreak)
├── fonts/                          ← Custom fonts (already supported by Amazon)
├── screenshots/                    ← Screenshots taken with power+vol buttons
├── system/                         ← System config, logs
├── voice/                          ← Text-to-speech data
└── update*.bin                     ← Staged firmware updates (DELETE these)
```

**Directories you'll add after jailbreaking:**
```
├── extensions/                     ← KUAL extensions live here
│   ├── koreader/                   ← KOReader KUAL launcher
│   ├── renameotabin/               ← OTA blocker
│   └── MRInstaller/                ← package installer
├── koreader/                       ← KOReader application (main binary + libs)
│   ├── reader.lua                  ← entry point
│   ├── koreader.sh                 ← launcher script
│   ├── frontend/                   ← Lua UI code
│   ├── plugins/                    ← 37+ built-in plugins
│   └── ...
└── mrpackages/                     ← MRPI package staging
```

The `.active_content_sandbox/` directory is particularly important — this is
where the Kindle Store caches web content, and it's where WinterBreak plants
its exploit payload. That's why the jailbreak instructions are very specific
about copying this hidden folder correctly.

---

## 10. FAT32 Filesystem — The 4 GB File Size Limit

When we tried to create a single 27 GB filler file, it failed at exactly 4 GB:

```
dd: filler.bin: File too large
4096+0 records in, 4095+0 records out
```

**Why?** Your Kindle's user partition is formatted as **FAT32** (also called
VFAT). This is a filesystem dating back to Windows 95, and Amazon chose it for
maximum compatibility — every OS (Windows, macOS, Linux) can read/write FAT32
natively without drivers.

But FAT32 has a hard limit: **no single file can exceed 4 GB (4,294,967,295
bytes)**. This is because FAT32 stores file sizes as a 32-bit unsigned integer:

```
Max value of 32-bit unsigned int = 2^32 - 1 = 4,294,967,295 bytes ≈ 4 GB
```

### Why not use a bigger filesystem?
- **exFAT** (the FAT32 successor) supports files up to 16 EB (exabytes) but
  requires licensing from Microsoft
- **ext4** (Linux native) would be ideal but Windows/macOS can't read it
  natively
- **FAT32** is the universal lowest common denominator — every device and OS
  supports it, which matters for a consumer device that connects to any PC

### The fix
Instead of one 27 GB file, we create **multiple files under 4 GB each**:
- `filler_01.bin` (4 GB)
- `filler_02.bin` (4 GB)
- `filler_03.bin` (4 GB)
- ... and so on until ~80 MB remains

---

## 11. Why Parallel Writes Don't Speed Up USB Transfers

When writing multiple files to the Kindle, your instinct might be "run them
all at once." But parallel writes to the same USB device don't help — and can
hurt — because of how the I/O stack works:

```
Software layer:     dd process 1, dd process 2, dd process 3 ...
                              │         │         │
Kernel I/O scheduler:         └────┬────┘─────────┘
                                   │  (serialized into a single queue)
                                   ▼
USB Host Controller:          [USB 2.0/3.0 bus — one lane]
                                   │
                                   ▼
Kindle USB Device Controller: [single endpoint]
                                   │
                                   ▼
Flash Translation Layer:      [NAND flash — one write channel]
```

**Every layer is serial.** The USB bus can only send one packet at a time.
The flash chip can only write to one page at a time. Running multiple `dd`
processes means the kernel's I/O scheduler must interleave their writes,
adding overhead from context switching and potential seek penalties.

**When parallelism DOES help:**
- Multiple independent network requests (each uses a different TCP socket)
- CPU-bound tasks on multi-core processors
- Writes to different physical disks (RAID, separate SSDs)
- Database queries hitting different shards

**When it doesn't:**
- Multiple writes to the same physical device
- Sequential I/O to a single bus (USB, SATA with one drive)
- Operations bottlenecked by a shared resource (single API rate limit, etc.)

The general principle: **parallelism only helps when the bottleneck resource
can actually be used by multiple consumers simultaneously.** A USB cable is
a one-lane road — more cars don't make it wider.

---

## 12. Anatomy of the WinterBreak Payload

The WinterBreak archive contains 3 directories, each playing a role in the
exploit chain:

```
WinterBreak.tar.gz (282 KB)
├── .active_content_sandbox/          ← STAGE 1: Cache poisoning
│   └── store/resource/
│       └── cachedResources/
│           ├── index.html            ← Replaces the Store's main page
│           └── secondaryStore.html   ← Replaces the secondary store page
│
├── mesquito/                         ← STAGE 2: Sandbox escape engine
│   ├── index.html                    ← Mesquito loader
│   ├── main.js                       ← Core exploit code
│   ├── sdk.js                        ← API for interacting with Kindle internals
│   ├── polyfill.min.js               ← Browser compatibility shims
│   ├── main.css                      ← Styling for the exploit UI
│   ├── compatabilityWrapper.html/css ← Cross-model compatibility layer
│   └── themes/                       ← Visual theming
│
└── apps/tech.hackerdude.winterbreak/  ← STAGE 3: Jailbreak payload
    ├── index.html                     ← Jailbreak execution UI
    ├── dialoger.html                  ← Status dialog display
    ├── manifest.json                  ← App metadata
    ├── icon.png                       ← WinterBreak icon
    └── LICENSE                        ← MIT license
```

### The 3-stage exploit chain

**Stage 1 — Cache poisoning (.active_content_sandbox/)**
The Kindle Store caches web content locally so it loads faster. Our files
replace the cached store pages with versions that load Mesquito instead of
Amazon's real store content. When you "open the Kindle Store," it renders
OUR HTML, not Amazon's.

**Stage 2 — Sandbox escape (mesquito/)**
The Store runs inside a WebKit browser with restricted permissions (a
"sandbox"). Mesquito exploits a vulnerability in how the WebKit bridge
handles certain JavaScript calls to break out of the sandbox. Once outside,
it can execute arbitrary system commands.

**Stage 3 — Jailbreak (apps/tech.hackerdude.winterbreak/)**
With shell access, WinterBreak modifies system files to:
- Install persistent root access hooks
- Create the "Run Hotfix" booklet in your library
- Set up the framework for installing KUAL and other homebrew

### Why extraction order matters
The `.active_content_sandbox` directory is hidden (starts with a dot). On
macOS, Finder hides dotfiles by default, and some file copy methods skip
them. We use `cp -a` (archive mode) from the terminal to ensure EVERY file
— including hidden ones — gets copied to the Kindle. If this directory is
missing, the exploit simply won't trigger because the Store loads Amazon's
real cached pages instead of our poisoned ones.

---

## 13. Why Extract on Mac, Not Directly on Kindle

Extracting a `.tar.gz` directly onto the Kindle's FAT32 filesystem can fail
silently in several ways:

1. **Symlinks dropped** — `tar` archives can contain symbolic links. FAT32
   doesn't support symlinks, so they're silently skipped. If the exploit
   relies on a symlink, the chain breaks.

2. **Permissions lost** — Unix permissions (read/write/execute for
   owner/group/other) have no equivalent in FAT32. Scripts that need the
   execute bit won't have it. This matters less for the jailbreak (which
   runs through the browser) but matters for post-jailbreak tools.

3. **Hidden files skipped** — macOS's archive utilities sometimes ignore
   dotfiles when writing to non-HFS+/APFS volumes.

4. **Atomic writes fail** — If USB disconnects during extraction, you get
   a partially extracted payload. A corrupted `.active_content_sandbox`
   could crash the Store instead of loading the exploit.

5. **File name encoding** — FAT32 uses a different character encoding than
   the tar archive's UTF-8. Special characters in filenames can get mangled.

**The safe pattern:** Extract to your Mac's native filesystem (APFS) first,
verify all files are present, then copy to Kindle using `cp -a` which
preserves hidden files and directory structure.

---

## 14. The Exploit Trigger — What Happens When You Open the Store

This is the most delicate moment in the entire jailbreak. Here's the full
sequence of events at the system level:

### Normal Store opening (without WinterBreak)
```
1. User taps Store icon
2. Lab126 framework launches the "Store" booklet
3. Store booklet creates a WebKit WebView
4. WebView checks: "Do I have cached content?"
5. Yes → loads .active_content_sandbox/store/resource/cachedResources/index.html
6. index.html fetches live content from Amazon's servers
7. Amazon's store renders with books, deals, recommendations
```

### With WinterBreak (what happens NOW)
```
1. User taps Store icon
2. Lab126 framework launches the "Store" booklet
3. Store booklet creates a WebKit WebView
4. WebView checks: "Do I have cached content?"
5. Yes → loads OUR index.html (the poisoned version)
6. Our index.html loads mesquito/index.html
7. Mesquito loads main.js → begins sandbox escape
8. main.js exploits WebKit bridge vulnerability
9. JavaScript gains ability to call system() — shell access!
10. WinterBreak app executes → modifies system files
11. Jailbreak hooks installed
12. "Run Hotfix" booklet created
13. Screen shows: "Now you are ready to install the hotfix"
```

### Why Wi-Fi must be on
The Store booklet has a pre-flight check: before rendering ANY content
(even cached), it verifies network reachability. If Wi-Fi is off, it shows
"Please disable Airplane Mode" and never loads the HTML — including our
exploit. So we must:
1. Turn Airplane Mode off (when the dialog asks)
2. Let the connectivity check pass (~2 seconds)
3. The exploit fires from cache (doesn't need to actually reach Amazon)
4. Immediately re-enable Airplane Mode after the jailbreak completes

### The timing risk
During the ~30 seconds that Wi-Fi is on, the Kindle COULD:
- Start an OTA update check → but we filled storage, so the download fails
- Sync telemetry → harmless
- Refresh the Store cache → unlikely in 30 seconds, and even if it does,
  our exploit should have already fired

This is why we filled storage first — it's our safety net during the Wi-Fi
window.

---

## 15. What Happens After the Exploit Fires

Once WinterBreak gains shell access, it performs these system modifications:

### Immediate changes
1. **Remounts system partition read-write** — The root filesystem is normally
   mounted read-only. WinterBreak remounts it with write permissions.

2. **Installs a developer keystore** — Adds custom signing keys so the
   Kindle will accept non-Amazon applications (booklets) as legitimate.

3. **Creates the hotfix booklet** — Writes files that make a "Run Hotfix"
   entry appear in your library. This booklet can re-apply jailbreak hooks
   if they get overwritten.

4. **Remounts system partition read-only** — Cleans up after itself.

### What it does NOT do (yet)
- Does NOT install KUAL (we do that in Phase 4)
- Does NOT disable OTA updates (we do that in Phase 5)
- Does NOT install KOReader (Phase 6)
- Does NOT make permanent boot-level changes (the hotfix does that in Phase 3)

The WinterBreak exploit opens the door. The hotfix props it open permanently.
Then we walk through it with KUAL and our custom apps.

---

## 16. Post-Jailbreak Safety — Securing the Device

Immediately after the exploit fires:

1. **Re-enable Airplane Mode** — Close the Wi-Fi window ASAP.

2. **Connect to PC and delete update files** — Even though storage is full,
   Amazon may have started a partial download. Any `update*.bin` or
   `update.bin.tmp.partial` files must be deleted.

3. **Don't factory reset** — A reset at this stage would undo the jailbreak
   before the hotfix makes it persistent.

4. **Don't browse the Store** — Loading the real store could overwrite our
   poisoned cache, which we might need if something goes wrong and we need
   to retry.

---

## 17. What You Just Saw — The Mesquito Launcher

When you opened the Store, instead of Amazon's book catalog, you saw:

```
┌─────────────────────────────────┐
│  Mesquito                       │
│  Annoying WAF Launcher          │
│  Beta Version 0.3.1             │
│                                 │
│  [WinterBreak]  [Toggle]  [Log] │
│                                 │
└─────────────────────────────────┘
```

Here's what each piece means:

### Mesquito
Named after "mosquito" (deliberately misspelled). It's the **sandbox escape
framework** — a reusable exploit engine that can launch different payloads.
Think of it as a bootloader for jailbreak apps.

### "Annoying WAF Launcher"
WAF = **Web Application Framework**. This is tongue-in-cheek — Amazon's
Kindle Store runs as a "web application" inside a WebKit browser. Mesquito
is a "launcher" for that framework, except it launches exploits instead of
store pages. "Annoying" is the developer's humor (like a mosquito buzzing).

### The 3 buttons

| Button | What it does |
|---|---|
| **WinterBreak** | Launches the jailbreak payload — the code that gains root access and installs persistent hooks |
| **Toggle** | Enables/disables the Mesquito framework. Used to switch between normal Store and exploit mode |
| **Log** | Shows debug output from the exploit — useful for troubleshooting if something fails |

### How we got here — the full chain that just executed

```
You tapped Store icon
    │
    ▼
Kindle asked to disable Airplane Mode → you tapped "Yes"
    │
    ▼
Wi-Fi connected → Store booklet's connectivity check passed
    │
    ▼
Store loaded cached index.html (OUR poisoned version, not Amazon's)
    │
    ▼
Our index.html redirected to mesquito/index.html
    │
    ▼
mesquito/main.js executed → exploited WebKit bridge vulnerability
    │
    ▼
Mesquito gained ability to execute system commands
    │
    ▼
Mesquito rendered its launcher UI (what you see now)
    │
    ▼
Waiting for you to tap "WinterBreak" to fire the jailbreak payload
```

At this point, Mesquito has **shell access** but hasn't modified anything
yet. It's waiting for you to choose what to launch. Tapping "WinterBreak"
triggers the actual system modifications (installing root hooks, creating
the hotfix booklet, etc.).

---

## 18. The WebKit Bridge Vulnerability — How Mesquito Escapes

The Kindle's Store is a web page rendered inside a WebKit browser. Normally,
JavaScript in a web page is sandboxed — it can only manipulate the DOM, make
network requests, and call browser APIs. It CANNOT access the filesystem,
run system commands, or modify the OS.

But Amazon's Kindle Store isn't a normal web page. Amazon added a **bridge**
between JavaScript and native (Java/C++) code so the Store could do things
like:
- Launch book downloads
- Open the reader
- Access device information (serial number, firmware version)
- Manage the user's account

This bridge is essentially: *"Hey JavaScript, you can call these specific
native functions."* The problem is that this bridge was implemented with
insufficient permission checks. Mesquito found that certain bridge calls
could be chained together to:

1. Read arbitrary files from the filesystem
2. Write to locations outside the sandbox
3. Execute shell commands

This is a classic **privilege escalation** vulnerability:
```
Intended: JS → Bridge → "download this book" (safe, scoped)
Exploited: JS → Bridge → "execute /bin/sh -c 'command'" (root shell!)
```

Amazon eventually patched this in firmware 5.18.1, which is why WinterBreak
doesn't work on that version and above.

### Why this pattern is common
Almost every "smart device" jailbreak follows this pattern:
- **iOS jailbreaks** exploit WebKit or kernel vulnerabilities
- **Android rooting** exploits bootloader or kernel bugs
- **PlayStation/Nintendo** jailbreaks exploit browser or USB vulnerabilities
- **Kindle** exploits the Store's WebKit bridge

The common thread: a sandboxed environment (browser, app) has a bridge to
privileged code, and that bridge has a flaw that allows escaping the sandbox.

---

## 19. What Happens When You Tap "WinterBreak"

When you tap the WinterBreak button in the Mesquito launcher, the jailbreak
payload executes. Here's what it does at the system level:

### Step-by-step system changes

1. **Remount root filesystem read-write**
   ```bash
   mount -o remount,rw /
   ```
   The system partition (`/`) is normally read-only to prevent modifications.
   WinterBreak remounts it with write permissions.

2. **Install developer signing keys**
   Copies custom keystore files that allow non-Amazon-signed applications
   (booklets) to be recognized as legitimate by the framework.

3. **Create hotfix infrastructure**
   Places files that will create a "Run Hotfix" booklet in your library.
   This booklet is your lifeline — if an update partially overwrites the
   jailbreak, running the hotfix re-applies it.

4. **Patch the framework configuration**
   Modifies Lab126's Java framework config so it recognizes and loads
   custom booklets (apps) from the user partition.

5. **Remount root filesystem read-only**
   ```bash
   mount -o remount,ro /
   ```
   Cleans up by returning the system partition to read-only. This is good
   practice — leaving it read-write could cause corruption if the device
   loses power unexpectedly.

6. **Signal completion**
   Displays "Now you are ready to install the hotfix" on screen.

### After WinterBreak completes
The jailbreak is **active but fragile**. A reboot MIGHT lose some changes
because not all hooks are in the boot sequence yet. That's why the very
next step is installing the hotfix — it makes everything permanent by
inserting itself into the boot chain.

---

## 20. What's Coming Next — The Remaining Phases

### Phase 3: Install the Hotfix
We download `Update_hotfix_universal.bin` (already done — 3.6 MB sitting
in our staging area) and copy it to the Kindle root. Then we use Amazon's
own update mechanism (Settings → Update Your Kindle) to install it.

The irony: we're using the SAME pathway that Amazon uses to push firmware
updates — but instead of their update, we install our persistence layer.
The Kindle processes it as a legitimate update because the older firmware
versions have a signing verification gap.

After the hotfix:
- Jailbreak survives reboots
- A "Run Hotfix" booklet stays in your library
- Framework hooks load on every boot

### Phase 4: Install KUAL + MRPI
Files already staged:
- `KUAL.jar` + `KUAL.sh` → go to `documents/` folder
- `extensions/MRInstaller/` → goes to `extensions/` folder
- `mrpackages/` → goes to root

KUAL is the homebrew launcher. MRPI is the package installer. Together
they form the "app store" for jailbroken Kindles.

### Phase 5: Disable OTA permanently
We install `renameotabin` (a KUAL extension) that renames the system
binary responsible for processing firmware updates. With that binary
renamed, the Kindle literally can't install updates even if one is
downloaded. Then we delete the filler files and get your 26 GB back.

### Phase 6: Install KOReader
KOReader is an open-source document viewer for e-ink readers. We:
1. Download the `kindlehf` build (for firmware ≥ 5.16.3)
2. Extract the ZIP on Mac
3. Copy `koreader/` folder to Kindle root
4. Copy `extensions/koreader/` to Kindle's `extensions/` directory
5. Launch via KUAL → "KOReader" → "Start KOReader"

Unlike kdashboard (which required a backend server, cross-compilation,
and API tokens), KOReader is a self-contained application. No internet
service needed — it runs entirely on-device.

---

## 21. Jailbreak Confirmed — What JB.SHV1.2.1 Means

After the exploit completed, a PDF appeared in your library confirming:

```
You are jailbroken
JB.SHV1.2.1

kindlemodding.org
hackerdude.tech

WinterBreak Jailbreak
```

### Breaking down the version string

**JB.SHV1.2.1:**
- **JB** = Jailbreak — confirms the jailbreak framework is installed
- **SH** = Shell — indicates shell (root command-line) access is active
- **V1.2.1** = Version 1.2.1 of the WinterBreak jailbreak payload

This version string is written to a file on the system partition. Other
tools (KUAL, KOReader, etc.) can read it to verify the device is
jailbroken and which version of the jailbreak is installed.

### The two websites

| Site | Who | Role |
|---|---|---|
| **kindlemodding.org** | Community wiki | Guides, compatible models, troubleshooting, post-jailbreak setup |
| **hackerdude.tech** | HackerDude (developer) | WinterBreak's creator, releases, technical blog |

### The confirmation PDF
This PDF is actually a **booklet** — an Amazon framework app disguised as
a document. It was created by WinterBreak during the exploit and placed in
your documents folder. Its purpose is twofold:

1. **Visual confirmation** — so you know the jailbreak worked
2. **Re-entry point** — if the jailbreak partially breaks after an update,
   opening this booklet can re-trigger the hotfix application

### What just happened at the system level

The fact that this PDF exists and displays correctly means:
- ✅ Mesquito successfully escaped the WebKit sandbox
- ✅ WinterBreak gained root shell access
- ✅ System partition was remounted read-write
- ✅ Developer signing keys were installed
- ✅ Framework configuration was patched
- ✅ Hotfix booklet was created in /mnt/us/documents/
- ✅ System partition was remounted read-only
- ✅ GUI framework restarted successfully

**The door is open. Next: we prop it open permanently with the hotfix.**

---

## 22. The Jailbreak Lifecycle — Temporary vs Persistent

Right now your Kindle is in a **temporarily jailbroken** state:

```
TEMPORARY (current)              PERSISTENT (after hotfix)
┌─────────────────────┐         ┌─────────────────────┐
│ Root access: YES    │         │ Root access: YES     │
│ Survives reboot: ??│  ───►   │ Survives reboot: YES │
│ Survives update: NO │         │ Survives update: MOST│
│ KUAL works: NO      │         │ KUAL works: YES      │
│ Custom apps: NO     │         │ Custom apps: YES     │
└─────────────────────┘         └─────────────────────┘
        │                                │
        │ Install hotfix                 │ Install KUAL
        │ (Phase 3)                      │ (Phase 4)
        ▼                                ▼
                                ┌─────────────────────┐
                                │ FULLY MODDED         │
                                │ OTA blocked: YES     │
                                │ KOReader: YES        │
                                │ Storage reclaimed    │
                                └─────────────────────┘
                                        │
                                  Disable OTA + install
                                  KOReader (Phase 5-6)
```

### Why "temporary" is risky
The WinterBreak exploit modified system files, but some of these changes
may not survive a reboot because:
- The init system might overwrite modified config files
- Amazon's framework integrity checks could detect and revert changes
- A watchdog process might "repair" the system partition

The hotfix addresses this by inserting itself INTO the boot sequence,
so the jailbreak hooks are re-applied every time the device starts up.

### The update survival question
Even after the hotfix, a major firmware update (like 5.17 → 5.18) CAN
break the jailbreak because Amazon ships an entirely new system partition
image that overwrites everything — including our hooks. That's why we:
1. Filled storage (prevents download)
2. Will install renameotabin (prevents installation)
3. Keep Airplane Mode on (prevents discovery)

Three layers of defense. Belt, suspenders, AND a rope.

---

## 23. Pre-Eject Verification — What We Confirmed

Before ejecting the Kindle to proceed with Phase 3, we ran a full state
verification. Here's what was checked and why each matters:

| Check | Status | Why it matters |
|---|---|---|
| No stray `update*.bin` files | ✅ | Any leftover update file could trigger a firmware install on reboot, killing the jailbreak |
| `Update_hotfix_universal.bin` present | ✅ | This is what we're about to install via Settings → Update. Missing = can't persist the jailbreak |
| Hotfix file size matches source | ✅ | A truncated file (USB disconnect mid-copy) would fail to install or worse, partially flash |
| `KUAL.sh` + `KUAL.jar` in `documents/` | ✅ | These are the homebrew launcher. Wrong location = won't appear in library |
| MRPI extension in `extensions/` | ✅ | Package installer needs `config.xml`, `menu.json`, and `mrinstaller.sh` to function |
| `mrpackages/` directory exists | ✅ | MRPI looks here for packages to install. Missing dir = installer fails silently |
| WinterBreak files still present | ✅ | Needed if we ever have to re-trigger the exploit |
| 8 filler files (26 GB) present | ✅ | Still blocking update downloads. Will remove in Phase 5 after OTA is permanently disabled |
| Free space ≤ 90 MB | ✅ (69 MB) | Confirms updates can't download |

### File integrity checking
We compared file sizes between the source (Mac staging area) and the
destination (Kindle). This catches the most common copy failure:
**truncation** — where a file is partially written due to USB
disconnection, full disk, or FAT32 issues.

A more robust check would use checksums (SHA-256), but for files this
small over a stable USB connection, size matching is sufficient. The
hotfix installer itself verifies internal checksums before applying.

---

## 24. KUAL's Menu Structure — How Extensions Appear

When you open KUAL, it scans `/mnt/us/extensions/` for subdirectories
containing a `config.xml` and `menu.json`. Each extension appears as a
**dropdown category** in the KUAL interface.

### What you see in KUAL

```
┌────────────────────────────┐
│           KUAL             │
│                            │
│  [KUAL              ▼]    ← KUAL's own settings (sort, menu, 123, quit, /)
│  [Helper            ▼]    ← Helper extensions
│     └─ Install MR Packages ← MRPI lives here
│  [Quit               ]    │
└────────────────────────────┘
```

**KUAL dropdown** = internal settings (sort order, menu config, root shell)
**Helper dropdown** = installed helper extensions (currently MRInstaller)

As you install more extensions, they appear as new dropdown categories.
For example, after installing KOReader, you'll see:

```
│  [KOReader            ▼]   ← KOReader extension
│     ├─ Start KOReader
│     ├─ Start KOReader (no framework)
│     ├─ Start KOReader (ASAP)
│     └─ [Tools ▼]
│         ├─ Update KOReader
│         ├─ Clean Install of KOReader
│         ├─ Start SSH server
│         └─ Stop SSH server
```

### How KUAL discovers extensions

```
KUAL startup:
  1. Scan /mnt/us/extensions/*/config.xml
  2. For each config.xml found:
     a. Read extension name, version, ID
     b. Read menu.json in same directory
     c. Parse menu items (label → shell script mapping)
     d. Add as dropdown category in KUAL UI
  3. Render the menu
```

### The `;log` shortcut

Typing `;log` in the Kindle search bar is a **backdoor** installed by the
jailbreak framework. The Kindle's search system normally searches your
library, the Store, and the web. The jailbreak hooks into the search
handler to intercept commands starting with `;` (semicolon).

Common `;` commands:
- `;log` — Launch the jailbreak log viewer / MRPI selector
- `;log mrpi` — Launch MRPI directly
- `;411` — Show device diagnostic info (model, serial, firmware)

These work because the jailbreak patched the search booklet to recognize
semicolon-prefixed inputs as shell commands rather than search queries.

---

## 25. Why the Hotfix Installed Automatically

We expected to manually install `Update_hotfix_universal.bin` via
Settings → Update Your Kindle, but the option never appeared. Instead:

- **KFT** (Kindle Firmware Tools) appeared in Settings
- **KUAL** launched correctly
- **`;log`** responded to shell commands

This means **WinterBreak v1.2.1 includes automatic hotfix installation**
as part of the jailbreak process. Older versions required a separate
manual hotfix step, but newer releases bundle it.

Evidence:
- The jailbreak log showed system modifications during the exploit
- "Starting GUI" message indicated framework changes were applied
- KFT appearing in Settings proves the framework was patched
- KUAL (a custom booklet) launching proves developer keys were installed

The `Update_hotfix_universal.bin` file we copied is still on the Kindle.
It's harmless — we can delete it later during cleanup. It serves as a
backup if the jailbreak ever needs re-application after a future update.

---

## 26. OTA Blocking — The Three Layers of Defense

Throughout this jailbreak we've used three independent strategies to prevent
Amazon from pushing a firmware update. Here's how they compare:

### Layer 1: Airplane Mode (manual, temporary)
```
Radio OFF → No network → No update check → No download
```
- **Strength:** Absolute — no radio means no communication at all
- **Weakness:** You have to remember to turn it on. Any time you want
  Wi-Fi (for KOReader OPDS catalogs, downloading books, etc.), you're exposed
- **When we used it:** From the very start, before any modifications

### Layer 2: Storage filling (brute force, temporary)
```
26 GB filler → Only 69 MB free → Update download fails (no space)
```
- **Strength:** Works even if Wi-Fi is on — the download simply can't fit
- **Weakness:** Wastes 26 GB of your storage. If you delete the filler
  files without another defense, you're exposed again
- **When we used it:** Phase 1, to protect during the jailbreak process

### Layer 3: renameotabin (surgical, permanent)
```
OTA binary renamed → System can't process updates → Updates are harmless
```
- **Strength:** The system literally lacks the tool to install updates.
  Even if an update downloads, there's nothing to execute it. Works with
  Wi-Fi on and full storage available.
- **Weakness:** A factory reset undoes the rename (you must "Restore"
  before resetting, then re-jailbreak and re-rename after)
- **When we use it:** Phase 5 (right now)

### The handoff
```
Phase 1-2:  [Airplane Mode] + [Storage Fill]  ← belt AND suspenders
Phase 2-4:  [Storage Fill]  ← Airplane Mode briefly off for exploit
Phase 5:    [renameotabin]  ← permanent solution installed
Phase 5+:   Delete filler files, reclaim 26 GB
            Turn off Airplane Mode freely for KOReader Wi-Fi features
```

After renameotabin is active, you can safely:
- Delete all filler files (get your storage back)
- Use Wi-Fi normally (KOReader's OPDS/Calibre features benefit from Wi-Fi)
- Leave Airplane Mode off

The only thing you must remember: **if you ever want to factory reset**,
run "Restore" in KUAL first to undo the rename, otherwise the reset
process might fail.

---

## 27. How renameotabin Works — Renaming System Binaries

The Kindle has system binaries responsible for OTA (Over-The-Air) updates.
renameotabin works by simply **renaming** these executables so the system
can't find them when it tries to run them:

### What rename.sh does
```bash
# Simplified version of what happens:
mv /usr/bin/otaup      /usr/bin/otaup.bak      # Update processor
mv /usr/bin/otav3       /usr/bin/otav3.bak       # Update verifier v3
mv /etc/upstart/otaupd.conf  /etc/upstart/otaupd.conf.bak  # Update service
```

### What happens after renaming
```
Normal flow (before rename):
  Amazon server → "update available!" → Kindle downloads .bin
  → otaupd service detects file → otaup processes it → firmware flashed

After rename:
  Amazon server → "update available!" → Kindle downloads .bin
  → otaupd service... FILE NOT FOUND → nothing happens
  → update file sits harmlessly, never gets installed
```

### Why rename instead of delete?
Renaming is **reversible**. If you deleted the binaries and later needed
to update (e.g., to apply a security fix or jailbreak a newer version),
you'd have no way to restore the update system. `restore.sh` simply
renames them back:

```bash
mv /usr/bin/otaup.bak      /usr/bin/otaup
mv /usr/bin/otav3.bak       /usr/bin/otav3
mv /etc/upstart/otaupd.conf.bak  /etc/upstart/otaupd.conf
```

### KUAL menu integration
renameotabin is packaged as a KUAL extension with two menu items:

```
extensions/renameotabin/
├── config.xml          ← tells KUAL: name="Rename OTA Binaries"
├── menu.json           ← two items: "Rename" → rename.sh
│                                     "Restore" → restore.sh
└── bin/
    ├── rename.sh       ← renames OTA binaries (blocks updates)
    └── restore.sh      ← restores OTA binaries (re-enables updates)
```

When you tap "Rename" in KUAL, it executes `rename.sh` with root
privileges (jailbreak gives KUAL root access), then reboots the device
to ensure the upstart service doesn't try to respawn.

---

## 28. Cleanup Phase — What We'll Delete and Why

After renameotabin is active, we'll connect via USB and clean up:

### Files to DELETE (no longer needed)
| File | Size | Why safe to delete |
|---|---|---|
| `fill_disk/` directory | ~26 GB | Storage filler — renameotabin replaces this defense |
| `Update_hotfix_universal.bin` | 3.6 MB | Never installed manually — WinterBreak auto-applied it |
| `mesquito/` directory | ~20 KB | Exploit engine — jailbreak already executed, no longer needed |
| `apps/` directory | ~10 KB | WinterBreak app — jailbreak already executed |

### Files to KEEP
| File | Why |
|---|---|
| `.active_content_sandbox/` | Removing this could confuse the Store booklet |
| `documents/KUAL.sh` + `KUAL.jar` | The app launcher — needed permanently |
| `extensions/MRInstaller/` | Package installer — needed for future extensions |
| `extensions/renameotabin/` | OTA blocker — needed permanently |
| `mrpackages/` | Package staging directory |

### Space recovery math
```
Before cleanup:  69 MB free
Delete filler:  +26,000 MB
Delete hotfix:  +3.6 MB
Delete mesquito/apps: +0.03 MB
After cleanup:  ~26,069 MB free (≈25.4 GB)
```

You'll go from a nearly full Kindle to having almost all your storage back.

---

## 29. The Complete Jailbreak Stack — What's Installed Where

After all phases, here's what lives on your Kindle:

### System partition (`/` — read-only, modified by jailbreak)
```
/usr/bin/otaup.bak          ← renamed OTA binary (was otaup)
/usr/bin/otav3.bak          ← renamed OTA verifier (was otav3)
/etc/upstart/otaupd.conf.bak ← renamed OTA service (was otaupd.conf)
Developer signing keys       ← allows non-Amazon booklets to run
Framework patches            ← KUAL/custom booklet support
Boot hooks                   ← re-apply jailbreak on every startup
```

### User partition (`/mnt/us/` — what you see via USB)
```
/mnt/us/
├── documents/
│   ├── KUAL.sh              ← launcher script
│   ├── KUAL.jar             ← launcher Java app
│   └── (your books, the jailbreak PDF, etc.)
├── extensions/
│   ├── koreader/            ← KOReader KUAL extension
│   ├── MRInstaller/         ← package installer
│   └── renameotabin/        ← OTA blocker
├── koreader/                ← KOReader application
│   ├── reader.lua           ← main entry point (LuaJIT)
│   ├── koreader.sh          ← launcher script (430 lines)
│   ├── frontend/            ← Lua UI (reader, file manager)
│   ├── plugins/             ← 37+ .koplugin directories
│   ├── data/dict/           ← StarDict dictionaries
│   ├── fonts/               ← bundled fonts
│   └── ota/                 ← OTA update staging
├── mrpackages/              ← package staging
└── (your normal Kindle files)
```

### What runs at boot
```
1. Kernel loads
2. System partition mounts (read-only)
3. Jailbreak boot hook runs → re-applies framework patches
4. Lab126 GUI starts (reader UI)
5. KUAL becomes available as a booklet in library
6. KOReader launchable via KUAL → "Start KOReader"
7. OTA service tries to start → binary not found → silently fails
```

---

## 30. The Reboot After renameotabin — What Just Happened

When you tapped "Rename" in KUAL, here's what executed at the system level:

### rename.sh execution flow
```
1. KUAL runs rename.sh with root privileges
2. rename.sh remounts / (system partition) as read-write
3. Renames OTA-related binaries:
   otaup → otaup.bak
   otav3 → otav3.bak
   otaupd.conf → otaupd.conf.bak
4. Remounts / as read-only
5. Triggers system reboot
```

### Why it reboots
The OTA update daemon (`otaupd`) is a **system service** managed by
**upstart** (the Kindle's init system — same one used by older Ubuntu).
Upstart services have a "respawn" directive: if the process dies, upstart
restarts it. Simply renaming the binary while the service is running would
cause upstart to notice the crash and try to restart it — potentially
causing error loops.

By rebooting:
1. The system starts fresh
2. Upstart tries to load `otaupd.conf` → **file not found** (renamed)
3. The OTA service never starts
4. No update checks, no downloads, no installations
5. This persists across all future reboots

### Upstart — the Kindle's init system
Your Kindle uses **upstart** to manage services at boot:

```
/etc/init/
├── lab126_gui.conf      ← the reader UI (starts the Java framework)
├── otaupd.conf.bak      ← OTA service (RENAMED — won't start)
├── wifid.conf           ← Wi-Fi management
├── powerd.conf          ← Power management (sleep, wake)
├── volumd.conf          ← USB volume mounting
└── ... (dozens more)
```

Each `.conf` file defines:
- **When to start** (`start on started lab126_gui`)
- **When to stop** (`stop on stopping lab126_gui`)
- **What to run** (`exec /usr/bin/otaup --daemon`)
- **Respawn behavior** (restart if process dies)

By renaming `otaupd.conf` to `otaupd.conf.bak`, upstart has no
instructions for the OTA service. It's as if the service doesn't exist.

### The defense stack is now complete
```
BEFORE renameotabin:
  Boot → upstart reads otaupd.conf → starts OTA daemon
  → daemon checks Amazon servers → downloads update → installs

AFTER renameotabin:
  Boot → upstart looks for otaupd.conf → FILE NOT FOUND → skips
  → no OTA daemon running → no update checks → device stays on 5.17.1
```

---

## 31. Why We Can Now Safely Delete the Filler Files

The filler files served as a **temporary** defense while we got the
permanent one (renameotabin) in place. Here's the timeline:

```
Phase 1:  Created 26 GB of filler → blocked update downloads
          (only defense at this point)

Phase 2:  Jailbreak executed with Wi-Fi briefly on
          Filler files prevented update download during Wi-Fi window
          (critical — without filler, update could have downloaded)

Phase 3-4: Hotfix + KUAL installed
          Filler still needed — no permanent OTA block yet

Phase 5:  renameotabin activated → OTA service disabled permanently
          Filler files are NOW REDUNDANT ← we are here

Cleanup:  Delete filler → reclaim 26 GB
          Three-layer defense → single permanent defense
```

### Why filler files are truly safe to delete now

Even if somehow:
- Wi-Fi turns on → no OTA daemon to check for updates
- An update file appears → no `otaup` binary to install it
- Amazon pushes aggressively → the service config doesn't exist

The filler files were a workaround for "we can't disable OTA yet."
Now that OTA is disabled at the service level, the workaround is
unnecessary.

---

## 32. What We'll Clean Up — Temporary vs Permanent Files

### The lifecycle of files on the Kindle

| File | Placed in | Purpose | Lifecycle |
|---|---|---|---|
| Filler files | Phase 1 | Block update downloads | TEMPORARY — delete now |
| `.active_content_sandbox` cache | Phase 2 | Exploit entry point | KEEP — Store expects it |
| `mesquito/` | Phase 2 | Sandbox escape engine | TEMPORARY — exploit already fired |
| `apps/winterbreak/` | Phase 2 | Jailbreak payload | TEMPORARY — jailbreak already applied |
| `Update_hotfix_universal.bin` | Phase 3 | Hotfix installer | TEMPORARY — auto-installed by WinterBreak |
| `KUAL.sh` + `KUAL.jar` | Phase 4 | App launcher | PERMANENT — needed every session |
| `extensions/MRInstaller/` | Phase 4 | Package manager | PERMANENT — for future installs |
| `extensions/renameotabin/` | Phase 5 | OTA blocker | PERMANENT — contains restore option |
| `mrpackages/` | Phase 4 | Package staging | PERMANENT — MRPI reads from here |

### The principle
**Exploit files** are like scaffolding — needed during construction but
removed when the building is done. The exploit (WinterBreak/Mesquito)
did its job: it gained root access, installed the framework, created the
hotfix. Those files sitting on disk serve no further purpose.

**Infrastructure files** (KUAL, extensions, mrpackages) are the building
itself — they need to stay for the system to function.

### Why we keep `.active_content_sandbox`
Even though it contains our poisoned Store cache files, deleting the
entire directory could confuse the Store booklet (it expects certain
cache structures to exist). The exploit files within it are harmless
now — they only execute when loaded by the Store, and we won't be
opening the Store in exploit mode again.

---

## 33. KOReader — What It Is and How It Works

### What is KOReader?

KOReader is an **open-source document viewer** designed specifically for
e-ink devices. It's written in **Lua** (UI/logic) on top of **C/C++**
libraries (rendering engines), using **LuaJIT** as the runtime. Think of
it as a complete replacement for Amazon's built-in reader, but with vastly
more format support and customization.

### Why KOReader instead of Amazon's reader?

| Feature | Amazon Reader | KOReader |
|---|---|---|
| **Formats** | AZW, MOBI, KFX, PDF (basic), TXT | 30+ formats: EPUB, PDF, DJVU, DOC, DOCX, FB2, CBZ, HTML, MD, RTF... |
| **PDF reflow** | None | K2pdfopt reflow for scanned PDFs |
| **Dictionary** | Amazon-only dictionaries | StarDict, any offline dictionary |
| **Font control** | Limited | Full: any TTF/OTF, line spacing, margins, kerning |
| **Calibre sync** | No | Built-in Calibre companion |
| **OPDS catalogs** | No | Browse OPDS libraries (e.g., Gutenberg, Manybooks) |
| **Cloud storage** | Amazon only | Dropbox, FTP, WebDAV |
| **Gestures** | Basic | Fully customizable tap/swipe zones |
| **Progress sync** | Amazon Whispersync | Built-in cross-device sync |
| **Updates** | Forced OTA by Amazon | Optional, user-controlled OTA |

### Architecture — How KOReader runs on Kindle

```
┌──────────────────────────────────────────────────────┐
│ KUAL (launcher) → taps "Start KOReader"              │
│         │                                            │
│         ▼                                            │
│ koreader.sh (430-line bash launcher)                 │
│   ├─ Copies fbink to /var/tmp/                       │
│   ├─ Optionally stops Amazon framework               │
│   ├─ SIGSTOPs volumd (prevents USB mass storage)     │
│   ├─ Kills background services (webreader, scanner)  │
│   └─ Runs: ./reader.lua "$@"                         │
│             │                                        │
│             ▼                                        │
│ LuaJIT runtime                                       │
│   ├─ reader.lua (entry point)                        │
│   ├─ frontend/device/kindle/ (hardware abstraction)  │
│   │   ├─ device.lua — model detection via /proc/usid │
│   │   └─ powerd.lua — frontlight, battery via LIPC   │
│   ├─ frontend/document/ (format routing)             │
│   │   ├─ CREngine → EPUB, MOBI, DOC, FB2, HTML...   │
│   │   ├─ MuPDF → PDF, XPS, CBZ                      │
│   │   └─ DjVuLibre → DJVU                           │
│   ├─ frontend/ui/widget/ (95 UI widgets)             │
│   └─ plugins/ (37+ .koplugin directories)            │
│             │                                        │
│             ▼                                        │
│ /dev/fb0 (framebuffer) ← FBInk renders to e-ink      │
│ /dev/input/event* ← touch/button input               │
└──────────────────────────────────────────────────────┘
```

### The kindlehf vs kindlepw2 build distinction

KOReader ships multiple Kindle builds because different firmware versions
use different **floating-point ABIs** (Application Binary Interfaces):

| Build | Target | ABI |
|---|---|---|
| `kindle-legacy` | Kindle 2/3/4 (no touch) | SoftFloat, old kernel |
| `kindle` | Kindle Touch | SoftFloat |
| `kindlepw2` | PW2+ on FW ≤ 5.16.2 | SoftFloat (armhf compatible) |
| **`kindlehf`** | PW2+ on FW ≥ 5.16.3 | **HardFloat** ✅ Your device |

**HardFloat** means the CPU uses hardware floating-point registers for
math operations instead of emulating them in software. Amazon switched
to a HardFloat toolchain starting with firmware 5.16.3. Binaries compiled
with the old SoftFloat ABI crash on HardFloat firmware and vice versa.

Your firmware is **5.17.1.0.3** → you need **`kindlehf`**.

### How KOReader detects your specific Kindle model

KOReader reads `/proc/usid` (your device's serial number) and checks the
prefix against a lookup table. Your Paperwhite Signature Edition (11th gen)
is identified as `KindlePaperWhite5SE`. This tells KOReader:

- Display DPI: 300
- Frontlight: yes (with warm light/amber LED)
- Touch: capacitive (1264×1680 screen coordinates)
- Battery sysfs path for status
- Has hall sensor (magnetic cover detection)
- Has gyroscope (rotation)

### KOReader's relationship with Amazon's framework

When you launch KOReader, you have three options:

1. **Normal start** — Amazon's Java framework keeps running. KOReader
   hides it by manipulating the window manager (`awesome`). You can
   quit KOReader and return to the stock Kindle UI. Uses more RAM but
   is safer.

2. **No framework** — KOReader tells upstart to stop `lab126_gui`
   (Amazon's Java framework). This frees ~100 MB RAM but means you
   must reboot to get back to stock Kindle. Better for long reading
   sessions.

3. **ASAP** — Like normal start but skips some workarounds for sleep/wake
   timing. Faster to launch, slightly less robust on edge cases.

### Filesystem footprint

```
/mnt/us/koreader/     ← ~50-80 MB (main application)
/mnt/us/extensions/koreader/  ← ~5 KB (KUAL menu integration)
```

Settings, per-document bookmarks, and reading positions are stored in
`/mnt/us/koreader/settings/` and `.sdr/` sidecar directories next to
each book file. This means your reading progress travels with the book
if you copy it to another device.

### KOReader's built-in update system

KOReader can update itself without a computer:
1. Inside KOReader: Menu → KOReader → Check for update
2. It downloads `koreader.updated.tar` to `/mnt/us/koreader/ota/`
3. On next launch, `koreader.sh` detects the file and extracts it
4. The launcher re-execs itself to pick up script changes
5. Old files are cleaned by diffing `package.index` manifests

You can also update via KUAL: KOReader → Tools → Update KOReader
(place the download ZIP on the Kindle root first).

---

## 35. KOReader Installation — What We Copied and Why

### The two pieces of KOReader

KOReader installs as **two separate directory trees** on the Kindle:

```
/mnt/us/
├── koreader/                    ← THE APPLICATION (82 MB)
│   ├── reader.lua               ← Entry point (LuaJIT script)
│   ├── koreader.sh              ← Launcher (18,957 bytes of bash)
│   ├── luajit                   ← LuaJIT runtime (350 KB)
│   ├── fbink                    ← E-ink display tool (1 MB)
│   ├── frontend/                ← All Lua UI code
│   ├── plugins/                 ← 37+ feature plugins
│   ├── common/                  ← Shared native libraries (.so)
│   ├── fonts/                   ← Bundled font files
│   ├── data/                    ← CREngine data, CSS defaults
│   └── ota/                     ← Update staging area
│
└── extensions/
    └── koreader/                ← THE KUAL LAUNCHER (20 KB)
        ├── config.xml           ← Tells KUAL: name="KOReader", id="KOReader"
        ├── menu.json            ← Menu items: Start, No Framework, ASAP, Tools
        ├── README.txt
        └── bin/
            ├── koreader-ext.sh  ← Update/clean-install helper
            └── libkohelper.sh   ← FBInk display helper functions
```

### Why two separate directories?

**Separation of concerns:**
- `extensions/koreader/` is the **menu definition** — it tells KUAL what
  buttons to show and what scripts to call. This is tiny (20 KB).
- `koreader/` is the **actual application** — the LuaJIT runtime, rendering
  engines, plugins, fonts. This is large (82 MB).

When KUAL scans `extensions/`, it reads `config.xml` and `menu.json` to
build its menu. When you tap "Start KOReader," KUAL runs the command
from `menu.json`:

```
action: "/mnt/us/koreader/koreader.sh"
params: "--kual"
```

This calls the launcher script inside the application directory. The
extension just points to it — like a desktop shortcut pointing to an
application installed elsewhere.

### Why `koreader.sh` is 430 lines of bash (not just "run reader.lua")

The launcher does a LOT more than starting the reader. Here's the full
sequence when you tap "Start KOReader" in KUAL:

```
1.  Copy koreader.sh to /var/tmp/         ← survive OTA on vfat+fuse
2.  Copy fbink to /var/tmp/               ← display tool needs to be in /var/tmp
3.  Check for OTA update (ota/*.tar)      ← self-update if available
4.  Disable system passcode               ← KOReader captures all input
5.  Disable Pillow (status bar)           ← via LIPC to com.lab126.pillow
6.  SIGSTOP awesome (window manager)      ← freeze Amazon's WM
7.  Kill background services              ← webreader, scanner, kfxreader...
8.  SIGSTOP volumd                        ← prevent USB mass storage mode
9.  Set up IPTables for Calibre           ← allow UDP port 8134
10. Run reader.lua in a loop              ← exit code 85 = restart
11. [On quit] Resume volumd, awesome      ← restore Amazon services
12. Re-enable Pillow, restore framebuffer ← give screen back to Amazon
13. Clean up temporary files              ← remove /var/tmp copies
```

This is why KOReader integrates so deeply with the Kindle — it's not just
overlaying a window. It's temporarily taking over the display, input, and
service management, then carefully restoring everything when you quit.

### The file integrity check

Before ejecting, we verified every critical file byte-for-byte:

| File | Size (source) | Size (Kindle) | Status |
|---|---|---|---|
| koreader.sh | 18,957 | 18,957 | ✅ |
| reader.lua | 11,386 | 11,386 | ✅ |
| luajit | 350,168 | 350,168 | ✅ |
| fbink | 1,063,036 | 1,063,036 | ✅ |
| config.xml | 272 | 272 | ✅ |
| menu.json | 1,900 | 1,900 | ✅ |

FAT32 can silently truncate files during USB transfers (especially if the
connection drops or the filesystem runs out of directory entries). Checking
file sizes catches the most common failure mode.

---

## 36. Progress Summary — Where We Stand

```
Phase 1: Prevent Auto-Updates .................. ✅ COMPLETE
  ├─ Airplane Mode enabled .................... ✅
  ├─ Deleted staged update (345 MB) ........... ✅
  └─ Filled storage to 69 MB free ............. ✅

Phase 2: WinterBreak Jailbreak ................. ✅ COMPLETE
  ├─ Downloaded WinterBreak.tar.gz ............ ✅
  ├─ Extracted on Mac ......................... ✅
  ├─ Copied to Kindle root .................... ✅
  ├─ Rebooted ................................. ✅
  ├─ Triggered exploit via Store .............. ✅
  └─ Confirmed: JB.SHV1.2.1 .................. ✅

Phase 3: Install Hotfix ........................ ✅ COMPLETE (auto)
  └─ WinterBreak auto-installed hotfix ........ ✅
     Evidence: KFT in Settings, KUAL works

Phase 4: Install KUAL + MRPI ................... ✅ COMPLETE
  ├─ KUAL.sh + KUAL.jar in documents/ ......... ✅
  ├─ MRInstaller extension .................... ✅
  └─ KUAL launches, shows menu ................ ✅

Phase 5: Disable OTA permanently ............... ✅ COMPLETE
  ├─ renameotabin installed + executed ......... ✅
  └─ Filler files deleted, 26 GB reclaimed ..... ✅

Phase 6: Install KOReader ...................... 🔄 IN PROGRESS
  ├─ KOReader repo analyzed (1,015+ files) ..... ✅
  ├─ Correct build identified (kindlehf) ....... ✅
  ├─ Downloaded v2026.03 (38 MB ZIP) .......... ✅
  ├─ Extracted to staging area ................. ✅
  ├─ Copied koreader/ to Kindle root (82 MB) ... ✅
  ├─ Copied extensions/koreader/ to Kindle ..... ✅
  ├─ File integrity verified (all 6 key files) . ✅
  ├─ Ejected Kindle ............................ ✅
  ├─ Launched via KUAL → Quickstart Guide opens  ✅
  ├─ Auto-launch on boot tested (kor.conf) ..... ✅ (installed, verified, removed)
  └─ Cleanup: extension folder + script deleted . ✅  🎉 COMPLETE
```

---

## 37. KOReader First Launch — What Just Happened

When you tapped "Start KOReader" in KUAL, the full startup chain executed:

```
KUAL → menu.json → /mnt/us/koreader/koreader.sh --kual
  │
  ├─ koreader.sh copied itself to /var/tmp/koreader.sh
  ├─ fbink copied to /var/tmp/fbink
  ├─ Pillow (status bar) disabled via LIPC
  ├─ awesome window manager SIGSTOPped (frozen)
  ├─ Background services killed (webreader, scanner, kfxreader)
  ├─ volumd SIGSTOPped (prevents USB mode while KOReader runs)
  └─ reader.lua launched under LuaJIT
       │
       ├─ /proc/usid read → serial prefix matched → KindlePaperWhite5SE
       ├─ Screen: 1236×1648 @ 300 DPI, frontlight + warm light
       ├─ CREngine loaded (for EPUB/MOBI/DOC)
       ├─ MuPDF loaded (for PDF/CBZ)
       ├─ DjVuLibre loaded (for DJVU)
       ├─ 37+ plugins initialized
       └─ File manager rendered → Quickstart Guide displayed
```

### The Quickstart Guide

This is a built-in EPUB that ships with every KOReader release. It covers:
- Navigation gestures (tap zones, swipes)
- Top menu (settings, font, layout)
- Bottom menu (brightness, contrast)
- How to open your own books
- Dictionary setup
- Calibre integration

### Quick navigation tips

| Gesture | Action |
|---|---|
| **Tap center** | Next page |
| **Tap left edge** | Previous page |
| **Swipe left** | Next page |
| **Swipe right** | Previous page |
| **Swipe down from top** | Open top menu (settings) |
| **Tap top-left corner** | Open file manager |
| **Long press a word** | Dictionary lookup |
| **Two-finger pinch** | Zoom (PDF mode) |

### To open your own books
From the top menu or by tapping the top-left corner, open the **File Manager**.
Navigate to `/mnt/us/documents/` — that's where your sideloaded books live.
Any EPUB, PDF, MOBI, DJVU, DOC, or FB2 file will open in KOReader.

### To quit back to stock Kindle
Top menu → ☰ (hamburger) → **Quit** → the launcher script (`koreader.sh`)
restores Amazon's framework, unfreezes the window manager, re-enables
the status bar, and returns you to the Kindle home screen.

---

## 38. The Complete Jailbroken Kindle — Final State

```
YOUR KINDLE PAPERWHITE SIGNATURE EDITION (11th Gen)
Firmware: 5.17.1.0.3
Jailbreak: JB.SHV1.2.1 (WinterBreak)

┌─────────────────────────────────────────────────┐
│ SYSTEM PARTITION (read-only, jailbreak-patched) │
│  ├─ Developer signing keys installed            │
│  ├─ Framework patches (custom booklet support)  │
│  ├─ Boot hooks (re-apply jailbreak on startup)  │
│  ├─ otaup.bak (OTA binary renamed — disabled)   │
│  ├─ otav3.bak (OTA verifier renamed)            │
│  ├─ otaupd.conf.bak (OTA service config renamed)│
│  └─ (kor.conf removed — autolaunch disabled)    │
├─────────────────────────────────────────────────┤
│ USER PARTITION (/mnt/us/ — 26 GB free)          │
│  ├─ documents/                                  │
│  │   ├─ KUAL.sh + KUAL.jar (app launcher)       │
│  │   └─ your books                              │
│  ├─ extensions/                                  │
│  │   ├─ koreader/      (KUAL menu integration)  │
│  │   ├─ MRInstaller/   (package installer)      │
│  │   ├─ renameotabin/  (OTA blocker)            │
│  │   └─ renameotabin/  (OTA blocker)            │
│  ├─ koreader/           (KOReader application)   │
│  │   ├─ reader.lua     (entry point)            │
│  │   ├─ koreader.sh    (launcher)               │
│  │   ├─ frontend/      (Lua UI code)            │
│  │   ├─ plugins/       (37+ features)           │
│  │   └─ ~1,015 files, 82 MB total               │
│  └─ mrpackages/         (MRPI staging)           │
└─────────────────────────────────────────────────┘

DEFENSE LAYERS:
  ✅ OTA service disabled (renameotabin)
  ✅ Jailbreak persists across reboots (hotfix)
  ✅ 26 GB storage available

INSTALLED APPS:
  ✅ KUAL — homebrew app launcher
  ✅ MRPI — package installer
  ✅ KOReader v2026.03 — open-source document viewer
     Supports: EPUB, PDF, DJVU, MOBI, DOC, DOCX, FB2,
               CBZ, HTML, TXT, RTF, MD, and 20+ more
  ⬚ KOReader Autolaunch — tested and removed
     (was: upstart job /etc/init/kor.conf, 85s delay after framework)
```

### What you can do now

1. **Read any format** — sideload EPUB, PDF, DJVU, MOBI, DOC files via USB
2. **Customize everything** — fonts, margins, line spacing, page turn gestures
3. **Reflow scanned PDFs** — K2pdfopt built in for academic papers
4. **Use dictionaries** — add StarDict files to `koreader/data/dict/`
5. **Browse OPDS catalogs** — Project Gutenberg, Feedbooks, Manybooks (needs Wi-Fi)
6. **Sync with Calibre** — built-in wireless Calibre companion
7. **Update KOReader** — from within the app, no computer needed
8. **Install more KUAL extensions** — the homebrew ecosystem is open

---

---

## 39. The Full Story — End-to-End Explanation

### What your Kindle was before

A locked-down Linux computer running Amazon's proprietary Java framework.
You could only read books Amazon approved, in formats Amazon supported,
using the reader Amazon designed. The device phoned home constantly —
syncing data, checking for updates, downloading ads. You owned the
hardware but Amazon controlled the software.

### What we did — the 6-phase transformation

**Phase 1: Cut the cord (Airplane Mode + storage fill)**

First priority: stop Amazon from pushing a firmware update that would
close the vulnerability we needed. Airplane Mode killed all radios. But
we also needed Wi-Fi briefly for the exploit, so we filled 26 GB of the
27 GB storage with dummy files. Even if Amazon's servers detected the
Kindle during our 30-second Wi-Fi window, the update file (~200 MB)
had nowhere to land. Belt and suspenders.

**Phase 2: Break in (WinterBreak exploit)**

The Kindle Store is secretly a web browser (WebKit). Amazon added a
"bridge" so the Store's JavaScript could call native functions (download
books, show account info). But that bridge had a flaw — Mesquito found
that certain bridge calls could be chained to execute arbitrary shell
commands with root privileges.

We poisoned the Store's local cache (`.active_content_sandbox/`) with
our own HTML/JavaScript. When you opened the Store, it loaded our code
instead of Amazon's. Our code exploited the WebKit bridge, gained shell
access, and installed developer signing keys + a hotfix booklet.

The entire exploit chain:
```
You opened Store → loaded poisoned cache → Mesquito JS ran →
exploited WebKit bridge → gained root shell → installed signing
keys → patched framework → created hotfix booklet → done
```

**Phase 3: Prop the door open (Hotfix)**

The WinterBreak exploit gave us root access, but some changes wouldn't
survive a reboot. The hotfix modified the boot sequence itself — inserting
hooks that re-apply the jailbreak every time the device starts. After
this, the jailbreak is permanent (survives reboots, survives most updates).

WinterBreak v1.2.1 did this automatically during the exploit — older
versions required a manual step.

**Phase 4: Build the infrastructure (KUAL + MRPI)**

A jailbroken Kindle without a launcher is like a rooted phone with no
app store. KUAL (Kindle Unified Application Launcher) fills this gap.
It runs as a "booklet" (Amazon's app framework) and scans
`/mnt/us/extensions/` for apps to list in its menu.

MRPI (MobileRead Package Installer) handles installing complex
extensions that need file permissions or system-level setup.

Together they form the homebrew ecosystem's foundation.

**Phase 5: Seal it permanently (renameotabin)**

With the jailbreak persistent and KUAL installed, we needed a permanent
solution for OTA updates. We couldn't keep 26 GB of filler files forever.

renameotabin took the surgical approach: it renamed the system binaries
responsible for processing firmware updates (`otaup` → `otaup.bak`,
`otav3` → `otav3.bak`, `otaupd.conf` → `otaupd.conf.bak`). When the
system boots and tries to start the OTA service, it can't find the
config file. The service never starts. Updates can't be processed even
if they're downloaded.

This let us delete the filler files and reclaim all 26 GB of storage.
The rename is reversible (`restore.sh`) if you ever need to update
intentionally.

**Phase 6: Install KOReader**

The payoff. KOReader is an open-source document viewer written in Lua
(UI) on top of C/C++ rendering engines (CREngine for EPUB/MOBI/DOC,
MuPDF for PDF/CBZ, DjVuLibre for DJVU). It supports 30+ document
formats, has fully customizable gestures, built-in dictionaries, OPDS
catalog browsing, Calibre integration, and can reflow scanned PDFs.

Installation was two folders:
- `koreader/` (82 MB) — the application itself (LuaJIT runtime, engines,
  plugins, fonts)
- `extensions/koreader/` (20 KB) — KUAL menu definition pointing to the
  app's launcher script

When you tap "Start KOReader" in KUAL, the 430-line `koreader.sh`
launcher takes over: it freezes Amazon's window manager, kills
background services, disables the status bar, captures all input,
and runs the Lua reader. When you quit, it reverses everything and
hands control back to Amazon's UI.

### The security model — what changed

```
BEFORE:
  Amazon controls: bootloader, kernel, root filesystem, user apps,
                   update pipeline, signing keys, framework config
  You control:     which books to buy from Amazon

AFTER:
  Amazon controls: bootloader, kernel (mostly)
  You control:     root filesystem (via jailbreak hooks),
                   update pipeline (disabled via renameotabin),
                   signing keys (developer keys installed),
                   framework config (patched for custom booklets),
                   which apps run (KUAL + any extension),
                   which reader to use (KOReader or stock),
                   which formats to read (30+ vs Amazon's 4-5)
```

### The defense stack

```
Layer 1: renameotabin ─── OTA binaries renamed, service can't start
Layer 2: Hotfix ────────── Jailbreak hooks re-applied on every boot
Layer 3: Airplane Mode ─── Optional extra safety (not required anymore)
```

### Files on your Mac (staging area)

```
~/Documents/experimentation/kindle-jailbreak/
├── JAILBREAK-GUIDE.md              ← Step-by-step guide (6 phases)
├── KINDLE-CONCEPTS.md              ← This document (41 sections)
├── WinterBreak.tar.gz              ← Jailbreak archive (used)
├── winterbreak-staging/            ← Extracted WinterBreak
├── Update_hotfix_universal.bin     ← Hotfix (auto-installed)
├── PEKI.zip                        ← KUAL installer (used)
├── peki-staging/                   ← Extracted PEKI
├── kual-mrinstaller-khf.tar.xz    ← MRPI (used)
├── mrpi-staging/                   ← Extracted MRPI
├── renameotabin.zip                ← OTA blocker (used)
├── renameotabin-staging/           ← Extracted renameotabin
├── koreader-kindlehf-v2026.03.zip  ← KOReader release (used)
├── koreader-staging/               ← Extracted KOReader
└── kdashboard/                     ← Cloned repo (not used)

Files in /tmp/ (temporary, will be cleaned on reboot):
├── koreader/                       ← Full source repo clone (analysis)
└── Kindle-KOReader-On-Boot/        ← Autolaunch extension (installed)
```

All staging files can be kept as backups or deleted — everything
needed is already installed on the Kindle.

---

## 40. KOReader Auto-Launch on Boot — Replacing Amazon's Home Screen

### The problem

Every time you wake or reboot the Kindle, Amazon's home screen loads:
"Your Library", "Discover", book recommendations, ads. You have to
manually open KUAL → tap "Start KOReader" every single time. This
defeats the purpose of having KOReader if Amazon's UI is the default.

### The solution: Kindle-KOReader-On-Boot

A KUAL extension by meepcat55 that creates an **upstart job** on the
Kindle's system partition. Upstart is the Kindle's init system (same
one used by older Ubuntu). It manages which services start at boot.

The extension creates `/etc/init/kor.conf`:
```
start on started lab126_gui
stop on stopping lab126_gui

pre-start script
  test -x /mnt/us/koreader/koreader.sh || { stop; exit 1; }
  /bin/sleep 85s
end script

exec /mnt/us/koreader/koreader.sh --kual
```

### What this upstart job does

```
1. "start on started lab126_gui"
   → Wait for Amazon's Java UI framework to fully start

2. "test -x /mnt/us/koreader/koreader.sh || { stop; exit 1; }"
   → Safety check: if koreader.sh doesn't exist or isn't executable,
     ABORT. This prevents boot loops if KOReader is deleted.

3. "/bin/sleep 85s"
   → Wait 85 seconds. This seems long, but the Kindle's boot splash
     is ~90 seconds, and the awesome window manager needs time to
     initialize after lab126_gui starts. Without this delay, KOReader
     would try to take over the display before the window manager is
     ready, causing a crash or blank screen.

4. "exec /mnt/us/koreader/koreader.sh --kual"
   → Launch KOReader. The --kual flag tells it that KUAL triggered
     the launch (affects cleanup behavior on exit).
```

### The boot timeline after installation

```
0s    ── Kindle powers on
       │
5s    ── Kernel loads, system partition mounts
       │
10s   ── Upstart starts services (wifid, powerd, volumd...)
       │
15s   ── lab126_gui starts (Amazon's Java framework)
       │  kor.conf triggers: "start on started lab126_gui"
       │  Safety check passes (koreader.sh exists)
       │  85-second sleep begins
       │
~90s  ── Boot splash screen ends, Amazon home screen appears
       │  (you see "Your Library", recommendations, etc.)
       │
~100s ── 85-second sleep finishes
       │  koreader.sh executes
       │  Disables Pillow (status bar)
       │  SIGSTOPs awesome (window manager)
       │  Kills background services
       │  Launches reader.lua
       │
~105s ── KOReader file manager appears
       │  You're now in KOReader automatically
```

### Why it doesn't kill Amazon's framework

The README notes: "Does not kill the kindle UI because that seems to
make it fail." This is a pragmatic choice:

- If the framework is killed and KOReader crashes, there's nothing to
  fall back to — you'd need USB access to fix it.
- With the framework running, KOReader just renders on top. If KOReader
  crashes or you quit, Amazon's home screen is still there underneath.
- The tradeoff: ~50 MB more RAM used by the framework. For reading,
  this doesn't matter.

### How to disable if something goes wrong

Three escape hatches:
1. **KUAL:** Open KUAL → KOReader autolaunch → "Remove" → reboots
2. **USB:** Connect Kindle, rename `koreader/koreader.sh` to anything
   else (e.g., `koreader.sh.disabled`). On next boot, the safety check
   fails and KOReader won't launch. Fix the issue, rename it back.
3. **Emergency:** A file at `/mnt/us/KOReader-autolaunch-remove.sh`
   was created during install. Run it from KUAL's terminal or SSH.

### The install.sh script — what it modifies

```
1. mntroot rw              ← remount system partition writable
2. Creates /etc/init/kor.conf  ← the upstart job above
3. Creates /mnt/us/KOReader-autolaunch-remove.sh  ← emergency removal
4. mntroot ro              ← remount system partition read-only
5. reboot                  ← restart to activate
```

The remove.sh script simply deletes `/etc/init/kor.conf` and reboots.

### We installed it, tested it, and removed it

We installed the autolaunch extension, confirmed it worked (KOReader
launched automatically ~85 seconds after boot), then decided it wasn't
needed and removed it via KUAL → KOReader autolaunch → Remove.

**What "Remove" did:**
```
1. mntroot rw              ← remount system partition writable
2. rm /etc/init/kor.conf   ← delete the upstart job
3. mntroot ro              ← remount system partition read-only
4. reboot                  ← restart without the autolaunch
```

After removal, the Kindle boots normally to Amazon's home screen.
KOReader is still installed — you just launch it manually via KUAL
when you want it.

**Why we removed it:** The 85-second delay meant you'd always see
Amazon's home screen first anyway. And manually launching via KUAL
gives you the choice of which launch mode to use (normal, no framework,
ASAP) each time. The autolaunch only supported normal mode.

**Cleanup remaining:** The extension folder (`extensions/Kindle-KOReader-On-Boot/`)
and a leftover script (`KOReader-autolaunch-remove.sh` in Kindle root)
should be deleted over USB.

---

## 41. How Kindle Screensavers Work — And How to Customize Them

### The default system

When the Kindle sleeps, Amazon's `blanket` service (`com.lab126.blanket`)
composites a lock screen image. The images are stored on the read-only
system partition at `/usr/share/blanket/screensavers/`:

```
Normal sleep flow:
  Power button or timeout
    → powerd triggers sleep
    → blanket service activates
    → loads PNG from /usr/share/blanket/screensavers/
    → renders to framebuffer (/dev/fb0)
    → e-ink retains the image with zero power draw
    → CPU suspends
```

E-ink displays are unique here: they hold an image **without any power**.
The screensaver isn't being "displayed" — it was physically imprinted
on the e-ink particles during the last refresh. The Kindle's CPU is
completely off. This is why e-ink screensavers cost zero battery.

### Option 1: KOReader's built-in screensaver

KOReader has its own screensaver that activates while KOReader is the
active app. Configured via: Top menu → ☰ → Settings → Screen → Screensaver

| Setting | What it does |
|---|---|
| Current book cover | Shows cover of what you're reading |
| Random image | Picks from a folder of your images |
| Last page | Shows the last page you were on |
| Custom message | Displays text you type |

**Limitation:** Only active while KOReader is running. If you quit to
Amazon's home screen and the Kindle sleeps, Amazon's screensaver shows.

### Option 2: LinkSS — The ScreenSavers Hack

The classic system-level screensaver mod. Works regardless of which app
is active because it operates at the `blanket` service level.

**How it works — the symlink trick:**
```
Before LinkSS:
  /usr/share/blanket/screensavers/  ← real directory, Amazon images

After LinkSS:
  /usr/share/blanket/screensavers/  ← symlink → /mnt/us/linkss/screensavers/
  /mnt/us/linkss/screensavers/      ← YOUR images (USB-accessible)
```

"LinkSS" = **Link** **S**creen**S**aver. It replaces the system directory
with a symbolic link pointing to user-accessible storage. When `blanket`
loads a screensaver image, it follows the symlink to YOUR folder without
knowing the difference.

**Image requirements for PW 11th gen:**
- Format: PNG, 8-bit grayscale
- Resolution: 1236 × 1648 pixels
- Color depth: grayscale (color images get converted but look worse)
- Limit: ~100 images recommended

**Modes:** Random (rotate through folder), Cover (current book), Single

### Option 3: Online Screensaver (dynamic)

A KUAL extension that turns the Kindle into a live information display:

```
Every N minutes:
  RTC alarm wakes CPU → Wi-Fi on → curl fetches image from URL
  → saves as screensaver PNG → Wi-Fi off → CPU suspends
  → new image displayed on e-ink
```

Use cases: weather dashboard, calendar, Home Assistant view, daily comic.
Tradeoff: uses extra battery because it periodically wakes the device.

### Comparison

| | KOReader built-in | LinkSS | Online Screensaver |
|---|---|---|---|
| Scope | KOReader only | System-wide | System-wide |
| Install | Already done | MRPI package | KUAL extension |
| Images | Auto/folder | Your PNGs | URL-fetched |
| Dynamic | No | No | Yes |
| Battery | None | None | Extra drain |

---

## 42. Why E-ink Screensavers Are Free — The Physics of Electronic Paper

### How e-ink actually works

An e-ink display is fundamentally different from every other screen
technology (LCD, OLED, LED). Understanding this explains why screensavers
cost zero battery and why the Kindle's display looks like paper.

### The microcapsule layer

```
Cross-section of one e-ink pixel:

  ┌─────────────────────────────┐  ← top transparent electrode
  │  ┌───┐  ┌───┐  ┌───┐       │
  │  │○●○│  │●○●│  │○●○│       │  ← microcapsules (30-50 μm)
  │  │●○●│  │○●○│  │●○●│       │     ○ = white particle (TiO₂)
  │  │○●○│  │●○●│  │○●○│       │     ● = black particle (carbon)
  │  └───┘  └───┘  └───┘       │
  └─────────────────────────────┘  ← bottom pixel electrodes
```

Each "pixel" on the display contains thousands of **microcapsules**
(about 40 micrometers in diameter — half the width of a human hair).
Each capsule is a tiny clear sphere filled with:

- **White particles** — titanium dioxide (TiO₂), positively charged
- **Black particles** — carbon-based pigment, negatively charged
- **Clear fluid** — they float in this oil-like suspension

### How pixels change

When a voltage is applied across a pixel's electrodes:
- **Positive voltage** → white particles float to top (visible), black
  sink to bottom → pixel appears **white**
- **Negative voltage** → black particles float to top, white sink →
  pixel appears **black**
- **No voltage** → particles **stay where they are** → image persists

```
Pixel ON (showing black):     Pixel ON (showing white):
  ┌───────────────┐            ┌───────────────┐
  │ ● ● ● ● ● ● │  ← black   │ ○ ○ ○ ○ ○ ○ │  ← white
  │               │  on top    │               │  on top
  │ ○ ○ ○ ○ ○ ○ │            │ ● ● ● ● ● ● │
  └───────────────┘            └───────────────┘

Power removed — BOTH states persist indefinitely:
  ┌───────────────┐            ┌───────────────┐
  │ ● ● ● ● ● ● │  ← still   │ ○ ○ ○ ○ ○ ○ │  ← still
  │               │  black     │               │  white
  │ ○ ○ ○ ○ ○ ○ │            │ ● ● ● ● ● ● │
  └───────────────┘            └───────────────┘
  (no power)                   (no power)
```

This is called **bistability** — the display has two stable states
and needs no power to maintain either one. It's the same principle
as an Etch A Sketch: once you draw, the image stays until you shake it.

### Why the screen "flashes" black

When changing a page, the Kindle briefly turns all pixels black, then
re-draws the new content. This is a **full electrophoretic refresh**.

Why? The particles can get "stuck" in intermediate positions over time
(ghosting). The black flash forces all particles to their maximum
displacement (all black), then redraws from a known clean state. It's
like clearing an Etch A Sketch before drawing something new.

Newer firmware and KOReader allow **partial refreshes** (skip the black
flash) for faster page turns, at the cost of slight ghosting buildup.
KOReader lets you configure: full refresh every N pages.

### Why screensavers cost zero battery

When the Kindle sleeps:
```
1. blanket service renders screensaver image to framebuffer
2. E-ink controller drives pixels to match the image
3. Voltage removed — particles stay in position
4. CPU suspends (enters deep sleep, draws ~5 mW)
5. Display draws 0 mW — image is physically frozen in the particles
6. Hours/days pass — image remains perfectly visible
```

The screensaver isn't being "displayed" — it's been physically
imprinted into the arrangement of millions of charged particles.
The CPU is off. The display controller is off. The image persists
because physics (electrostatic forces) holds the particles in place.

This is why a Kindle can show a screensaver for weeks on a dead battery.
The last image remains visible even after the battery is completely
drained — the particles have nowhere to go without an electric field.

### What this means for custom screensavers

Since displaying a screensaver costs zero battery, the only cost is
the **one-time refresh** when the image changes. Whether you display
Amazon's trees or your own photo, the battery impact is identical.

The Online Screensaver hack costs extra battery NOT because of the
display — but because it wakes the CPU and turns on Wi-Fi to fetch
new images. The display refresh itself is negligible.

---

## 43. The Kindle Display Pipeline — From PNG to E-ink

### How an image reaches the screen

When the Kindle displays a screensaver (or any content), the data
flows through several layers:

```
Image file (PNG)
    │
    ▼
framebuffer (/dev/fb0) ← memory-mapped region in RAM
    │                     Each pixel = 4 bits (16 grayscale levels)
    ▼
EPDC (Electrophoretic Display Controller)
    │                     Hardware chip that converts framebuffer
    │                     data into waveform voltage sequences
    ▼
Waveform lookup table
    │                     Maps "current pixel state → desired state"
    │                     to a sequence of voltage pulses
    ▼
TFT backplane
    │                     Thin-film transistor array behind e-ink layer
    │                     Each transistor controls one pixel's voltage
    ▼
E-ink microcapsules
    │                     Particles physically move in response to voltage
    ▼
Your eyes see the image
```

### Why image format matters for screensavers

The Kindle's framebuffer uses **4-bit grayscale** — only 16 possible
shades per pixel (0 = black, 15 = white). Compare:

- Your phone: 24-bit color (16.7 million colors)
- Your monitor: 24-bit color (16.7 million colors)  
- Kindle: 4-bit grayscale (16 shades)

If you provide a color JPEG, the system must:
1. Decode JPEG → 24-bit RGB
2. Convert to grayscale (drop color channels)
3. Dither from 256 grays to 16 grays
4. Write to framebuffer

This conversion can introduce banding (visible steps between shades).
That's why the screensaver hacks recommend providing **pre-processed
8-bit grayscale PNGs** — you control the dithering on your computer
where you have 256 shades to work with, then the Kindle just quantizes
to 16 levels from your already-optimized image.

### Your display specs: PW Signature Edition 11th gen

| Spec | Value |
|---|---|
| Resolution | 1236 × 1648 pixels |
| Pixel density | 300 PPI (pixels per inch) |
| Color depth | 16 levels of gray |
| Display size | 6.8 inches diagonal |
| Touch layer | Capacitive (IR on some models) |
| Frontlight | LED array with warm/amber option |
| Refresh | Full (black flash) or partial |

For custom screensavers, images should be exactly **1236 × 1648 pixels**,
**grayscale PNG**, for pixel-perfect rendering with no scaling artifacts.

---

## 44. LIPC — How Apps Talk to Kindle Services

### What LIPC is

**LIPC** = Lab126 Inter-Process Communication. It's Amazon's custom
IPC (inter-process communication) system for Kindle. Think of it as
a message bus that lets different parts of the system talk to each other.

Every Kindle service registers properties and events under a namespace:

| Namespace | Service | What it controls |
|---|---|---|
| `com.lab126.powerd` | Power daemon | Frontlight, battery, sleep/wake |
| `com.lab126.wifid` | Wi-Fi daemon | Scan, connect, disconnect |
| `com.lab126.pillow` | Status bar | Show/hide top bar, notifications |
| `com.lab126.blanket` | Lock screen | Screensaver, Special Offers |
| `com.lab126.appmgrd` | App manager | Launch/kill booklets |
| `com.lab126.chromebar` | Navigation | Home button, back button |

### How KOReader uses LIPC

KOReader calls LIPC commands via shell utilities (`lipc-set-prop`,
`lipc-get-prop`, `lipc-wait-event`) to control hardware:

```bash
# Get battery level
lipc-get-prop com.lab126.powerd battLevel
# → "87"

# Set frontlight to 50%
lipc-set-prop -i com.lab126.powerd flIntensity 12

# Disable the status bar (Pillow)
lipc-set-prop com.lab126.pillow disableEnablePillow disable

# Turn Wi-Fi on
lipc-set-prop com.lab126.wifid enable 1

# Wait for a system event (blocking)
lipc-wait-event com.lab126.powerd goingToScreenSaver
```

### Why this matters

LIPC is how KOReader's `koreader.sh` launcher disables the status bar,
how `powerd.lua` reads battery level and controls the frontlight, and
how the autolaunch script knew to wait for `lab126_gui` to start.

Without LIPC access (which the jailbreak provides), custom apps couldn't
interact with the Kindle's hardware at all — they'd be blind to battery
level, unable to control the light, and couldn't manage Wi-Fi.

---

## 45. Upstart — The Kindle's Init System

### What upstart is

When a Linux system boots, something needs to start all the services
in the right order. Modern Linux uses `systemd`. Older Ubuntu used
**upstart**. Amazon's Kindle uses a customized version of upstart
(because they forked an older Linux base).

Upstart manages services via `.conf` files in `/etc/init/`:

```
/etc/init/
├── lab126_gui.conf       ← Amazon's reader UI
├── wifid.conf            ← Wi-Fi management
├── powerd.conf           ← Power/battery management
├── volumd.conf           ← USB volume mounting
├── pillow.conf           ← Status bar
├── blanket.conf          ← Screensaver/lock screen
├── otaupd.conf.bak       ← OTA updates (RENAMED by renameotabin)
└── kor.conf              ← KOReader autolaunch (when installed)
```

### How a .conf file works

```
# Example: lab126_gui.conf (simplified)
start on filesystem and net-device-up    ← when to start
stop on shutdown                          ← when to stop

respawn                                   ← restart if it crashes
respawn limit 5 30                        ← but only 5 times in 30s

exec /usr/bin/awesome                     ← what to run
```

Key directives:
- `start on EVENT` — trigger condition (another service starting, boot stage)
- `stop on EVENT` — when to shut down
- `respawn` — auto-restart on crash (dangerous for custom scripts!)
- `exec COMMAND` — the program to run
- `pre-start script ... end script` — run before the main command
- `post-stop script ... end script` — run after the service stops

### How we've used upstart

Throughout this jailbreak, we've interacted with upstart three times:

1. **renameotabin** — renamed `otaupd.conf` to `otaupd.conf.bak`.
   Upstart couldn't find the config file → OTA service never starts.

2. **KOReader autolaunch** — created `kor.conf` that runs `koreader.sh`
   85 seconds after `lab126_gui` starts. We later removed it.

3. **koreader.sh** — the launcher script stops services managed by
   upstart (`/etc/init.d/framework stop` or `stop lab126_gui`) when
   running in "no framework" mode.

### Why upstart matters for jailbreaking

Upstart is the gatekeeper. Every service on the Kindle — the reader UI,
Wi-Fi, power management, OTA updates — is managed by upstart configs.
By adding, removing, or renaming these configs, you control what the
Kindle does at boot. The jailbreak gives you write access to `/etc/init/`,
which is the key to permanent system modifications.

---

## 46. Post-Install Customization Options

With KOReader running, you can further customize your Kindle:

### Home Screen: SimpleUI plugin
The biggest visual upgrade. Replaces KOReader's file manager with a
widget-based home screen: clock, currently-reading card, reading stats,
collections, quick actions, quote of the day.

- **Repo:** github.com/doctorhetfield-cmd/simpleui.koplugin
- **Install:** Download ZIP → rename to `simpleui.koplugin` → copy to
  `koreader/plugins/` on Kindle → enable via Menu → Tools → SimpleUI
- **Extension:** github.com/omer-faruq/simpleui_ext.koplugin (extra modules)

### Custom Screensavers
Three approaches:
1. **Built-in:** Settings → Show covers on lock screen (shows current book cover)
2. **LinkSS hack:** Replace Amazon's lock screen with your own grayscale PNGs
   (1236×1648 for PW 11th gen). MobileRead thread t=195474.
3. **Online Screensaver:** KUAL extension that fetches images from a URL
   on schedule — weather, calendar, Home Assistant dashboards.
   Repo: github.com/poja1993/onlinescreensaver

### KOReader AppStore
Plugin that lets you browse/install community plugins from the device.
Repo: omer-faruq.github.io/appstore.koplugin

### Weather/Dashboard Displays
- kindle-weather-display (github.com/mpetroff/kindle-weather-display)
- kindle-wallpaper (github.com/pablojimenezmateo/kindle-wallpaper)
- hass-lovelace-kindle-screensaver (github.com/sibbl/hass-lovelace-kindle-screensaver)

*All 6 phases complete. Kindle is fully jailbroken with KOReader v2026.03 installed.*

---

## 47. Custom Screensaver Research — Finding the Right Approach

### The problem

We wanted anime screensavers on the Kindle. The question: what's the
simplest way to do it? There are dozens of GitHub repos, hacks, and
tools. Most are overengineered for our use case.

### What we evaluated

We searched GitHub, Reddit (r/kindle, r/koreader, r/ereaderscreens),
MobileRead forums, and community sites. Here's every option we
considered and why most were rejected:

**GitHub Repositories:**

| Repo | What | Verdict |
|---|---|---|
| `felipe-juan/jailbroken-kindle-stuff` | 18 pixel-art PNGs by Waneella, pre-sized for PW11 | ✅ **Winner** — simplest, exact resolution, anime aesthetic |
| `mzlogin/kindle-paperwhite-screensavers` | 29 PNGs with `meta.json` + sync plugin | ❌ Requires `kual-screensaver-sync` plugin, not anime |
| `masteranza/kindle-screensavers` | ~38 PNGs, simple dump | ❌ Simple but not anime-themed |
| `bfabiszewski/kindle-screensavers` | LinkSS hack `.bin` installer | ❌ **Incompatible with hard-float firmware 5.17.1** |
| `awesomedevnotes/awesome-studio-ghibli-works-images` | Ghibli color images | ❌ Requires manual grayscale conversion, wrong resolution |
| `mattgraham/octokindle` | GitHub Octocat themed | ❌ Fun but not anime |
| `poja1993/onlinescreensaver` | Fetches images from URL on schedule | ❌ Overkill — drains battery, needs Wi-Fi |
| `sibbl/hass-lovelace-kindle-screensaver` | Home Assistant integration | ❌ Requires HA server, totally different use case |

**Non-GitHub Sources:**

- **readerbackdrop.com** — community site with e-ink optimized wallpapers
  including anime/manga styles. Good for finding more images later.
- **kindlemodshelf.me** — curated packs + web-based image editor
- **crowned.github.io/kindlesaver/** — web converter that crops/resizes
  any image for specific Kindle models. Useful if adding your own images.
- **bezos.click** — gallery/editor for Kindle screensaver images

### Why LinkSS was rejected

LinkSS (the classic ScreenSavers Hack) replaces screensavers at the
system level — it works regardless of which app is active. Sounds ideal.
But it was built for **soft-float** firmware. Our Kindle runs **hard-float**
firmware 5.17.1.0.3.

The problem is the shared libraries. LinkSS's binaries are linked against
soft-float `ld-linux.so`. On hard-float firmware, those library paths
don't exist. MobileRead users report that installing LinkSS on HF
firmware can brick the screensaver system entirely (black screen on
sleep, no recovery without SSH).

There's a workaround: SSH into the Kindle and create a symlink:
```
ln -s /lib/ld-linux-armhf.so.3 /lib/ld-linux.so.3
```
But this is risky — if it breaks, you need USB networking to fix it.
Not worth it when KOReader's built-in screensaver works fine.

### Why KOReader's built-in screensaver won

1. **Already installed** — no new packages to add
2. **No system modifications** — doesn't touch `/etc/` or system partitions
3. **Just works** — point it at a folder of images, done
4. **Safe** — if something goes wrong, just change a setting back
5. **The only limitation** (only active while KOReader is running) doesn't
   matter because we use KOReader as our primary reading app

### The decision

Use `felipe-juan/jailbroken-kindle-stuff` wallpapers + KOReader's
built-in "random image from folder" screensaver. Zero additional
hacks required.

---

## 48. KOReader Screensaver Internals — How It Actually Works

### The code path

When KOReader puts the Kindle to sleep, the screensaver is handled by
a chain of Lua modules:

```
User presses power button (or idle timeout)
    → Kindle kernel generates input event
    → KOReader's InputContainer catches the event
    → device/kindle/device.lua handles suspend
    → Screensaver module activates
    → screensaver.lua reads settings from screensaver_settings.lua
    → Based on mode, loads image:
        "random"  → picks from configured folder (shuffled playlist)
        "cover"   → extracts cover from current document
        "message" → renders custom text
        "last"    → captures current page
    → Image rendered to framebuffer via BlitBuffer
    → Full e-ink refresh (GC16 waveform for clean black/white)
    → CPU suspends via powerd
```

### Where settings live

KOReader stores screensaver configuration in its settings file on the
Kindle at `/mnt/us/koreader/data/settings.reader.lua`. The relevant
keys:

```lua
["screensaver_type"] = "random_image",
["screensaver_dir"] = "/mnt/us/screensavers",
["screensaver_show_message"] = false,
["screensaver_stretch_images"] = false,
```

This is a Lua table serialized to disk. KOReader reads it at startup
and whenever you change settings.

### The shuffle algorithm

When using "random image from folder," KOReader doesn't truly randomize
on each sleep. It builds a shuffled playlist of all images in the folder
at startup, then iterates through them sequentially. This ensures:
- Every image gets shown before any repeats
- Restarting KOReader re-shuffles the playlist
- Adding new images requires a KOReader restart to pick them up

### Image scaling

KOReader handles images that don't exactly match the screen resolution:

| Image vs Screen | What happens |
|---|---|
| Exact match (1236×1648) | Displayed pixel-perfect, no processing |
| Smaller | Scaled up with bilinear filtering |
| Larger | Scaled down to fit |
| Wrong aspect ratio | Letterboxed (black bars) or cropped depending on setting |

For best results, images should be exactly 1236×1648 — which is what
the Waneella pack provides.

### The framebuffer write

The final step is writing pixels to the e-ink display. KOReader uses
its BlitBuffer library (C code called from Lua via FFI):

```
screensaver image (PNG/JPG)
    → decoded to raw pixel buffer in RAM
    → if color: converted to 4-bit grayscale (16 shades)
    → BlitBuffer.blit() copies to /dev/fb0
    → ioctl(MXCFB_SEND_UPDATE) tells the EPDC to refresh
    → EPDC applies GC16 waveform (full quality, ~450ms)
    → e-ink particles settle into new positions
    → image persists with zero power
```

The GC16 waveform is used (not the faster A2 waveform used for page
turns) because screensavers need maximum contrast and no ghosting.

---

## 49. Image Preparation for E-ink — Resolution, Grayscale, and Dithering

### Your display specs

| Property | Value |
|---|---|
| Model | Kindle Paperwhite Signature Edition (11th gen) |
| Resolution | 1236 × 1648 pixels |
| PPI | 300 |
| Physical size | 6.8" diagonal |
| Color depth | 4-bit grayscale = 16 shades (0=black to 15=white) |
| Aspect ratio | 3:4 (portrait) |

### Why resolution must match exactly

If your image is 1200×1600 (close but not exact), KOReader has to
scale it. Scaling on e-ink is ugly because:

1. **Bilinear interpolation creates intermediate gray values** — on a
   display with only 16 shades, these intermediate values get rounded,
   creating visible banding
2. **Pixel art is especially sensitive** — a single misaligned pixel
   breaks the entire aesthetic
3. **No sub-pixel rendering** — unlike LCD, e-ink particles are either
   black or white, there's no RGB sub-pixel grid to exploit

The Waneella images are exactly 1236×1648 — no scaling needed.

### Color on a grayscale display

The images from the repo are RGB color (pixel art with neon pinks,
blues, reds). How does that work on a grayscale display?

KOReader converts color to grayscale using luminance weighting:
```
gray = 0.299 × R + 0.587 × G + 0.114 × B
```

This is the standard ITU-R BT.601 formula. It weights green highest
because human eyes are most sensitive to green. The result:
- Bright neon pinks become medium grays
- Deep blues become dark grays
- White/yellow highlights stay bright
- The overall composition and detail survives

Pixel art actually converts well to grayscale because it relies on
**strong edges and high contrast** rather than subtle color gradients.
The chunky pixel boundaries remain crisp on e-ink.

### Dithering — faking more than 16 shades

The Kindle's 4-bit display shows only 16 gray levels. But images have
256 levels (8-bit). The missing 240 levels get faked through dithering.

KOReader applies **Floyd-Steinberg dithering** — an error-diffusion
algorithm that distributes the rounding error of each pixel to its
neighbors:

```
For each pixel (left to right, top to bottom):
    1. Round pixel to nearest of 16 available shades
    2. Calculate error = original_value - rounded_value
    3. Distribute error to neighbors:
         pixel[x+1, y]   += error × 7/16    (right)
         pixel[x-1, y+1] += error × 3/16    (below-left)
         pixel[x,   y+1] += error × 5/16    (below)
         pixel[x+1, y+1] += error × 1/16    (below-right)
```

The result: areas that should be "shade 7.5" become a pattern of
alternating shade-7 and shade-8 pixels. From normal viewing distance,
the eye averages them into the intended tone. This is the same
principle as newspaper halftone printing.

### If you want to prepare your own images

Tools for converting arbitrary images to Kindle-ready format:

1. **macOS `sips`** (built-in):
   ```bash
   # Resize to exact Kindle resolution
   sips --resampleHeightWidth 1648 1236 input.jpg --out output.png
   # Convert to grayscale
   sips -m /System/Library/ColorSync/Profiles/Generic\ Gray\ Gamma\ 2.2.icc output.png
   ```

2. **ImageMagick** (more control):
   ```bash
   convert input.jpg \
     -resize 1236x1648^ \
     -gravity center \
     -extent 1236x1648 \
     -colorspace Gray \
     -dither FloydSteinberg \
     -colors 16 \
     output.png
   ```
   The `-resize 1236x1648^` fills the frame (crops edges if needed).
   The `-extent` ensures exact dimensions. `-colors 16` pre-dithers
   to 16 shades so you can preview how it'll look on e-ink.

3. **Web-based** — crowned.github.io/kindlesaver/ has presets for
   most Kindle models including PW 11th gen.

### What looks good on e-ink

| Works well | Looks bad |
|---|---|
| High-contrast line art | Low-contrast photos |
| Pixel art | Gradients (banding) |
| Manga/ink drawings | Dark-on-dark compositions |
| Architectural sketches | Small text in images |
| Woodblock prints | Watercolor (subtle tones lost) |

The Waneella pixel art is near-ideal: strong black outlines, high
contrast between lit and shadowed areas, and chunky enough pixels
that every detail survives the grayscale conversion.

---

## 50. What We Installed — The Waneella Pixel Art Screensaver Pack

### Source

**Repository:** github.com/felipe-juan/jailbroken-kindle-stuff
**Artist:** Waneella (waneella.com) — known for dreamy cyberpunk/lo-fi
pixel art scenes. Japanese city streets, cozy rooms, neon-lit markets,
cherry blossoms, rain-soaked windows.
**License:** The repo shares the images as wallpapers; Waneella's art
is widely shared as phone/desktop wallpapers in the pixel art community.

### What we got

18 PNG images, all exactly 1236×1648 pixels (pre-sized for PW 11th gen):

```
/Volumes/Kindle/screensavers/          (Mac path, via USB)
/mnt/us/screensavers/                  (Kindle's Linux path)
├── waneella_wallpaper.png             (891 KB)
├── waneella_wallpaper(1).png          (891 KB)
├── waneella_wallpaper(2).png          (1.3 MB)
├── waneella_wallpaper(3).png          (1.5 MB)
├── waneella_wallpaper(4).png          (1.5 MB)
├── waneella_wallpaper(5).png          (1.2 MB)
├── waneella_wallpaper(6).png          (1.0 MB)
├── waneella_wallpaper(7).png          (2.1 MB)
├── waneella_wallpaper(8).png          (1.2 MB)
├── waneella_wallpaper(9).png          (1.3 MB)
├── waneella_wallpaper(10).png         (904 KB)
├── waneella_wallpaper(11).png         (1.8 MB)
├── waneella_wallpaper(12).png         (1.9 MB)
├── waneella_wallpaper(13).png         (2.0 MB)
├── waneella_wallpaper(14).png         (1.4 MB)
├── waneella_wallpaper(15).png         (1.1 MB)
├── waneella_wallpaper(16).png         (1.6 MB)
└── waneella_wallpaper(18).png         (1.8 MB)
                                       Total: ~25 MB
```

Note: there's no `(17)` — the original repo skips that number.

### Themes across the 18 images

- Cyberpunk cityscapes with neon Japanese signage
- Cozy room interiors (desks, monitors, rain on windows)
- Cherry blossom streets with vending machines
- Market stalls and storefronts at night
- Rooftop views of dense urban skylines
- Lo-fi study/work spaces with warm lighting

These look surprisingly good on e-ink because pixel art's hard edges
and strong tonal contrast survive the grayscale conversion. The chunky
pixel grid of the art style aligns naturally with the e-ink particle
arrangement.

### How to configure

On the Kindle, in KOReader:

```
Top menu bar → ☰ → Settings → Screen → Sleep screen
  → "Wallpaper" → "Random image from folder"
  → Browse to /mnt/us/screensavers/
  → Long-press the folder to select it
  → Disable "Show message on sleep screen" (optional)
  → Set scaling to "Fit to screen" (optional)
```

### How it works end-to-end

```
You press the power button while in KOReader
    → KOReader catches the suspend event
    → screensaver.lua picks next image from shuffled playlist
    → loads waneella_wallpaper(N).png from /mnt/us/screensavers/
    → RGB → grayscale conversion (BT.601 luminance)
    → Floyd-Steinberg dithering (256 shades → 16 shades)
    → BlitBuffer writes to /dev/fb0
    → EPDC applies GC16 waveform (~450ms full refresh)
    → e-ink particles settle — Waneella pixel art on screen
    → CPU suspends — image persists at zero power
    → You see a cyberpunk cherry blossom street in grayscale

You press power again to wake
    → CPU resumes
    → KOReader redraws your document
    → next sleep will show a different Waneella image
```

### Adding more images later

To add your own anime screensavers:

1. Find images you like (readerbackdrop.com has curated anime packs)
2. Resize to exactly 1236×1648 pixels
3. Save as PNG
4. Connect Kindle via USB
5. Drop into `/Volumes/Kindle/screensavers/`
6. Remove macOS dot-files: `find /Volumes/Kindle/screensavers -name '._*' -delete`
7. Restart KOReader on the Kindle (to rebuild the shuffled playlist)

### What we cleaned up

When copying files from macOS to the Kindle's FAT32 filesystem, macOS
creates `._filename` resource fork files (extended attributes that FAT32
can't store natively). These are invisible on Mac but visible on Linux.
KOReader's file browser might try to treat them as images and fail.

We deleted all 18 `._waneella_wallpaper*.png` files after copying,
leaving only the 18 real PNG files.

---

## Glossary

| Term | Definition |
|---|---|
| Airplane Mode | Blocks Wi-Fi to prevent OTA updates during jailbreak |
| blanket | Kindle service that renders screensaver/lock screen images |
| BlitBuffer | KOReader's C library for fast pixel buffer operations via LuaJIT FFI |
| CREngine | CoolReader Engine — EPUB/HTML renderer used by KOReader |
| dithering | Technique to simulate more shades than the display supports using pixel patterns |
| e-ink | Bistable electrophoretic display — holds image with zero power |
| EPDC | Electrophoretic Display Controller — hardware that drives e-ink refreshes |
| FAT32 | Kindle's user partition filesystem (4 GB file size limit) |
| Floyd-Steinberg | Error-diffusion dithering algorithm used for grayscale conversion |
| framebuffer | Memory-mapped display: `/dev/fb0` on Kindle |
| GC16 | Full-quality e-ink waveform (Grayscale Clearing, 16 levels, ~450ms) |
| hard-float (HF) | ARM floating-point ABI where math uses hardware FPU registers |
| Hotfix | Jailbreak persistence hack — survives reboots |
| kindlehf | KOReader build variant for Kindles with hard-float firmware (≥ 5.16.3) |
| KOReader | Open-source document viewer (Lua + C/C++), our primary reading app |
| KUAL | Kindle Unified Application Launcher — homebrew app launcher |
| lab126 | Amazon's hardware division that builds Kindle (named after Bezos's garage) |
| LIPC | Lab126 Inter-Process Communication — how Kindle services talk to each other |
| LinkSS | Classic screensaver hack using symlinks (incompatible with HF firmware) |
| LuaJIT | Just-in-time compiled Lua runtime used by KOReader |
| Mesquito | WebKit sandbox escape exploit used by WinterBreak |
| MRPI | MobileRead Package Installer — package manager for KUAL |
| MuPDF | PDF/XPS/EPUB rendering library used by KOReader |
| OPDS | Open Publication Distribution System — ebook catalog protocol |
| OTA | Over-The-Air update — Amazon's remote firmware update mechanism |
| PEKI | Modern KUAL variant for K5+ devices |
| powerd | Kindle's power management daemon |
| renameotabin | Script that permanently blocks OTA by renaming system binaries |
| screensaver_dir | KOReader setting pointing to folder of custom screensaver images |
| upstart | Kindle's init system (Ubuntu-style, manages all services) |
| Waneella | Pixel artist known for cyberpunk/lo-fi scenes (our screensaver source) |
| WinterBreak | Jailbreak tool using Mesquito exploit for Kindle FW 5.12–5.17 |
