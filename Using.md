## 👨‍💻 exe Usage

```dos
Usage :
    <no args>
      - Open a new shell with your default settings.

    run <command line>
      - Run the given command line in that distro. Inherit current directory.

    runp <command line (includes windows path)>
      - Run the path translated command line in that distro.

    config [setting [value]]
      - `--default-user <user>`: Set the default user for this distro to <user>
      - `--default-uid <uid>`: Set the default user uid for this distro to <uid>
      - `--append-path <on|off>`: Switch of Append Windows PATH to $PATH
      - `--mount-drive <on|off>`: Switch of Mount drives

    get [setting]
      - `--default-uid`: Get the default user uid in this distro
      - `--append-path`: Get on/off status of Append Windows PATH to $PATH
      - `--mount-drive`: Get on/off status of Mount drives
      - `--lxguid`: Get WSL GUID key for this distro

    backup [contents]
      - `--tgz`: Output backup.tar.gz to the current directory using tar command
      - `--reg`: Output settings registry file to the current directory

    clean
      - Uninstall the distro.

    help
      - Print this usage message.
```


#### Just Run exe
```dos
>Kivy-Easier.exe
[root@PC-NAME user]#
```

#### Run with command line
```dos
>Kivy-Easier.exe run uname -r
4.4.0-43-Microsoft
```

#### Run with command line with path translation
```dos
>Kivy-Easier.exe runp echo C:\Windows\System32\cmd.exe
/mnt/c/Windows/System32/cmd.exe
```

#### Change Default User (id command required)
```dos
>Kivy-Easier.exe config --default-user user

>Kivy-Easier.exe
[user@PC-NAME dir]$
```
If the default user has not been changed, please reboot the computer.

#### How to backup instance image
backup:
```
>Kivy-Easier.exe backup
```
restore/install backup tarball:
```
>Kivy-Easier.exe install backup.tar.gz
```

#### How to uninstall instance
```dos
>Kivy-Easier.exe clean
```

## 🤙 Compile your project by accessing the distro terminal

#### 1. Access your project directory
Change the current directory to which the `main.py` file is located. If it is in "C:\\Users\\You\\Documents\\KivyProject":
```
cd /mnt/c/Users/You/Documents/KivyProject
```

#### 2. Create buildozer.spec file
Your app's specifications will be inside this. Run:
```
buildozer init
```

#### 3. Edit it
Open buildozer.spec in your favorite editor (Windows side), change and save.
If you have to edit it inside WSL, install the necessary:
```
sudo pacman -S vim
```
PS, the password is `kivy`.

#### 4. Start packaging
```
buildozer -v android debug
```
The process is commonly boring, get a coffe.

## 👀 Compile your project without having to access the distro terminal
Assuming you installed at "C:\\ke\\".

#### 1. Open your preferred terminal in the project directory
You can press shift + right click in File Explorer to show the option "Open PowerShell window here" or:
```
cd wherever\is\your\project
```

Note: If you are using the PyCharm or VS Code terminal, probably don't need to change directory.

#### 2. Create buildozer.spec file
```
C:\ke\Kivy-Easier.exe run buildozer init
```

#### 3. Edit it (in Windows side)

#### 4. Start packaging
```
C:\ke\Kivy-Easier.exe run buildozer -v android debug
```
Or, if you are using WSL2 and want to connect with your mobile by usb:
```
C:\ke\Kivy-Easier.exe run "/ke/adb-server.sh & . /ke/adb-variable.sh; {command}"
```
Change {command} to the command which uses adb.

Examples:
```
C:\ke\Kivy-Easier.exe run "/ke/adb-server.sh & . /ke/adb-variable.sh; buildozer -v android deploy run"
```
```
C:\ke\Kivy-Easier.exe run "/ke/adb-server.sh & . /ke/adb-variable.sh;  buildozer android logcat | grep python"
```