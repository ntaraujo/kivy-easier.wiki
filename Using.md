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

## 💽 Compile your project by accessing the distro terminal

#### 1. Open the WSL Terminal
If you use Windows Terminal, will appear the Kivy-Easier option to you in the "˅";

If you don't, run Kivy-Easier.exe once more, now it wont setup, but open the distro.

You can also create shortcuts with the context menu. Just right click and choose the better option to you.

#### 2. Access your project directory
Change the current directory to which the `main.py` file is located. If it is in "C:/Users/You/Documents/KivyProject":
```
cd /mnt/c/Users/You/Documents/KivyProject
```

#### 3. Create buildozer.spec file
Your app's specifications will be inside this. Run:
```
buildozer init
```

#### 4. Change it
Open buildozer.spec in your favorite editor (Windows side), change and save.
If you have to edit it inside WSL, install the necessary:
```
sudo pacman -S vim
```
PS, the password is ```kivy```.

#### 5. Start packaging
```
buildozer -v android debug
```
The process is commonly boring, get a coffe.

![](https://badgen.net/badge/size/6.31GB/?label=expected+size)

## 💿 Compile your project without having to access the distro terminal

#### 1. Open your preferred terminal in the project directory
You can press shift + right click in the File Explorer to show the option "Open PowerShell window here" or:
```
cd wherever\is\your\project
```

Note.: If you are using the PyCharm or VS Code terminal, probably don't need to change directory.

#### 2. Create buildozer.spec file
```
wherever\is\Kivy-Easier.exe run buildozer init
```

#### 3. Change it in your preferred editor

#### 4. Start packaging
```
wherever\is\Kivy-Easier.exe run buildozer -v android debug
```

![](https://badgen.net/badge/size/6.31GB/?label=expected+size)

## 📲 Using adb in WSL2
Note: buildozer commands have to be run once to exist the .buildozer folder.

For now, WSL2 can't work with adb directly, so to run commands like `buildozer -v android deploy run`:

#### 1. Have adb in Windows side
Must be on the same version as in Linux side. Which can be obtained by
```
wherever\is\Kivy-Easier.exe run find /home/kivy/.buildozer/android/platform -type f -name "adb" -exec {} --version \;
```
[Here](https://dl.google.com/android/repository/platform-tools-latest-windows.zip) is the latest platform-tools for Windows.

#### 2. Start adb server in Windows side
If your adb.exe is in "C:/Users/You/Downloads/platform-tools/", run:
```
C:/Users/You/Downloads/platform-tools/adb -a -P 5037 nodaemon server
```
Note: You have to run this every time the server is killed.

#### 3. Configure the adb server socket in Linux side
```
find /home/kivy/.buildozer/android/platform -type f -name "adb" -exec {} kill-server \;
```
```
export ADB_SERVER_SOCKET=tcp:YOURIP:5037
```
change YOURIP to your ip. You can obtain it with `ipconfig` in Windows side.

#### 4. Make sure everything is ok
```
find /home/kivy/.buildozer/android/platform -type f -name "adb" -exec {} devices \;
```

#### 4. Run your stuff
That's it. Now commands like
```
buildozer -v android deploy run
```
should work.