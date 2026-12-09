# Migrating a UGREEN NAS from UGOS to Debian 13 (Trixie)

You can migrate your UGREEN NAS (such as the DXP8800 Plus) to **Debian 13 (Trixie)** while preserving your existing 8-drive EXT4 storage array, provided you inspect the underlying RAID structure via SSH first and install Debian onto a separate internal NVMe drive rather than overwriting the stock UGOS boot drive.

---

### 1. Inspect Your Storage Array via SSH (Before Shutting Down)
UGOS is Debian-based and typically uses standard Linux `mdadm` (software RAID) with LVM and EXT4 on top. Because you already have SSH access, record the exact layout of your 8×20TB array so you can cleanly reassemble and mount it under Debian 13.

* **Verify RAID and LVM status.** Run `cat /proc/mdstat`, `sudo mdadm --detail /dev/md*`, and `sudo lsblk -f` to see how the 8 disks are grouped and note the exact UUIDs of your EXT4 filesystems.
* **Save RAID configuration.** Copy the output of `sudo mdadm --detail --scan` to an external location so you can add it to `/etc/mdadm/mdadm.conf` on your new Debian system.
* **Back up UGOS network and share settings.** Save copies of `/etc/fstab`, `/etc/samba/smb.conf` (or UGOS Samba configs), and any Docker compose files from your system drive.
* **Physically unplug or unseat the 8 drives during installation.** Once you shut down the NAS, slide the 8×20TB drives out by a couple of inches so they are disconnected from the backplane. This completely prevents the Debian installer from accidentally formatting or modifying your data pool.

---

### 2. Preserve Stock UGOS & Prepare the BIOS
UGREEN does not host public ISO installers for UGOS on its website, so preserving the factory OS drive is the safest approach.

* **Use a dedicated M.2 NVMe SSD for Debian 13.** Leave the factory UGOS boot drive (internal eMMC or factory NVMe, depending on your specific model) untouched, or clone it first with a tool like Clonezilla or Macrium Rescue Media. Install your own M.2 NVMe SSD into one of the internal NVMe slots to act as the Debian 13 system drive.
* **Enter the BIOS/UEFI.** Connect a monitor via HDMI and a USB keyboard. Power on the NAS and repeatedly press **Ctrl + F12** (or **Ctrl + F2**) to access the boot menu and BIOS setup.
* **Disable the Hardware Watchdog.** Go to the **Advanced** tab, find **Watchdog Settings** (or Watchdog Control), and set it to **Disabled**. If left enabled, the hardware watchdog will force-reboot your NAS every 3 minutes when it does not detect UGOS running.
* **Disable the eMMC controller (if applicable).** On models that boot UGOS from onboard eMMC, the [Debian Wiki](https://debian.org) notes that disabling the eMMC controller in BIOS prevents the system from accidentally booting back into the UGREEN recovery/installer partition while keeping it intact.

---

### 3. Install Debian 13 (Trixie)
* **Create the installation media.** Download the official Debian 13 (`trixie`) `amd64` netinst ISO from the [Debian Website](https://debian.org) and write it to a USB flash drive using Rufus, BalenaEtcher, or `dd`.
* **Boot and install.** Insert the USB stick, boot the NAS, press **Ctrl + F12**, and select your USB drive. If the HDMI screen goes blank during graphical boot, highlight the installer option, press `e`, and add `nomodeset` to the `linux` kernel line.
* **Force UEFI installation.** When partitioning your target M.2 NVMe SSD, ensure you install in UEFI mode. If prompted by the installer, choose **"Force UEFI installation: Yes"** so the NAS BIOS recognizes the new bootloader.
* **Select minimal server packages.** During software selection (`tasksel`), uncheck any desktop environment and select only **SSH server** and **standard system utilities**.

---

### 4. Reconnect and Mount Your 8×20TB EXT4 Pool
Once Debian 13 boots cleanly and you can log in over SSH:

* **Install storage and firmware utilities.** Run the following commands to install RAID/LVM tools, non-free Intel hardware firmware (for iGPU transcoding and 10GbE NICs), and LED/fan control tools:
  ```bash
  sudo apt update
  sudo apt install mdadm lvm2 firmware-misc-nonfree intel-microcode lm-sensors
  ```
* **Re-insert the 8×20TB drives.** Power down the NAS, push all 8 drives back into their original bays, and power the system back on.
* **Assemble and verify the array.** Run `sudo mdadm --assemble --scan` (and `sudo vgchange -ay` if UGOS used LVM on top of `mdadm`). Check `lsblk -f` to confirm your EXT4 volume appears intact.
* **Configure persistent mounting.** Add the array definition to `/etc/mdadm/mdadm.conf`:
  ```bash
  sudo mdadm --detail --scan | sudo tee -a /etc/mdadm/mdadm.conf
  sudo update-initramfs -u
  ```
  Then add the EXT4 volume's UUID to `/etc/fstab` with the `nofail` mount option so a delayed disk spin-up never blocks booting.

---

### Summary of Critical Migration Steps

| Phase | Key Action | Purpose / Risk Prevented |
| :--- | :--- | :--- |
| **1. Pre-Migration (SSH)** | Run `mdadm --detail --scan` & `lsblk -f` | Captures exact RAID/LVM structure and EXT4 UUIDs before leaving UGOS. |
| **2. Drive Safety** | Unseat all 8×20TB HDDs before installing | Eliminates any risk of wiping your 160TB raw array during OS setup. |
| **3. BIOS Setup** | Disable **Watchdog Control** (`Ctrl+F12`) | Stops the hardware timer from rebooting the NAS every 3 minutes. |
| **4. OS Target** | Install Debian 13 on a separate M.2 NVMe | Keeps factory UGOS untouched on its original drive for easy rollback. |
| **5. Post-Install** | Reassemble with `mdadm` & mount via UUID | Restores read/write access to your existing EXT4 data without formatting. |


# Migrating a UGREEN NAS from UGOS to OpenMediaVault 8 (Best Turnkey NAS Experience)

OpenMediaVault 8 is built specifically for Debian 13 (Trixie) and turns a minimal Debian server into a full-featured NAS appliance
  ```bash
wget -O - https://openmediavault.org | sudo bash
  ```
