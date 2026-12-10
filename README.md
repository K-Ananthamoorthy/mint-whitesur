# Windows + Linux Mint Dual-Boot & WiFi Auditing Setup Guide

A complete, battle-tested walkthrough for dual-booting Linux Mint alongside Windows on a laptop with an **Nvidia Optimus (Intel + Nvidia) GPU** and a **Windows Dynamic Disk** gotcha — plus setting up WiFi security auditing tools and a macOS-style desktop theme.

> ⚠️ **Legal note:** WiFi auditing tools (aircrack-ng, mdk4, Airgorah) are for testing networks **you own or have explicit permission to test**. Deauthing or cracking networks you don't own is illegal in most countries, regardless of success.

---

## Table of Contents
1. [About Airgorah (WiFi Auditing Tool)](#1-about-airgorah-wifi-auditing-tool)
2. [Disk Cleanup Before Dual-Boot](#2-disk-cleanup-before-dual-boot)
3. [The Dynamic Disk Gotcha (Important!)](#3-the-dynamic-disk-gotcha-important)
4. [Creating the Partition for Linux](#4-creating-the-partition-for-linux)
5. [Ventoy — Multi-ISO USB Boot](#5-ventoy--multi-iso-usb-boot)
6. [Choosing a Distro](#6-choosing-a-distro)
7. [Installing Linux Mint](#7-installing-linux-mint)
8. [BIOS, Secure Boot & Boot Order (Lenovo)](#8-bios-secure-boot--boot-order-lenovo)
9. [Why Windows Keeps Asking to Reset Your PIN](#9-why-windows-keeps-asking-to-reset-your-pin)
10. [Nvidia Driver Setup in Mint](#10-nvidia-driver-setup-in-mint)
11. [WhiteSur Theme — Make Linux Look Like macOS](#11-whitesur-theme--make-linux-look-like-macos)
12. [Installing WiFi Auditing Tools](#12-installing-wifi-auditing-tools)

---

## 1. About Airgorah (WiFi Auditing Tool)

[Airgorah](https://github.com/martin-olivier/airgorah) is a Rust/GTK4 WiFi security auditing GUI for Linux. It wraps the `aircrack-ng` toolkit to:
- Scan nearby WiFi networks and connected clients
- Perform deauthentication attacks (kicks a device off a network to force a reconnect)
- Capture WPA handshakes/PMKIDs
- Crack passwords from captured handshakes (wordlist or brute-force, done **offline**)

**What it does NOT do:** it does not bypass or "hack into" a network without the actual password. It only recovers a password that is *weak enough* to guess via dictionary/brute-force against a captured handshake. Strong random passwords (12+ chars) are practically uncrackable this way. WPA3 networks aren't vulnerable to this specific technique (uses SAE instead of a crackable 4-way handshake).

Supported distros (per the [Airgorah wiki](https://github.com/martin-olivier/airgorah/wiki/Installation)): Ubuntu, Kali, Parrot OS, Pop!_OS, Linux Mint (Debian-family), Fedora/CentOS/Oracle (RedHat-family), Manjaro/EndeavourOS/Artix (Arch-family).

---

## 2. Disk Cleanup Before Dual-Boot

Before carving out space for Linux, it's worth clearing safe-to-delete cache/junk first:

| Safe to clear | Command / Location |
|---|---|
| npm cache | `npm cache clean --force` |
| pnpm store | `pnpm store prune` |
| uv (Python) cache | `uv cache clean` |
| Go build cache | `go clean -cache` |
| Docker unused images/containers | `docker system prune -a --volumes` (⚠️ review first with `docker images`) |
| Windows Temp | `%LOCALAPPDATA%\Temp` |
| Recycle Bin | Empty it |
| Hibernation file | `powercfg /hibernate off` (as **Administrator**) — frees the multi-GB `hiberfil.sys` |
| NVIDIA shader cache | `%LOCALAPPDATA%\NVIDIA\DXCache` / `GLCache` — regenerates automatically |
| Flutter/Dart cache (if unused) | `%LOCALAPPDATA%\.dartServer`, `%LOCALAPPDATA%\Pub` |
| Leftover installer temp | `%LOCALAPPDATA%\SquirrelTemp` |

**Leave alone:** `WinSxS` (Windows component store), `pagefile.sys`, installed `Program Files`, Android SDK `Sdk` folder if you use Android Studio, `AppData\Local\Packages` (Windows Store app sandboxes).

**Tip:** Windows PowerShell's `Get-ChildItem -Recurse | Measure-Object` is painfully slow on folders with huge file counts (browser caches, node_modules). Use `robocopy <path> NUL /L /S /NFL /NDL /NJH /BYTES` instead — it's dramatically faster for just counting sizes.

---

## 3. The Dynamic Disk Gotcha (Important!)

If you have a **second physical disk** you want to use for Linux, check whether it's a **Basic** or **Dynamic** disk first — this bit us hard during setup.

- **Basic disk**: the normal, universal disk type. Partitions are written directly into the real GPT partition table — readable by Windows, Linux, anything.
- **Dynamic disk**: a Windows-only proprietary layer. The disk shows as *one giant GPT partition* to any non-Windows tool, while Windows tracks the "real" volume boundaries in a private database (LDM) invisible to everyone else.

**The trap:** shrinking a volume on a Dynamic disk in Windows Disk Management *looks* like it creates free space — but the underlying GPT partition table doesn't actually change size. A Linux installer reading the raw partition table sees **one giant unrecognized partition**, not real free space. If you try to "fix" that in the installer, you risk deleting the entire partition — wiping ALL data on that disk, not just the part you wanted to free.

**Check if your disk is Dynamic:**
```powershell
Get-Disk | Format-Table   # Dynamic disks won't even show up here in some Windows versions!
```
A clearer check via WMI (works regardless of disk type):
```powershell
Get-CimInstance Win32_DiskPartition | Select-Object DiskIndex, Index, Size, Type
```
If you see entries like `GPT: Logical Disk Manager Data` / `GPT: Logical Disk Manager Metadata`, that disk is Dynamic.

**The free, built-in fix (no paid tools needed):**
1. **Back up any data on that disk** (check actual usage — it might be much less than the drive's listed size!)
2. In Disk Management, **delete the volume** on that disk entirely (right-click → Delete Volume)
3. Once the disk has **zero volumes**, Windows **automatically reverts it to Basic** — no manual "Convert to Basic" step needed in modern Windows
4. Now create a new partition sized to leave your desired amount **unallocated** for Linux — this unallocated space is now real, GPT-level free space that any installer can use

> Paid tools like MiniTool Partition Wizard (free tier) and AOMEI Partition Assistant (Standard/free tier) explicitly **gate "Convert Dynamic to Basic" behind their paid Pro editions** — don't bother downloading them for this. If your disk's actual data usage is small, the native delete-and-recreate method above is completely free and arguably simpler.

---

## 4. Creating the Partition for Linux

Once your target disk is a clean Basic GPT disk with unallocated space:

1. In Disk Management, right-click the **unallocated space** → **New Simple Volume**
2. Set the size to *less* than the max — e.g. if you have 931GB free and want to reserve 200GB for Linux, create a volume of `731GB` (not the full amount)
3. Format the new volume as NTFS, assign a drive letter — this is your Windows-visible data partition
4. The remaining chunk stays **unallocated** — leave it alone, don't format or assign it. The Linux installer will claim it later.

---

## 5. Ventoy — Multi-ISO USB Boot

[Ventoy](https://www.ventoy.net/) turns a single USB stick into a multi-boot launcher. Install it once on a USB drive, then just **drag-and-drop `.iso` files onto it** — no re-flashing per distro. On boot, Ventoy shows a menu of every ISO on the stick.

- Main partition (exFAT, labeled `Ventoy`): drop your `.iso` files here directly
- Small `VTOYEFI` partition: Ventoy's own bootloader — don't touch it

To swap distros, just delete the old `.iso` and copy a new one on — that's it.

---

## 6. Choosing a Distro

All of these are confirmed-compatible with Airgorah / standard WiFi auditing tools (all just need `apt install aircrack-ng mdk4`):

| Distro | Best for |
|---|---|
| **Kali Linux** | Security tools preinstalled, purpose-built for pentesting |
| **Parrot OS (Security Edition)** | Same tool catalog as Kali, arguably more polished/stable as daily driver |
| **Ubuntu** | Best general daily-driver, huge community support |
| **Linux Mint** | Most recommended "just works" distro, very stable, great community |
| **Zorin OS** | Ubuntu-based, has a built-in macOS-style layout option |
| **elementary OS** | Most iOS/macOS-like out of the box (Pantheon desktop), smaller community |
| **Deepin OS** | Closest visual clone of macOS (dock + Control Center), Debian-based |

**Recommendation used in this guide:** Linux Mint (Cinnamon Edition) + the WhiteSur theme — gives you Mint's stability/community support with a macOS-like skin on top. Best of both worlds.

---

## 7. Installing Linux Mint

1. Download the Cinnamon Edition ISO from [linuxmint.com/download.php](https://linuxmint.com/download.php)
2. Copy it onto your Ventoy USB stick
3. **Disable Windows Fast Startup first** (Settings → Power → "Choose what the power buttons do" → uncheck Fast Startup) — prevents filesystem state issues
4. Boot from the USB (see BIOS section below), select the Mint ISO from Ventoy's menu
5. On the live desktop, double-click **"Install Linux Mint"**
6. Language → Keyboard → tick "Install multimedia codecs" → Next
7. **Installation type → "Something Else"** (manual partitioning) — do NOT use the automatic "alongside Windows" option if you pre-made a specific partition
8. Select the unallocated space → `+` → create:
   - Root: Ext4, mount point `/`, most of the space
   - Swap (optional): remaining space, "swap area"
9. **Bootloader device**: make sure it targets the disk with your Windows EFI partition (not the second disk) so GRUB installs correctly and detects Windows automatically
10. Install Now → confirm → set timezone, username/password → finish → restart, remove USB

> **Nvidia Optimus live-boot tip:** if the live USB shows a black screen or freezes at the splash, press `e` at Mint's boot menu, find the `quiet splash` line, add ` nomodeset` after it, then boot with `F10`/`Ctrl+X`. Fix this permanently after install via the real Nvidia driver (see section 10).

---

## 8. BIOS, Secure Boot & Boot Order (Lenovo)

**Keys (Lenovo IdeaPad Gaming and similar):**
- Boot menu (one-time USB boot): `F12` (or `Fn+F12`)
- BIOS setup: `F2` (or `Fn+F2`)
- If neither responds: use the pinhole **Novo button** near the power button

**If you get "Security Violation" booting the USB:** your Secure Boot is On and the Ventoy stick (or its current version) isn't configured for Secure Boot support. Fix:
1. Enter BIOS (`F2`)
2. Security tab → **Secure Boot**
3. If greyed out: first set a **Supervisor Password** (Security tab), then Secure Boot becomes toggleable
4. Set Secure Boot to **Disabled**
5. Some Lenovo BIOS also need "OS Optimized Defaults" switched to **"Other OS"** before Secure Boot can be disabled
6. Save & Exit (`F10`)

**Boot order — this is the one that actually matters for daily dual-booting:**
- **Windows Boot Manager first** → every boot goes straight to Windows, no menu at all. You'd have to manually hit F12 every time to choose Linux.
- **GRUB/Linux entry first** (usually labeled `ubuntu` in the BIOS list) → every boot shows GRUB's own menu, listing both Windows and Linux Mint, with a ~10 second timeout that auto-boots the default (usually the newest-installed OS).

**→ Put the Linux/GRUB entry first in boot order if you want a real choice every time you power on.**

---

## 9. Why Windows Keeps Asking to Reset Your PIN

This is expected security behavior, not a bug. Windows Hello PIN is cryptographically bound to your **TPM's record of the trusted boot state** (Measured Boot) — which bootloader ran, Secure Boot status, etc.

Any of these will invalidate your PIN and force a password + PIN reset:
- Toggling Secure Boot on/off
- Installing a new bootloader (GRUB) into the chain
- Changing BIOS boot order in a way that alters the trusted chain

**This settles down once your configuration stops changing.** Picking different OSes from the GRUB menu day-to-day does **not** re-trigger this — only actual BIOS/bootloader-level changes do. Expect one PIN reset per actual configuration change, then it stops.

---

## 10. Nvidia Driver Setup in Mint

1. Open **"Driver Manager"** from the Mint menu (preinstalled GUI tool)
2. It scans and lists available Nvidia driver versions for your GPU
3. Select the recommended one → Apply Changes → reboot

No manual `.run` file installation needed — Mint's repos carry tested driver packages.

---

## 11. WhiteSur Theme — Make Linux Look Like macOS

[WhiteSur GTK Theme](https://github.com/vinceliuice/WhiteSur-gtk-theme) (MIT licensed, actively maintained) gives Linux a macOS Big Sur/Monterey look: dock, traffic-light window buttons, translucent blur, macOS-style file manager chrome.

```bash
sudo apt update
sudo apt install git -y

# GTK theme
git clone https://github.com/vinceliuice/WhiteSur-gtk-theme.git --depth=1
cd WhiteSur-gtk-theme
./install.sh

# Icon theme
cd ~
git clone https://github.com/vinceliuice/WhiteSur-icon-theme.git --depth=1
cd WhiteSur-icon-theme
./install.sh

# Dock
sudo apt install plank -y
```

**Apply it:** Menu → Preferences → Themes → select WhiteSur for window borders/icons/controls. Launch `plank` for the dock, and add it to **Startup Applications** so it runs on login.

**Why it's safe:** the theme/icons install only into `~/.themes` and `~/.icons` (your home folder, not system files) — fully reversible with `./install.sh -r`. Plank is a normal app from the standard repos. (Skip the optional GDM login-theme and Firefox-theme steps from the repo's README unless you specifically want them — more system reach for less benefit.)

---

## 12. Installing WiFi Auditing Tools

```bash
sudo apt install aircrack-ng mdk4 -y
```

**Optionally, install Airgorah itself** (GUI wrapper) — check the [latest release](https://github.com/martin-olivier/airgorah/releases/latest) for the current version number:
```bash
wget https://github.com/martin-olivier/airgorah/releases/latest/download/airgorah_<version>_amd64.deb
sudo apt install ./airgorah_<version>_amd64.deb
```

Remember: only test networks you own or have explicit permission to test.

---

*Guide compiled from a real dual-boot setup session — every step here was actually hit and solved, including the Dynamic Disk gotcha, Secure Boot violation, and the PIN-reset confusion.*
