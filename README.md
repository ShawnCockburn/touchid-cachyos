# touchid-cachyos

Touch ID for T2 MacBooks on Arch-based Linux, as one pacman package: fingerprint for `sudo`, polkit
prompts and the KDE Plasma lock screen, with the password always available.

This repository is packaging only. The work is André Eikmeyer's `t2-touchid` daemon from
[kaiT2en/KaiT2en-Fedora](https://github.com/kaiT2en/KaiT2en-Fedora), built unpatched from a pinned,
checksummed commit. Stock `fprintd`, `libfprint` and `pam_fprintd` do the rest. This project is not
affiliated with upstream.

What is different from other packagings of the same daemon:

- No install script and no pacman hook. Nothing edits `/etc/pam.d` unless you run the helper.
- The PAM helper, `t2-touchid-pam`, is safe to repeat and undoes itself exactly.
- No NetworkManager connection profile: the T2 link is brought up by a udev rule and left alone.
- It works alongside CachyOS's `chwd`, which renames the T2 network interface.

The [arch-mact2](https://github.com/NoaHimesaka1873/arch-mact2-PKGBUILDs) repository ships its own
package that is also called `t2-touchid`. Use one or the other, not both.

## Tested on

One machine. Everything else is untested, and reports are welcome.

| | |
| --- | --- |
| Hardware | MacBookPro16,4 |
| Distribution | CachyOS |
| Kernel | `linux-cachyos` 7.3.8, T2 bridge driver `t2bce` |
| Desktop | KDE Plasma 6.8.4, `plasma-login-manager` |
| Verified | `sudo`, polkit, lock screen, fresh boot, suspend and resume |

## Requirements

- A T2 Mac whose kernel exposes the T2's internal network link. This should print one interface:

  ```sh
  ip -br link | grep -i ac:de:48:00:11:22
  ```

- A finger enrolled in macOS. The daemon verifies against the T2; it never enrols.
- One macOS password login since the T2 last lost power. Ordinary reboots keep that state.
- An Arch-based system with systemd.

## Install

1. Get the package. Either download `t2-touchid-*.pkg.tar.zst` and `SHA256SUMS` from the Releases
   page and check them:

   ```sh
   sha256sum -c SHA256SUMS
   ```

   or build it from this repository (needs `rust`):

   ```sh
   makepkg -s
   ```

2. Install it and enable the daemon. This pulls `fprintd` and `libfprint` from your repositories.

   ```sh
   sudo pacman -U t2-touchid-*.pkg.tar.zst
   sudo systemctl enable kait2en-t2-touchid.service
   ```

3. **Reboot.** The T2 link only comes up cleanly when it is opened as it appears at boot (see
   [Troubleshooting](#troubleshooting)).

4. Check the daemon found your finger:

   ```sh
   journalctl -b -u kait2en-t2-touchid.service
   ```

   Expect `BiometricKit session open` and `macOS uid 501 has 1 enrolled finger(s), using it`.

5. Bind the finger to your Linux account and test it. polkit asks for your password; then touch the
   sensor when asked, usually twice.

   ```sh
   fprintd-enroll -f right-index-finger
   fprintd-verify
   ```

   Nothing is enrolled in the T2 here: this records that the identity the T2 just matched belongs
   to your account. The finger name is only a label. Repeat with another name for each further
   finger enrolled in macOS.

   **The Plasma lock screen accepts the finger from this point on.**

6. Turn it on for `sudo` and polkit. Keep a root shell open in a second terminal (`sudo -s`) until
   you have tested both the finger and the password in a fresh one.

   ```sh
   sudo t2-touchid-pam enable
   ```

   Test with `sudo -k`, then `sudo true`, and with `pkexec true`. The prompt says "swipe" because
   libfprint's virtual device reports itself as a swipe reader; a touch is what it wants.

## t2-touchid-pam

```text
t2-touchid-pam status
t2-touchid-pam enable [sudo] [polkit]
t2-touchid-pam disable [sudo] [polkit]
```

`enable` puts one line ahead of the password in the service's PAM file:

```text
-auth  sufficient  pam_fprintd.so timeout=10
```

A match is enough, anything else falls through to the unchanged password stack, and the leading `-`
makes PAM skip the line if the module is ever missing.

- **sudo:** the line is added to `/etc/pam.d/sudo`. `disable` removes it again.
- **polkit:** `/etc/pam.d/polkit-1` is created as a copy of the vendor file in `/usr/lib/pam.d` plus
  the line. `disable` removes the line, and removes the file too once it matches the vendor file
  again. While the override exists it masks later changes to the vendor file.

Running `enable` twice leaves one line, and it repairs a file that has ended up with several. The
helper touches nothing but those two files, and nothing runs it for you.

### Getting to the password

`pam_fprintd` runs before the password prompt, not beside it. To skip the finger:

- Press Esc. The daemon watches for it during a scan. In a terminal this drops straight to the
  password prompt. In a polkit dialog Esc also closes the dialog, so there you wait instead.
- Wait 10 seconds.

A wrong or badly read finger does not use up an attempt. Over SSH `pam_fprintd` steps aside by
itself.

### Lock screen and login screen

Plasma's lock screen needs no PAM change: `kscreenlocker` ships its own `kde-fingerprint` service
that already calls `pam_fprintd.so`, and the password field stays live while the sensor waits.

The login screen is deliberately not wired. `plasma-login-manager` has no fingerprint support of its
own, so it would mean putting the sensor ahead of the password in its PAM stack, and a fingerprint
login leaves KWallet locked anyway. Other desktops and lock screens are untested.

## How it fits together

1. A udev rule brings the T2's internal network interface up when it appears; the kernel assigns an
   IPv6 link-local address. NetworkManager is told to leave the interface alone.
2. `kait2en-t2-touchid.service` (root) talks to the T2 over that link and asks the Secure Enclave
   which macOS-enrolled finger is on the sensor.
3. A drop-in points `fprintd` at libfprint's virtual storage device, a socket in `/run/t2-touchid`
   (root only, mode 0700). The daemon arms the sensor only while `fprintd` has that device open,
   then reports the matched identity.
4. PAM asks `fprintd` through `pam_fprintd.so` as for any other reader.

## What the package installs

| Path | Source |
| --- | --- |
| `/usr/bin/t2-touchid` | built from the pinned upstream commit |
| `/usr/lib/systemd/system/kait2en-t2-touchid.service` | upstream `make install` |
| `/usr/lib/systemd/system/fprintd.service.d/kait2en-t2-touchid.conf` | upstream `make install` |
| `/usr/share/dbus-1/system.d/org.kait2en.TouchId.conf` | upstream `make install` |
| `/etc/kait2en/t2-touchid.conf` (kept across upgrades) | upstream `make install` |
| `/usr/lib/udev/rules.d/99-t2-services-ncm.rules` | upstream `90-t2-services-ncm.rules`, renumbered |
| `/usr/lib/NetworkManager/conf.d/10-t2-services.conf` | upstream, moved out of `/etc` |
| `/usr/bin/t2-touchid-pam` | this repository |

Two packaging choices differ from upstream, and neither touches the source:

- The udev rule is installed as `99-` instead of `90-`. udev expands `$name` when it reads the rule,
  and CachyOS's `chwd` renames the interface in `/etc/udev/rules.d/99-network-t2-ncm.rules`. At
  `90-` the command would carry the pre-rename name and only work because that name survives as an
  altname.
- The NetworkManager file goes under `/usr/lib` so that pacman owns it without writing to `/etc`.

Upstream's shared suspend service is left out: its only job is running per-feature sleep hooks, and
Touch ID has none.

## Troubleshooting

**No fingerprint prompt, and the journal says `cannot reach the sensor`.** Look at the link:

```sh
ip -br link | grep -i ac:de:48:00:11:22
```

`NO-CARRIER`, or a link that is `DOWN`, means the T2 never announced the link as connected. This
happens when the link is first opened long after boot, which is why the install ends with a reboot.
A reboot fixes it. So does rebinding the network driver, which detaches and reattaches only the T2's
network interface:

```sh
iface=$(ip -br link | awk '$3 == "ac:de:48:00:11:22" { print $1 }')
usb=$(basename "$(readlink -f "/sys/class/net/$iface/device")")
echo "$usb" | sudo tee /sys/bus/usb/drivers/cdc_ncm/unbind
echo "$usb" | sudo tee /sys/bus/usb/drivers/cdc_ncm/bind
```

If the link is `UP` and the daemon still cannot reach the sensor, check your firewall: the daemon
makes outbound TCP connections to the T2's link-local address on that interface.

**The journal says no macOS user has a finger enrolled.** Either none is, or the Secure Enclave is
still locked after the T2 lost power. Boot macOS and log in with the password once.

**The prompt waits and then asks for the password, every time.** Run `t2-touchid-pam status`. A
file with more than one fingerprint line behaves like this; `sudo t2-touchid-pam enable` repairs it.

**Several macOS users have Touch ID.** Set `T2_TOUCHID_UID` in `/etc/kait2en/t2-touchid.conf` to the
macOS user id (501 and up), then restart the service.

## Remove everything

```sh
sudo t2-touchid-pam disable
fprintd-delete "$USER"
sudo systemctl disable --now kait2en-t2-touchid.service
sudo pacman -Rns t2-touchid
```

To switch fingerprint auth off without removing anything:
`sudo systemctl mask --now kait2en-t2-touchid.service`. `fprintd` requires the daemon, so it then
has no reader and PAM goes straight to the password. Undo with `unmask` and `start`.

## Security notes

- The daemon runs as root and opens the keyboards on `seat0` through libinput so that it can see
  Esc during a scan.
- Whoever can write to the socket in `/run/t2-touchid` can authenticate, which is why it is root
  only.
- The source is pinned to one upstream commit and checked against a SHA-256. Read the upstream diff
  before moving the pin: this code decides whether you are you.
- Release packages are built by GitHub Actions from this repository and are not signed.
  `SHA256SUMS` only guards against a damaged download.

## Known limits

- Fingers are enrolled in macOS only.
- After a forced power-off or a T2 reset, Touch ID stays off until one macOS password login.
- A fingerprint unlock does not unlock KWallet.
- While the screen is locked, `fprintd` holds the device open, so the sensor stays armed.
- If the link ever fails to come back after a suspend, each prompt waits out the 10 seconds before
  the password. See [Troubleshooting](#troubleshooting).
- The unit orders itself after `network-online.target`. With no network at boot the daemon can
  start up to a minute late. Left as upstream ships it.

## Maintaining

**Moving the pin.** Set `_commit` in `PKGBUILD` to the new upstream commit, set `pkgver` (the `r`
number is `git rev-list --count <commit>` in the upstream repository), reset `pkgrel` to 1, run
`updpkgsums`, and read the upstream diff under `t2-services/t2-touchid` and `t2-services/shared`.

**Changing the packaging.** Bump `pkgrel` and run `updpkgsums`. `makepkg` runs upstream's tests and
the helper's own (`t2-touchid-pam-test`).

**Releasing.** Push a tag named `v<pkgver>-<pkgrel>`, for example `v0.1.0.r985.g6915384-2`. The
workflow builds in a clean Arch container and attaches the package to a GitHub release. It fails if
the tag does not match the version in `PKGBUILD`.

## Licence

The packaging in this repository is under the [0BSD licence](LICENSE). The daemon it builds is
GPL-3.0-or-later, copyright André Eikmeyer.
