# Fingerprint Reader Setup on Dell Latitude 5531 (Broadcom BCM58200) — Arch Linux

> **Sensor:** `0a5c:5843` Broadcom Corp. BCM58200 ControlVault 3 with GF5288 sensor  
> **Tested on:** Arch Linux with GNOME

---

## Background

The BCM58200 ControlVault 3 requires a proprietary TOD (Touch-On-Device) driver from Dell's Ubuntu repository. On Arch, this is tricky because:

- The driver binary was compiled against libfprint **1.94.8 TOD ABI** — newer versions break it
- Arch's stock `libfprint` doesn't include TOD support at all
- The AUR packages for both components have known breakages that require manual fixes

This guide documents exactly what works.

---

## Prerequisites

```bash
sudo pacman -S --needed fprintd git meson ninja base-devel glib2-devel \
    gobject-introspection libgudev libgusb nss pixman
```

---

## Step 1 — Build libfprint-tod pinned to 1.94.8

> ⚠️ The broadcom driver binary requires **exactly** the 1.94.8 TOD ABI. Versions 1.95.0+ break it with a `G_IS_TASK` assertion failure.

```bash
git clone https://aur.archlinux.org/libfprint-tod-git.git
cd libfprint-tod-git
```

Open `PKGBUILD` and make two edits:

**1. Pin the source to the `v1.94.8+tod1` tag** — find the `source=` line and change `#branch=tod` to `#tag=v1.94.8+tod1`:

```bash
source=("libfprint::git+https://gitlab.freedesktop.org/3v1n0/libfprint.git#tag=v1.94.8+tod1")
```

**2. Add meson flags to `build()`** to work around a Python 3.12 `distutils` removal:

```bash
build() {
  arch-meson $_pkgdirname build -D introspection=false -D doc=false
  ninja -C build
}
```

Build and install (this replaces the stock `libfprint`):

```bash
makepkg -si
```

If you get a conflict error about `libfprint-tod-debug`:

```bash
sudo pacman -R libfprint-tod-debug
makepkg -si
```

---

## Step 2 — Install the Broadcom driver

```bash
cd ~
git clone https://aur.archlinux.org/libfprint-2-tod1-broadcom.git
cd libfprint-2-tod1-broadcom
```

Open `PKGBUILD` and find the `source=` line. Pin it to the last known working commit by replacing `#branch=upstream` with:
#commit=7ee01c0cb5d04432f978f21b843428bfb04f00c4

Build and install:

```bash
makepkg -si
```

> ⚠️ **Order matters.** Always install `libfprint-tod-git` first, then the broadcom driver on top. If you install the broadcom driver first, its `.so` will be wiped when libfprint-tod-git installs.

---

## Step 3 — Fix the udev rule

Arch doesn't have a `plugdev` group. Replace it with `uaccess`:

```bash
sudo sed -i 's/GROUP="plugdev"/TAG+="uaccess"/g' \
    /usr/lib/udev/rules.d/60-libfprint-2-device-broadcom.rules
sudo udevadm control --reload
sudo udevadm trigger
```

---

## Step 4 — Keep fprintd alive

By default fprintd shuts down after a timeout, causing auth failures. Override it:

```bash
sudo mkdir -p /etc/systemd/system/fprintd.service.d
sudo tee /etc/systemd/system/fprintd.service.d/override.conf << 'EOF'
[Service]
ExecStart=
ExecStart=/usr/lib/fprintd --no-timeout
EOF
sudo systemctl daemon-reload
sudo systemctl restart fprintd
```

---

## Step 5 — Verify the device initializes

```bash
sudo journalctl -u fprintd --since "1 minute ago"
```

You should see the following with **no** "unspecified error" at the end:
Citadel A0 CID7 Chip Found....
Sensor firmware versions in file and on device match
Started Fingerprint Authentication Daemon.

If you still see `Ignoring device due to initialization error: An unspecified error occurred!`, the broadcom `.so` was likely wiped by the libfprint-tod-git install. Fix it by reinstalling:

```bash
cd ~/libfprint-2-tod1-broadcom
makepkg -si
sudo systemctl restart fprintd
```

---

## Step 6 — Enroll your fingerprint

```bash
fprintd-enroll
```

Place and lift your finger several times as prompted. To enroll additional fingers:

```bash
fprintd-enroll -f left-index-finger
```

<details>
<summary>Available finger names</summary>

- `right-thumb`
- `right-index-finger`
- `right-middle-finger`
- `right-ring-finger`
- `right-little-finger`
- `left-thumb`
- `left-index-finger`
- `left-middle-finger`
- `left-ring-finger`
- `left-little-finger`

</details>

---

## Step 7 — Configure PAM

Edit `/etc/pam.d/system-auth` and add this line **before** the `auth required pam_unix.so` line:
auth      sufficient  pam_fprintd.so

Result:
auth      sufficient  pam_fprintd.so
auth      required    pam_unix.so ...

This enables fingerprint authentication for sudo, the GNOME lock screen, and GDM login.

---

## Step 8 — Prevent accidental upgrades

Lock the pinned version in `/etc/pacman.conf` to prevent a future `yay -Syu` from upgrading libfprint-tod past 1.94.8 and breaking everything:

```ini
IgnorePkg = libfprint-tod-git
```

---

## Step 9 — Clean up

```bash
rm -rf ~/libfprint-2-tod1-broadcom ~/libfprint-tod-git
```

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Ignoring device due to initialization error` | libfprint-tod version mismatch (≥1.95.0) | Rebuild libfprint-tod-git pinned to `v1.94.8+tod1` |
| `No such file or directory` for broadcom `.so` | libfprint-tod-git install wiped it | Reinstall `libfprint-2-tod1-broadcom` after libfprint-tod-git |
| `ninja: invalid option -- 'D'` | `-D` flags placed on `ninja` line instead of `arch-meson` line | Move flags to `arch-meson` call in `build()` |
| `Could not resolve all dependencies: libfprint-tod` | Stock libfprint installed instead of TOD version | Install `libfprint-tod-git` first |
| Fingerprint stops working after suspend | ControlVault 3 hardware bug | Full shutdown + cold boot (not reboot) |
| Fingerprint stops working after `yay -Syu` | libfprint-tod-git upgraded past 1.94.8 | Add `IgnorePkg = libfprint-tod-git` to `/etc/pacman.conf` |

---

## Notes

- After suspend, the ControlVault 3 sometimes disappears from USB. A full **shutdown and cold boot** (not reboot) is the only recovery — this is a hardware-level quirk with no software fix.
- This guide was tested on **Arch Linux with GNOME** on a Dell Latitude 5531. It should also apply to other Dell Latitude/Precision models with the same `0a5c:5843` sensor (5530, 5430, 7330, etc.).
- The driver is proprietary and sourced from Dell's Ubuntu OEM repository via Launchpad.hen libfprint-tod-git installs.
