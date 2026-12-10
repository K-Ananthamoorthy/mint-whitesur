# Linux Mint → macOS-style Setup (Nvidia + WhiteSur)

A complete guide to finishing a fresh Linux Mint (Cinnamon) install, setting up Nvidia graphics properly, and transforming the desktop into a full macOS-style look with the WhiteSur theme — including the pieces people usually forget (dock, cursors, panel layout, wallpaper, fonts).

---

## Table of Contents
1. [Finishing the Mint Setup](#1-finishing-the-mint-setup)
2. [Nvidia Driver Setup](#2-nvidia-driver-setup)
3. [WhiteSur GTK Theme](#3-whitesur-gtk-theme)
4. [WhiteSur Icon Theme + Cursors](#4-whitesur-icon-theme--cursors)
5. [Plank Dock (the macOS dock)](#5-plank-dock-the-macos-dock)
6. [Panel Layout (macOS-style top bar)](#6-panel-layout-macos-style-top-bar)
7. [Wallpaper](#7-wallpaper)
8. [Fonts](#8-fonts)
9. [Final Checklist](#9-final-checklist)

---

## 1. Finishing the Mint Setup

First thing after install, update everything:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install git curl -y
```

Open **"Update Manager"** from the menu too (GUI) and apply any kernel/driver updates it flags — reboot if it asks.

---

## 2. Nvidia Driver Setup

1. Open **"Driver Manager"** from the Mint menu (preinstalled GUI tool)
2. It scans your GPU and lists available Nvidia driver versions
3. Select the **recommended** one (usually marked) → **Apply Changes**
4. Reboot when it finishes

No manual `.run` file installation needed — Mint's repos carry tested, working driver packages. After reboot, confirm it's active:
```bash
nvidia-smi
```
This should print your GPU name, driver version, and usage stats. If it errors, reboot once more — sometimes the driver needs a second boot to fully initialize.

---

## 3. WhiteSur GTK Theme

[WhiteSur GTK Theme](https://github.com/vinceliuice/WhiteSur-gtk-theme) (MIT licensed, actively maintained) gives Cinnamon a macOS Big Sur/Monterey look: translucent blur, traffic-light window buttons, macOS-style file manager chrome, rounded corners.

```bash
git clone https://github.com/vinceliuice/WhiteSur-gtk-theme.git --depth=1
cd WhiteSur-gtk-theme
./install.sh
cd ..
```

This installs several variants into `~/.themes/` (light/dark, different accent colors — blue, purple, pink, red, orange, yellow, green, grey).

**Apply it:** Menu → Preferences → **Themes** → set **Window Borders**, **Controls**, and **Desktop** categories all to **WhiteSur** (pick the dark or light variant you prefer).

**Safe/reversible:** installs only into your home folder (`~/.themes`), nothing system-level. Uninstall anytime with:
```bash
./install.sh -r
```

---

## 4. WhiteSur Icon Theme + Cursors

```bash
git clone https://github.com/vinceliuice/WhiteSur-icon-theme.git --depth=1
cd WhiteSur-icon-theme
./install.sh
cd ..
```

This installs the matching macOS-style folder/app icons **and** a matching cursor theme into `~/.icons/`.

**Apply it:** Menu → Preferences → Themes → set **Icons** to **WhiteSur**, and set **Mouse Pointer** to the WhiteSur cursor variant that got installed alongside it.

---

## 5. Plank Dock (the macOS dock)

Cinnamon doesn't have a built-in dock — Plank adds the bottom app-dock you see in macOS.

```bash
sudo apt install plank -y
```

**Start it:**
```bash
plank &
```

**Make it match WhiteSur's style:** right-click the dock → **Preferences** → under "Appearance" pick a transparent/glass theme if available, or install the WhiteSur Plank theme specifically:
```bash
cd WhiteSur-gtk-theme
./tweaks.sh -p
```
(this installs a Plank theme preset matching WhiteSur, selectable via Plank's own preferences dialog)

**Make it start automatically every login:**
- Menu → Preferences → **Startup Applications** → click **Add**
- Name: `Plank`, Command: `plank`
- Save

---

## 6. Panel Layout (macOS-style top bar)

To make Cinnamon's top panel feel like macOS's menu bar (with the dock handling app-launching instead):

1. Right-click the panel → **Panel settings**
2. Keep it at the **top** (default position) — this becomes your macOS-style menu bar
3. Consider removing the bottom taskbar/window-list panel if you have one, since Plank now handles app switching/launching — Menu → **Panel** → remove the second panel if present, or set it to auto-hide
4. Optional: right-click panel → add/remove applets so only the essentials show (clock, sound, network, battery) — mirrors the clean macOS top-right cluster

---

## 7. Wallpaper

For the full effect, grab an actual macOS wallpaper (Big Sur/Monterey/Sonoma style gradients). Search "macOS Big Sur wallpaper 4K" or use any of the official Apple wallpapers (freely available as desktop backgrounds) — set via Mint's own **Backgrounds** settings (right-click desktop → Change Background).

---

## 8. Fonts

macOS uses San Francisco (SF Pro), which isn't freely redistributable, but close alternatives work well:

```bash
sudo apt install fonts-inter -y
```

Then: Menu → Preferences → **Fonts** (Cinnamon Settings) → set the default/document/desktop font to **Inter** — it's one of the closest free lookalikes to SF Pro.

---

## 9. Final Checklist

- [ ] Nvidia driver installed and confirmed via `nvidia-smi`
- [ ] WhiteSur GTK theme applied (Window Borders + Controls + Desktop)
- [ ] WhiteSur icon theme applied
- [ ] WhiteSur cursor theme applied
- [ ] Plank installed, themed, and set to auto-start
- [ ] Panel layout simplified (top bar only, Plank handles the dock role)
- [ ] macOS-style wallpaper set
- [ ] Inter (or similar) font set as default

Once all of these are done, reboot once — Cinnamon applies some panel/theme changes more cleanly after a fresh session restart.
