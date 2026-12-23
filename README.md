# HSLU-VPN-arch
PulseSecure / Ivanti Secure Access Client package build for HSLU VPN on Arch Linux

## What changed in v0.0.3

- **Updated for Ivanti Secure Access Client 22.8R7** (b48847). Older installers are no longer supported.
- **No more bundled Ubuntu libraries** — the client now uses `webkit2gtk-4.1` and `libsoup3`, which Arch ships.
- **The `.zip` from the HSLU portal can be used directly**, without unpacking it first.
- **Fixed the application menu entry**, which pointed to a file that does not exist.

Thanks to [GitChuppy](https://github.com/GitChuppy) for the dependency fixes and for finding the renamed `pulseUI` ([#3](https://github.com/Toemmsen96/HSLU-VPN-Arch/pull/3)).

## Requirements

The following packages are required:
```sh
sudo pacman -S gcc-libs gnome-keyring openssl curl dbus libbsd dmidecode gtkmm3 webkit2gtk-4.1 psmisc libsoup3 nss
```

If anything is missing, `makepkg` will tell you.

## Installation

1. Clone this repo
2. Download the Linux package for HSLU VPN Ivanti Secure Access from https://softwaredownload.hslu.ch
3. Place the `.zip` (e.g. `ps-pulse-linux-22.8r7-b48847-64bit-installer.zip`), or the `.deb` it contains, into this repo folder
4. Run `makepkg -i`
5. Install any missing dependencies and repeat

If you are updating from an older version, you may need to run `makepkg -Ccf && makepkg -i`, to get a clean and updated build instead of getting the old version installed. 

## Post install

### Start the service

```sh
# one-time start
sudo systemctl start pulsesecure
# or enable at every boot
sudo systemctl enable pulsesecure
```

Verify it is running:
```sh
systemctl status pulsesecure.service
```

### Install the Chromium Embedded Browser (CEF v132)

Required for the SAML login portal. On first login the GUI will prompt you to install it — confirm with OK. If the GUI install fails, run manually:

```sh
sudo /opt/pulsesecure/bin/setup_cef.sh install
```

Verify the CEF installation:
```sh
sudo /opt/pulsesecure/bin/setup_cef.sh check_installed
```

If the CEF lib still shows `not installed`, uninstall, reboot, and reinstall:
```sh
sudo /opt/pulsesecure/bin/setup_cef.sh uninstall
# reboot, then:
sudo /opt/pulsesecure/bin/setup_cef.sh install
```

### Test the UI

```sh
/opt/pulsesecure/bin/pulseUI
```

> **Note:** `pulseUI` requires the `pulsesecure` service to be running, otherwise it will fail with DBus errors. Start the service first.

## Connect

Open the **Ivanti Secure Access Client** application and add a new connection:

| Field | HSLU                 | PHLU                 | PHSZ                      |
|-------|----------------------|----------------------|---------------------------|
| Name  | HSLU                 | PHLU                 | PHSZ                      |
| URL   | https://vpn.hslu.ch/ | https://vpn.phlu.ch/ | https://vpn.phsz.ch/2026/ |

Click **Add**, then **Connect**. Enter your user ID, password, and confirm MFA.

To disconnect, click **Disconnect** on the connection entry.

### Login window does not appear

If the connection aborts after "Checking Compliance", the CEF browser profile may still be locked from an earlier session. Remove the lock and try again:

```sh
killall cefSubProcess
rm -f ~/.pulsesecure/cef/Singleton{Cookie,Lock,Socket}
```
