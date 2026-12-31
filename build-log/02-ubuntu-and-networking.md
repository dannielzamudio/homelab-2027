# 02 - Ubuntu Server and Networking

## Creating the installer - December 27, 2026

I chose **Ubuntu Server 24.04.5 LTS** because a headless server makes the most of a dual-core CPU and has good support for NVIDIA drivers and Docker.

From my Mac, I downloaded and verified `ubuntu-24.04.5-live-server-amd64.iso` and wrote it to a 32 GB USB drive with `diskutil` and `dd`:

```bash
diskutil unmountDisk /dev/<usb-disk> && sudo dd if=/Users/<mac-user>/Downloads/ubuntu-24.04.5-live-server-amd64.iso of=/dev/r<usb-disk> bs=4m status=progress && diskutil eject /dev/<usb-disk>
```

> **Warning:** `dd` overwrites the target disk. Check which disk is the USB drive before running a command like this.

My first attempt used `if=~/Downloads/...`, which failed because the tilde doesn't expand in that position. Using the full path worked.

## BIOS and installation

I didn't have an Ethernet cable yet, and the motherboard has neither built-in Wi-Fi nor Bluetooth, so I installed Ubuntu offline.

My wireless keyboard didn't respond in time for the F8 boot menu. From the old HiveOS system, I ran:

```bash
systemctl reboot --firmware-setup
```

That restarted the machine directly into BIOS, where I turned off **Intel Rapid Storage Technology** and set the UEFI USB drive as the first boot device.

![The Ubuntu Server installer boot menu on the USB drive](../docs/photos/09-ubuntu-usb-boot-menu.jpg)

*The Ubuntu Server installer boot menu on the USB drive.*

During installation:

1. I chose the standard Ubuntu Server installation and continued without a network.
2. I left third-party driver installation for later, since I was offline.
3. I erased the entire Kingston SSD, removing HiveOS.
4. I unchecked **Set up this disk as an LVM group** so the installation could use the full drive, and left disk encryption off so the server could boot unattended.
5. I named the server **drinkbettercoffee**.
6. I selected **Install OpenSSH server**.

![Choosing the standard Ubuntu Server installation](../docs/photos/10-ubuntu-installation-type.jpg)

*Choosing the standard Ubuntu Server installation.*

![Confirming that the installer could erase the disk](../docs/photos/11-ubuntu-confirm-installation.jpg)

*Confirming that the installer could erase the disk.*

After the first boot, I logged in successfully and kept the installer USB as a recovery drive.

![First login to Ubuntu Server 24.04.5 LTS, with an incorrect system date and no internet connection](../docs/photos/12-ubuntu-first-login.jpg)

*First login to Ubuntu Server 24.04.5 LTS, with an incorrect system date and no internet connection.*

## Networking - December 29, 2026

I bought an Ethernet cable and connected the server to my router. The server still couldn't reach the internet.

The login screen displayed a stale `eth0` address left over from HiveOS, which made it look as though the network had an old static configuration. The actual interface, shown by `ip a`, was **`enp4s0`**, and it was **down** because I had skipped network setup during the offline installation. The system date was also wrong until the server got online.

![Output of ip a showing the enp4s0 Ethernet interface down](../docs/photos/13-network-interface-down.jpg)

*Output of ip a showing the enp4s0 Ethernet interface down.*

I tried writing the configuration with shell commands, but typing long commands at the server's console led to merged lines and split commands. I then used the `nano` text editor:

```bash
sudo nano /etc/netplan/01-ethernet.yaml
```

Contents of `/etc/netplan/01-ethernet.yaml`:

```yaml
network: {version: 2, ethernets: {enp4s0: {dhcp4: true}}}
```

Before saving, I caught and corrected a typo in the word `ethernets`. I saved with Ctrl+O and exited with Ctrl+X, then applied and tested the configuration:

```bash
sudo chmod 600 /etc/netplan/01-ethernet.yaml
sudo netplan apply
ping -c 3 google.com
hostname -I
```

The ping succeeded, and the router assigned the server an address through DHCP. That address is not yet reserved on the router; adding a DHCP reservation is planned.

## First SSH session and updates

From my MacBook Air, I connected over the local network:

```bash
ssh <user>@<server-ip>
```

SSH made the rest of the setup much easier because I could copy and paste commands instead of typing them at the console.

The first driver installation attempt returned **404 Not Found** errors because the package list was out of date. I refreshed the package list and finished the system updates:

![Package downloads failing with 404 Not Found because the package list was out of date](../docs/photos/16-driver-download-404.jpg)

*Package downloads failing with 404 Not Found because the package list was out of date.*

```bash
sudo apt update
sudo apt upgrade -y
```

## SSD connection problem - December 29, 2026

During the NVIDIA driver installation, Ubuntu reported a series of **input/output errors**, and the SSD disappeared from the system entirely. I powered down the server. A connection turned out to be a little loose. I reconnected the SSD, which is now on **SATA6G_3**.

On reboot, I confirmed in BIOS that SATA was in **AHCI** mode with Intel RST off, and that Ubuntu on the Kingston SSD was first in the boot order. BIOS showed January 1, 2017 again, reinforcing the suspicion that the CMOS battery needs replacement.

![BIOS after reconnecting the SSD, with Ubuntu available to boot](../docs/photos/14-bios-after-sata-fix.jpg)

*BIOS after reconnecting the SSD, with Ubuntu available to boot.*

The recovery steps were to finish configuring interrupted packages and check the drive:

```bash
sudo dpkg --configure -a
sudo apt install -y smartmontools && sudo smartctl -H -A /dev/sda
```

The SMART check showed the SSD was healthy: **99% life remaining, no bad sectors, and no connection errors**. The cause was the loose cable, not a failing drive, and the existing installation was still intact.

[← Hardware build](../hardware/01-hardware-build.md) · [README](../README.md) · [Next: Remote access →](03-remote-access-tailscale.md)
