## Intro

This page is to explain how this distro was made and may be out of date considering that new versions are being made.

## Beginning

There is a project called [wsldl](https://github.com/yuk7/wsldl), an "Advanced WSL Distribution Launcher / Installer" and with it we can run virtually every distro linux in Windows if we have its rootfs.
Download the latest version of wsldl [here](https://github.com/yuk7/wsldl/releases/latest).

## The environment

To create the distro we must have a Linux environment first. Can be a virtual machine, real machine or a WSL distro.
The steps can be reproduced in other distros, but we will use Arch Linux.
I recommend [ArchWSL](https://github.com/yuk7/ArchWSL) for WSL environment

## Creating a minimal distro to buildozer

#### 1. download the needed package
```
sudo pacman -S devtools --needed
```
#### 2. Create rootfs
The needed packages to buildozer works in arch linux, at this moment, are:
| official repository | user repository |
| --- | ------ |
| lld python-virtualenv python-filelock git zip unzip jdk8-openjdk python-pip autoconf libtool pkg-config zlib cython gzip patch gcc make automake sed | ncurses5-compat-libs |

Create a chroot with them in a folder that doesn't exist yet (change ROOTFS to a folder of your choice):
```
mkarchroot ROOTFS lld python-virtualenv python-filelock git zip unzip jdk8-openjdk python-pip autoconf libtool pkg-config zlib cython gzip patch gcc make automake sed sudo pacman util-linux
```
We installed `sudo` and `pacman` to a future need and if the user want to change the environment. `util-linux` is to automount Windows directories. You may want to install `base`, `base-devel`, `linux` and `linux-firmware` too.

#### 3. Configure the user
Change the permissions of sudoers file:
```
sudo chmod +w ROOTFS/etc/sudoers
```
Uncomment the line 82 in "ROOTFS/etc/sudoers". Must stay like this:
```
%wheel ALL=(ALL) ALL
```
Enter the chroot:
```
sudo arch-chroot ROOTFS
```
Create groups if they don't exist:
```
groupadd users
groupadd wheel
```
Create our user "kivy" and its password:
```
useradd -m -G wheel -s /bin/bash kivy
passwd kivy
```
Exit the chroot:
```
exit
```

#### 4. Install ncurses5-compat-libs

Comment line 35 in "ROOTFS/etc/pacman.conf". Must stay like this:
```
#CheckSpace
```
Enter the chroot and install fakeroot package (unnecessary for buildozer, by itself, but to makepkg):
```
sudo arch-chroot ROOTFS
pacman -S fakeroot --needed
```
The next steps have to be run as non-root user (`sudo -u kivy`) and in a directory which this user has access:
```
cd /home/kivy
```
Download ncurses5-compat-libs repo and enter in the folder:
```
sudo -u kivy git clone https://aur.archlinux.org/ncurses5-compat-libs.git
cd ncurses5-compat-libs
```
Make the package and install it:
```
sudo -u kivy makepkg -sic --skippgpcheck
```
The "c" in "-sic" is optional.

#### 5. Install buildozer
```
pip install buildozer
```

#### 6. Cleanup the distro (Optional)

```
pacman -R fakeroot
pacman -Scc
rm -rf ncurses5-compat-libs
exit
rm -rf ROOTFS/root/.cache/*
rm ROOTFS/etc/machine-id
```
![](https://badgen.net/badge/size/1.3GB/?label=expected+size)

## Exporting the created distro
Note: remember to uncomment line 35 in "ROOTFS/etc/pacman.conf".

Out of chroot (`exit`), change directory to ROOTFS:
```
cd ROOTFS
```
Compress all system files to the folder you want:
```
tar -cvzf FOLDERYOUWANT/rootfs.tar.gz ./*
```
![](https://badgen.net/badge/size/417MB/?label=expected+size)

## Finishing
It's ready. "[Launcher.exe](https://github.com/yuk7/wsldl/releases/latest)"(which you can rename) in the same folder as "rootfs.tar.gz" is just what you need.
***
