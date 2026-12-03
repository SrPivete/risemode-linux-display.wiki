# Installation

## Requirements

- Linux with `hidraw` support (kernel 4.x or newer)
- `coretemp` (Intel) or `k10temp`/`zenpower` (AMD) loaded for real CPU temperature
- systemd (system-wide service)
- udev rule for rootless access to the display
- `usbutils` optional, for `lsusb` diagnosis

## Install (system-wide)

Installs to `/usr/bin` and uses a system-wide systemd service. Requires root.

```bash
curl -sSL https://raw.githubusercontent.com/SrPivete/risemode-linux-display/main/install.sh | sudo bash -s --
```

## From a clone

```bash
git clone https://github.com/SrPivete/risemode-linux-display
cd risemode-linux-display
sudo ./install.sh install           # system: /usr/bin + systemd service
```

## Interactive menu

```bash
curl -sSL https://raw.githubusercontent.com/SrPivete/risemode-linux-display/main/install.sh -o install.sh
sudo bash install.sh
```

The menu installs, updates, uninstalls, diagnoses, tests the display and toggles auto-start.

## Packages

Download the `.deb` or `.rpm` from the [releases page](https://github.com/SrPivete/risemode-linux-display/releases). **1.0.0 is the first stable release**; older 0.x releases remain marked as pre-releases.

### Debian/Ubuntu

```bash
sudo dpkg -i rise-mode-lcd_*.deb
sudo apt-get install -f
```

### Fedora/RHEL

```bash
sudo dnf install -y rise-mode-lcd-*.rpm
```

The packages install the binary to `/usr/bin/rise-mode-lcd-x86_64`, the udev rule and the systemd service. Log out and back in, or run `sudo udevadm trigger`, so the device is accessible without `sudo`.

## Management

```bash
./install.sh update           # update the binary and restart the service
./install.sh uninstall        # remove binary, udev rule, service and autostart
./install.sh doctor           # full diagnosis
sudo ./install.sh enable      # enable auto-start
sudo ./install.sh disable     # disable auto-start
./install.sh status           # show current state
./install.sh test 42          # send 42 C once
```


## Troubleshooting

See [Troubleshooting](Troubleshooting) for device, permission, sensor and display issues.
