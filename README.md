# Dell-Latitude-5531-fprint-arch-linux
Sensor: 0a5c:5843 Broadcom Corp. BCM58200 ControlVault 3 with GF5288 sensor
Tested on: Arch Linux, GNOME

Step 1: Install base dependencies
bashsudo pacman -S --needed fprintd git meson ninja base-devel glib2-devel \
    gobject-introspection libgudev libgusb nss pixman

Step 2: Build libfprint-tod-git pinned to 1.94.8
The broadcom driver binary requires exactly the 1.94.8 TOD ABI. Newer versions break it.
bashgit clone https://aur.archlinux.org/libfprint-tod-git.git
cd libfprint-tod-git
Open PKGBUILD and make two changes:
Change the source to pin to the v1.94.8+tod1 tag. Find the source= line and change #branch=tod to #tag=v1.94.8+tod1:
source=("libfprint::git+https://gitlab.freedesktop.org/3v1n0/libfprint.git#tag=v1.94.8+tod1")
Add meson flags to the build() function. Find the arch-meson line and add the two flags:
bashbuild() {
  arch-meson $_pkgdirname build -D introspection=false -D doc=false
  ninja -C build
}
Then build and install (it will replace the stock libfprint):
bashmakepkg -si
If you get a conflict with libfprint-tod-debug:
bashsudo pacman -R libfprint-tod-debug
makepkg -si

Step 3: Install the Broadcom driver
bashcd ~
git clone https://aur.archlinux.org/libfprint-2-tod1-broadcom.git
cd libfprint-2-tod1-broadcom
Open PKGBUILD and find the source= line. Pin it to the last known working commit by replacing #branch=upstream with:
#commit=7ee01c0cb5d04432f978f21b843428bfb04f00c4
Build and install:
bashmakepkg -si

Step 4: Fix the udev rule for Arch
Arch doesn't have a plugdev group. Replace it with uaccess:
bashsudo sed -i 's/GROUP="plugdev"/TAG+="uaccess"/g' \
    /usr/lib/udev/rules.d/60-libfprint-2-device-broadcom.rules
sudo udevadm control --reload
sudo udevadm trigger

Step 5: Keep fprintd alive
By default fprintd shuts down after a timeout which causes auth failures. Override it:
bashsudo mkdir -p /etc/systemd/system/fprintd.service.d
sudo tee /etc/systemd/system/fprintd.service.d/override.conf << 'EOF'
[Service]
ExecStart=
ExecStart=/usr/lib/fprintd --no-timeout
EOF
sudo systemctl daemon-reload
sudo systemctl restart fprintd

Step 6: Verify the device initializes
bashsudo journalctl -u fprintd --since "1 minute ago"
You should see lines like this with no "unspecified error" at the end:
Citadel A0 CID7 Chip Found....
Sensor firmware versions in file and on device match
Started Fingerprint Authentication Daemon.
If you still see "unspecified error", the driver .so may have been removed by the libfprint-tod-git install. Reinstall it:
bashcd ~/libfprint-2-tod1-broadcom
makepkg -si
sudo systemctl restart fprintd

Step 7: Enroll your fingerprint
bashfprintd-enroll
Place and lift your finger several times as prompted. To enroll additional fingers:
bashfprintd-enroll -f left-index-finger
Available finger names: right-thumb, right-index-finger, right-middle-finger, right-ring-finger, right-little-finger, and the same for left-.

Step 8: Configure PAM
Edit /etc/pam.d/system-auth and add this line before the auth required pam_unix.so line:
auth      sufficient  pam_fprintd.so
It should look something like:
auth      sufficient  pam_fprintd.so
auth      required    pam_unix.so ...
This enables fingerprint auth for sudo, the GNOME lock screen, and GDM login.

Step 9: Prevent accidental upgrades breaking things
Lock the pinned libfprint-tod-git version in /etc/pacman.conf:
IgnorePkg = libfprint-tod-git

Step 10: Clean up
bashrm -rf ~/libfprint-2-tod1-broadcom ~/libfprint-tod-git

Notes

After suspend, the ControlVault 3 sometimes disappears from USB. A full shutdown and cold boot (not reboot) recovers it — this is a hardware-level quirk, not fixable in software.
If a system update breaks things, the most likely cause is libfprint-tod-git being upgraded past 1.94.8. Re-pin it using the steps in Step 2.
Order matters: always install libfprint-tod-git first, then the broadcom driver on top. Installing the broadcom driver first will have its .so wiped when libfprint-tod-git installs.
