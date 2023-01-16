**This is a draft!!**
# Installation
This is a guide for installing Debtoo using the live system booted from an installation medium made from an official installation image.

Any placeholder used to be replaced by the user will be marked in *italics*

Debtoo should be able to run on any x86_64-compatible machine with a minimum of 512 MiB of RAM, though more memory is needed to boot the live the live system for installation, as well as compiling all needed source packages. A basic installation will use about 4 GiB of disk space. You will also need a working internet connection to install the needed packages retrieved from a remote repository.  
For best performance, we recommend you have at least an Intel Core i3-2100 or faster, at least 2 GiB or RAM, and at least 32 GiB of free hard disk space.

## Contents
[Before You Install](#before-you-install)
- [Acquire a Debtoo ISO image](#acquire-a-debtoo-iso-image)
- [Prepare an installation medium](#prepare-an-installation-medium)
    - [USB Flash Drive](#usb-flash-drive)
- [Boot the live environment](#boot-the-live-environment)
- [Verify the boot mode](#verify-the-boot-mode)
- [Connect to the internet](#connect-to-the-internet)

[Install](#install)
- [Partition the disks](#partition-the-disks)
- [Mount the file systems](#mount-the-file-systems)

## Before You Install
### Acquire a Debtoo ISO image
Visit the Debtoo Linux [download](https://ntvmb.github.io/pub/debtoo/index.html) page to acquire an ISO image for installation.
### Prepare an installation medium
It is recommended to use a USB flash drive for this process, however, you can burn the ISO image to a DVD if so desired.
#### USB Flash Drive
Insert the USB flash drive in your computer. From Linux, first identify the disk using `lsblk`, then write the Debtoo ISO you downloaded to your USB Flash Drive. ***Warning: Doing so will destroy all data on the drive!*** As root or via sudo, replacing sdX with the path of your drive, issue the following command:
```
dd if=path/to/debtoo-version.iso of=/dev/sdX bs=1M status=progress
```
For Windows, we recommend using [Rufus](https://rufus.ie) to create a bootable medium.
### Boot the live environment
**Note: Debtoo installation images do not support Secure Boot. You will need to disable Secure Boot to boot the installation medium.**
1. Point the current boot device to the one which has the Debtoo installation medium. Typically it is achieved by pressing a key during the POST phase, as indicated on the splash screen. Refer to your motherboard's manual for details.
2. When the installation medium's boot loader menu appears, select *Debtoo GNU/Linux* and press `Enter` to enter the installation environment. 
3. Log in to the live environment as root using the password `debtoo`.
### Verify the boot mode
List the efivars directory:
```
ls /sys/firmware/efi/efivars
```
If the directory shows without error, then the system is booted in UEFI mode. Otherwise, the system is booted in Legacy (or CSM) mode. If the system did not boot in the mode you desired, refer to your motherboard's manual.
### Connect to the internet
Ensure your network interface is listed and enabled, for example with `ip link`, then connect to the network:
* Ethernet: plug in the cable
* Wi-Fi: authenticate to the wireless network using [wpa_cli](https://wiki.archlinux.org/title/Wpa_supplicant#Connecting_with_wpa_cli). (assuming wpa_supplicant has already been set up)
## Install
From here, you will decide on which method you will use to install Debtoo. `debtoo-install` is much more straightforward. This guide will cover a manual installation.
### Partition the disks
When recognized by the live system, disks are assigned to a block device such as `/dev/sda`, `/dev/nvme0n1`, or `/dev/mmcblk0`. To identify these devices, use `lsblk`. Results ending in `rom`, `loop`, `airoot`, or `nullb`/`nbd` may be ignored.
The following [partitions](https://wiki.archlinux.org/title/Partition) are required for a chosen device:
* One partition for the [root directory](https://en.wikipedia.org/wiki/Root_directory) /.
* For booting in UEFI mode: an EFI system partition.
Use [parted](https://wiki.archlinux.org/title/Parted) to modify the partition tables. For example:
```
parted /dev/the_disk_to_be_partitioned
```
For reference, here's some example partition tables:  
UEFI with GPT:  
![EFI partition map](https://user-images.githubusercontent.com/61354864/212709147-d005e6ea-778a-4729-9217-caf87577e2ac.png)  
Recommended partition sizes:
* ESP: At least 100 MiB, no more than 512 MiB
* Swap: At least 512 MiB
* Root partition: Remainder of the device

BIOS with MBR:  
![BIOS partition map](https://user-images.githubusercontent.com/61354864/212712241-5c9fc217-b1ea-43d2-9e1a-f8b3bd2861f9.png)
### Format the partitions
Once the partitions have been created, each newly created partition must be formatted with an appropriate file system.  
To create an ext4 file system on the root partition, issue this command while replacing *root_partition* with the root partition you created (for example, `/dev/sda1`, `/dev/mmcblk0p1`, or `/dev/nvme0n1p1`):
```
mkfs.ext4 /dev/root_partition
```
If you created a swap partition, run this command, where swap_partition is to be replaced with the swap partition you created.:
```
mkswap /dev/swap_partition
```
If you created an EFI system partition, format it to FAT32 with the following command:  
**Warning: Only format the EFI system partition if you created it during the partitioning step. If there was already an EFI system partition on the disk beforehand, reformatting it can destroy the bootloaders of other installed operating systems.**
```
mkfs.fat -F 32 /dev/efi_system_partition
```
### Mount the file systems