## 💻Requirements

* Windows 10 1709 Fall Creators Update 64bit or later.
* Windows Subsystem for Linux feature is enabled.

## 💾Install

#### 1. [Download](https://github.com/ntaraujo/kivy-easier/releases/latest) compressed installer

![](https://badgen.net/badge/size/415MB/?label=expected+size)

#### 2. Extract all files in zip file to same directory
Please extract to a folder that has full access permission.
For example 'Program Files' can not be used.

![](https://badgen.net/badge/size/427MB/?label=expected+size)

#### 3. Run Kivy-Easier.exe
It will extract rootfs.tar.gz and register to WSL.

![](https://badgen.net/badge/size/1.71GB/?label=expected+size)

## ⚙️ Setup

#### 1. Setup default user
Already has an user created, its name is `kivy`, as the password.
In the folder you extracted the exe (with cmd or PowerShell), run:
```
Kivy-Easier.exe config --default-user kivy
```
Now, when you open the distro, will be logged in as a non-root user.

Tip: shift + right click in the File Explorer show the option "Open PowerShell window here"

## 👀 Optional

#### 1. Create a new user and set its password
```
sudo useradd -m -G wheel -s /bin/bash {username}
```
```
sudo passwd {username}
```

#### 2. Initialize keyring
It may be needed if you want to install other packages with pacman.

```
sudo pacman-key --init
```
```
sudo pacman-key --populate
```