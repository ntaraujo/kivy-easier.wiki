## 💻Requirements

* Windows 10 1709 Fall Creators Update 64bit or later.
* Windows Subsystem for Linux feature is enabled.

## 💾Install

#### 1. [Download](https://github.com/ntaraujo/kivy-easier/releases/latest) installer zip

![](https://badgen.net/badge/size/417MB/?label=expected+size)

#### 2. Extract all files in zip file to same directory
Please extract to a folder that has full access permission.
For example 'Program Files' can not be used.

We recommend one easy to remember and type.
Like "C:\ke\\".

![](https://badgen.net/badge/size/420MB/?label=expected+size)

#### 3. Run Kivy-Easier.exe
It will extract rootfs.tar.gz and register to WSL.

![](https://badgen.net/badge/size/1.34GB/?label=expected+size)

## ⚙️ Initial setup
Tip: shift + right click in File Explorer show the option "Open PowerShell window here"

#### 1. Create a new user and set its password (Optional)
In the folder you extracted the exe, run:
```
.\Kivy-Easier.exe run useradd -m -G wheel -s /bin/bash {username}
.\Kivy-Easier.exe run passwd {username}
```

#### 2. Setup default user
Already has an user created, its name is `kivy`, as the password.
In the folder you extracted the exe, run:
```
.\Kivy-Easier.exe config --default-user {username}
```
Change {username} to `kivy` or one you set in previous step.

So, when you open the distro, will be logged in as a non-root user.

## 🤙 Complete setup by accessing the distro terminal

#### 1. Open the WSL Terminal
If you use Windows Terminal, will appear the Kivy-Easier option to you in the "˅";

If you don't, run Kivy-Easier.exe once more, now it wont setup, but open the distro.

You can also create shortcuts with the context menu. Just right click and choose the better option to you.

#### 2. Configure adb, if needed
For WSL2 users, adb doesn't work directly. Kivy Easier proposes a workaround for it.

If asked, confirm you want to run this workaround and if ip and port are right typing "y".

Then, allow to run adb from within wsl in the firewall dialog box.

If you are a WSL1 user, these messages shouldn't appear.

#### 3. Initialize keyring (Optional)
Note: the default password is `kivy`

It is needed if you want to install other packages with pacman.
```
sudo pacman-key --init
sudo pacman-key --populate
```

## 👀 Complete setup without having to access the distro terminal
Note: assuming you installed at "C:\ke\\"

#### 1. Configure adb, if needed
For WSL2 users, adb doesn't work directly. Kivy Easier proposes a workaround for it.
```
C:\ke\Kivy-Easier.exe run sudo /ke/config.sh
```
If asked, confirm you want to run this workaround and if ip and port are right typing "y".

If you are a WSL1 user, these options shouldn't appear.

#### 3. Allow adb in firewall
If you are using WSL1 this is an unnecessary step.
```
C:\ke\Kivy-Easier.exe run /ke/adb-server.sh
```
It should create a firewall dialog box. Allow to run adb from within wsl pressing "Yes".

Now you can terminate the process with Ctrl+C.

#### 5. Initialize keyring (Optional)
Note: the default password is `kivy`

It is needed if you want to install other packages with pacman.
```
C:\ke\Kivy-Easier.exe run sudo pacman-key --init
C:\ke\Kivy-Easier.exe run sudo pacman-key --populate
```