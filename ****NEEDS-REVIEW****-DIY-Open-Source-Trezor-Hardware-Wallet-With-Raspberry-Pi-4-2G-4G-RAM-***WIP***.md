# Open Source Trezor Hardware Wallet With Offline Encryption -Raspberry Pi 4 2G/4G RAM

## Please read the following disclaimer carefully before proceeding with the construction or use of a DIY hardware wallet. By engaging in any activities related to the DIY hardware wallet, you acknowledge and agree to the terms outlined below:

### Educational Purposes Only: 

The information provided in this guide or any associated materials is intended for educational purposes only. It does not constitute financial or investment advice, nor does it endorse or promote any specific product, service, or methodology. Any decisions made based on the information provided are solely at your own risk.

### No Warranty: 
The DIY hardware wallet is constructed and used entirely at your own risk. There is no warranty, explicit or implied, regarding the accuracy, functionality, or security of the DIY hardware wallet. The information provided is based on general principles and best practices, but individual results may vary. We are not responsible for any loss, damage, or inconvenience caused by the construction, use, or malfunctioning of the DIY hardware wallet.

### Security Risks: 
Building and using a DIY hardware wallet involves technical knowledge and skills. It is essential to understand that the security of your cryptocurrency assets depends on the robustness of the device and your ability to safeguard it properly. Mistakes or errors in construction, software implementation, or operational procedures can lead to the loss of funds. You are solely responsible for securing your private keys, passphrase, and any other sensitive information associated with the DIY hardware wallet.

### Limited Support: 
The DIY hardware wallet is not supported or maintained by any official organization or company. While there might be online communities or forums where you can seek assistance, there is no guarantee of timely or accurate support. It is your responsibility to stay informed about security updates, vulnerabilities, and other relevant information to ensure the ongoing safety and functionality of your DIY hardware wallet.

### Legal Compliance: 
It is your responsibility to comply with all applicable laws, regulations, and tax obligations related to the use, possession, and transfer of cryptocurrency assets. DIY hardware wallets may have legal implications depending on your jurisdiction, and you should seek independent legal advice if needed.

### Acceptance of Risk: 
By engaging in the construction and use of a DIY hardware wallet, you acknowledge and accept the inherent risks associated with cryptocurrencies, hardware wallets, and DIY projects. You understand that cryptocurrencies are highly volatile, and their value can fluctuate significantly. You further acknowledge that the construction and use of a DIY hardware wallet can introduce additional risks, including but not limited to technical failures, software bugs, loss of funds, and security breaches.

### No Liability: 
In no event shall we, our affiliates, contributors, or agents be liable for any direct, indirect, incidental, special, consequential, or punitive damages arising out of or in any way connected with the construction, use, or performance of the DIY hardware wallet, including but not limited to loss of funds, data, profits, or business interruption.

By proceeding with the construction or use of a DIY hardware wallet, you affirm that you have read, understood, and agreed to this disclaimer. If you do not agree with any part of this disclaimer, you should not proceed with the DIY hardware wallet project. It is recommended to consult with professionals or use commercially available and well-reviewed hardware wallets for the secure management of your cryptocurrency assets.

## Basic Material and Software Required:

A Laptop or PC running Ubuntu/Debian Linux

The Trezor Suite AppImage which can be found [HERE](https://github.com/trezor/trezor-suite/releases/download/v23.4.2/Trezor-Suite-23.4.2-linux-x86_64.AppImage)

The Official PiTrezor SD Card Image which can be found [HERE](https://bit.ly/3HZXcyL)

*Before continuing please verify the Checksum by opening a terminal in the present working directory and typing the following BEFORE extracting the file:
```
sha256 pitrezor-raspberrypi4-64-1.12.1.0.zip
```
The output should match this:
```
8d518594384076df32950542716171e961b4971194b33e5e7c067d94dbd284e0  pitrezor-raspberrypi4-64-1.12.1.0.zip
```

*If for any reason the output does not match DO NOT USE THIS FILE

## Hardware:

[Rapsberry Pi 4 -4G of RAM](https://a.co/d/cIxPK49)

[Samsung 32G MicroSDHC](https://a.co/d/ioHarIf)

[HDMI Screen with case](https://a.co/d/2X9tYrG)

[USB C- USB A cable](https://a.co/d/gh7YUWm)*

[Push Buttons](https://a.co/d/0y6FJlf)

[Female Jumper Wires](https://a.co/d/izcq1Gg)

[MicroSD to USB adapter](https://a.co/d/3HB4fop)


*It is important to choose a quality USB C - USB A cable per Raspberry Pi 4 documentation


## Flashing the MicroSD Card

In the present working directory extract the PiTrezor image with the following:
```
unzip pitrezor-raspberrypi4-64-1.12.1.0.zip
```

Insert the MicroSD into the USB to MicroSD Adpater and connect to PC or Laptop USB Port

Open a terminal in the present working directory and use the following dd command to flash the image:

*Proceed with CAUTION as dd is a potentially destructive write command without confirmation

```
sudo dd if=pitrezor-raspberrypi4-64-1.12.1.0.img of=/dev/sdX bs=4M conv=fsync status=progress
```
Where "sdX" is replaced by your drive letter (Type `lsblk` to locate specific drive letter) i.e. 

```
$ lsblk
NAME   MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
loop0    7:0    0   3.7G  0 loop /mnt/apt
sda      8:0    0 931.5G  0 disk 
├─sda1   8:1    0   512M  0 part /boot/efi
├─sda2   8:2    0 930.1G  0 part /
└─sda3   8:3    0   977M  0 part [SWAP]
sdb      8:16   1  29.8G  0 disk 
├─sdb1   8:17   1    48M  0 part 
└─sdb2   8:18   1    40M  0 part 
```
In this case "sdb" is the actual MicroSD that is to be flashed

*Be sure to only specify the disk and not the partition number if partitions are already present; dd will overwrite the partitions when writing the disk, but it will not overwrite the disk from a specified partition number

