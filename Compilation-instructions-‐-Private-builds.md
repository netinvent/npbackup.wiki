# How to compile NPBackup from scratch

This document explains how to compile NPBackup from scratch, including setting up security.  

## Requirements

NPBackup will need a working Python 3.8+ interpreter, which is out of scope of this document.  
- On Windows, you should download and install python from [Python official website](https://www.python.org)
- On Linux, you should probably install python using your distribution's package manager, ex `yum install python3` or `apt install python`
- On macOS, you should probably use [brew](https://brew.sh) to install python, `brew install python3`

Please bear in mind that the python interpreter bitness will decide which executable bitness you'll have, eg if you want windows x64 executables, you'll need to download python x64.

For the rest of this manual, we'll assume the you use:
- On Windows:
  - `C:\python313-64\python.exe` as python interpreter
  - `C:\npbackup` as folder containing the NPBackup sources you downloaded and extracted / cloned from git
- On Linux:
  - `python3` as python interpreter
  - `/opt/npbackup` as folder containing the NPBackup sources you downloaded and extracted / cloned from git
- On macOS:
  - `~/npbackup` as folder containing the NPBackup sources you downloaded and extracted / cloned from git
  - as python interpreter
    - Intel: `/usr/local/bin/python3`
    - ARM: `/opt/homebrew/bin/python3`

In order to be able to compile, you'll need to download the c++ compiler from your system.  
- On Windows: You may download and install Visual C++ compiler, or use Nuitka which will fetch mingw-gcc, but bear in mind that Visual C++ compiler is a better option if you want to avoid antivirus detection.
Please note that Zabbix PSK support relies on sslpsk3 if you're using Python < 3.13. While there are pre-built binaries for 64-bit windows, it's quite a problem to build sslpsk3 for Win32. You will need to download and install OpenSSL corresponding to your bitness. Note that you should install your openssl into `C:\OpenSSL-Win32` and setup paths for openssl (eg `set LIB=C:\OpenSSL-win32\lib;%LIB%` and `set INCLUDE=C:\OpenSSL-win32\include;%INCLUDE%`). Even with those settings, compilation may fail.
- On Linux: You'll need to install patchelf via `apt/dnf/yum install patchelf`. You also need to install a c++ compiler, python and openssl (for sslpsk3) headers. Depending on your distro, this would be `apt/dnf/yum install gcc-c++ python-devel openssl-devel`

You may also use a python virtual environment (eg `python -m venv npbackup/venv`) to have a python "sub interpreter" specific to npbackup, but this is out of scope here too.

You may also want to update your python base programs via `python -m pip install --upgrade pip` and `python -m pip install --upgrade setuptools wheel` in order to avoid some corner issues.
Once you've got yourself a working Python environment, you should download and extract the NPBackup sources (or clone the git). NPBackup has multiple python dependencies, which are stated in a file named `requirements.txt`.  
You can install them all together by running `python -m pip install -r path/to/requirements.txt` (please note that `path/to/requirements.txt` would give something like `C:\path\to\requirements` on Windows)

Examples:
- On Windows: `C:\python313-64\python.exe -m pip install -r c:\npbackup\npbackup\requirements.txt`
- On Linux: `python3 -m pip install -r /opt/npbackup/npbackup/requirements.txt`
- On macOS:
  - Intel: `/usr/local/bin/python3 -m pip install -r ~/npbackup/npbackup/requirements.txt`
  - ARM: `/opt/homebrew/bin/python3 -m pip install -r ~/npbackup/npbackup/requirements.txt`

Note: If you compile for an elder Python version, installing the requirements may also need jpeg libary for building pillow, which can be installed via `apt install libjpeg-dev zlib1g-dev`

You will also need to install the [Nuitka Python compiler](https://www.nuitka.net). Pre-built executables are built with the commercial version of Nuitka, which has multiple advantages over the open source version, but the latter will suffice for a working build.
You can install the compile requirements like above by changing `requirements.txt` to `equirements-compilation.txt` or manually install nuitka with the following commands:

Example:
- On Windows: `C:\python313-64\python.exe -m pip install nuitka`
- On Linux: `python3 -m pip install nuitka`
- On macOS:
  - Intel: `/usr/local/bin/python3 -m pip install nuitka ccache`
  - ARM: `/opt/homebrew/bin/python3 -m pip install nuitka`

## Backup backend

NPBackup relies on the excellent [restic](https://restic.net) backup program.  
In order for NPBackup to work, you'll need to download restic binaries from [the restic repo](https://github.com/restic/restic/releases/) into `npbackup/RESTIC_SOURCE_FILES`.  
There is an automatic script in `npbackup/RESTIC_SOURCE_FILES/update_restic.py` that you can run in order to automate the downloads.

## Additional requirements

On Linux and macOS, in order to get the GUI working, you will need to install tcl/tk 8.6 using
- On Linux, `yum install python-tkinter` or `apt install python3-tk` or whatever package manager you're using.
- On macOS, `brew install tcl-tk python-tk`

You can still use NPBackup in CLI mode without tcl/tk.

Keep in mind that linux built executables will only work on machines with equivalent or newer glibc version. You should always try to build NPBackup on the oldest working machine so your builds will work everywhere. As of 2025-02, NPBackup legacy builds are done on RHEL 7 while newer builds are done on RHEL 9.

## Setup security

NPBackup uses AES-256 keys to encrypt it's configuration. 
When compiling your own binaries, you should definitly change the default AES key and setup a custom build name.

Easiest way to achieve this is by doing the following:
Copy `npbackup/PRIVATE/audience.dist.py` to `npbackup/PRIVATE/audience.py` and update the file to reflect your custom build. If you want to name your custom build `mybuild`, your file should look like the following:
```
AUDIENCES = ["mybuild"]
CURRENT_AUDIENCE = "mybuild"
```
Now create a directory `npbackup/PRIVATE/mybuild` where you'll copy the files from `npackup/PRIVATE/example`.
It's now time to generate a custom AES encryption key.
To do so, run the following:
Example:
- On Windows: `c:\Python313-64\python.exe -c "from cryptidy.symmetric_encryption import generate_key; print(generate_key())"`
- On Linux: `python3 -c "from cryptidy.symmetric_encryption import generate_key; print(generate_key())"`
- On macOS:
  - Intel: `/usr/local/bin/python3 -c "from cryptidy.symmetric_encryption import generate_key; print(generate_key())"`
  - ARM: `/opt/homebrew/bin/python3 -c "from cryptidy.symmetric_encryption import generate_key; print(generate_key())"`

The output of the above command should be a 32 bytes string  like `b'\xa1JP\r\xff\x11u>?V\x15\xa1\xfd\xaa&tD\xdd\xf9\xde\x07\x93\xd4\xdd\x87R\xd0eb\x10=/'`

Now that you got a private secret key, you should update your `npbackup/PRIVATE/mybuild/_private_secret_keys.py` file which should look like:
```
AES_KEY = b'\xa1JP\r\xff\x11u>?V\x15\xa1\xfd\xaa&tD\xdd\xf9\xde\x07\x93\xd4\xdd\x87R\xd0eb\x10=/'
```
You can also change the default key in file `npbackup/PRIVATE/mybuild/_obfuscation.py` to whatever string you want, eg:
```
KEYWORD = b"MyPrviateString"
```

You've now successfully setup your own custom build.
You may also change the variables in `npbackup/PRIVATE/mybuild/customization.py` to whatever fits to you, as long as you don't change the licence and author information.

Note that if you plan to rotate your AES_KEY, you can setup a new key as `AES_KEY = [...]` and keep your previous key as `EARLIER_AES_KEY = [...]`. NPBackup will then migrate your old AES key to the new one when opening configuration files.

## Actual compilation

Easiest way to compile NPBackup is to run the `bin/compile.py` script, which can build public (the executables on github) or private (your executables).

On Windows, run the following commands after adjusting the paths:
```
cd C:\NPBACKUP_GIT
SET PYTHONPATH=C:\NPBACKUP_GIT
C:\python313-64\python.exe bin\compile.py --audience private
```

On Linux, run the following commands after adjusting the paths:
```
cd /opt/npbackup
export PYTHONPATH=/opt/npbackup
# Optional path for external tkinter library (in case it has been manually compiled)
export LD_LIBRARY_PATH=/usr/local/lib
python3 bin/compile.py --audience private
```

On macOS Intel, run the following commands after adjusting the paths:
```
cd ~/npbackup
export PYTHONPATH=~/npbackup
export TCL_LIBRARY=/usr/local/lib/tcl8.6
export TK_LIBRARY=/usr/local/lib/tcl8.6
/usr/local/bin/python3 bin/compile.py --audience private
```

On macOS ARM, run the following commands after adjusting the paths:
```
cd ~/npbackup
export PYTHONPATH=~/npbackup
export TCL_LIBRARY=/opt/homebrew/lib/tcl8.6
export TK_LIBRARY=/opt/homebrew/lib/tcl8.6
/opt/homebrew/bin/python3 bin/compile.py --audience private
```

If you need to compile for headless machines (arm/arm64), you can give the `build-type cli` parameter to `compile.py`.  

Target binaries will be found in `BUILDS/npbackup-{platform}-{arch}-{build_type}-{audience}` where:
- audience is [public|<a private audience>]
- platform is [linux|windows|darwin][-legacy]
- arch is [x86|x64|arm|arm64]
- build_type is [gui|cli| viewer]

## Cross compilation

On Linux, you might want to build for arm / aarch64, this can be achieved using a chrooted arm environment, than following the instructions all over again once chrooted.

Debian has `debootstrap` which allows to install a full Debian OS for another arch/platform.

Install an arm emulator and the necessary debian OS with `apt-get install qemu-user-static binfmt-support debootstrap`

Setup an armv71 (arm 32 bits) environment
```
debootstrap --arch=armhf stretch /chroots/stretch-armhf http://ftp.debian.org/debian/
cp /usr/bin/qemu-arm-static /chroots/stretch-armhf/bin
chroot /chroots/stretch-armhf qemu-arm-static /bin/bash
```

Setup an arm64 environment:
```
debootstrap --arch=arm64 stretch /chroots/stretch-arm64 http://ftp.debian.org/debian/
cp /usr/bin/qemu-aarch64-static /chroots/stretch-arm64/bin
chroot /chroots/stretch-arm64 qemu-aarch64-static /bin/bash
```

Once you're in the chroot, install and compile as for any other linux platform.

## Branding

You'll find all images and icons in the `resources` directory. Feel free to update those files. Once updated, you must run `update_custom_resources.py` to regenerate the `customization.py` file corresponding entries.  
The file `customization.py` also contains OEM strings that can be safely changed.  
The branding allows you to change the visible program name in the GUI via `SHORT_PROGRAM_NAME` variable.  

You may modify all strings below the line stating that you're allowed to do so. Please don't change the author, copyright, program name and license.

## Troubleshooting

We maintain a special 32 bit binary for Windows 7 which allows to backup those old machines until they get replaced.
We also compile our linux target on RHEL 7 in order to be compatible with reasonably old distributions (>= glibc 2.17).
On most Linux distributions, you might get your glibc version by running `find /usr -name "libc.so.6" -exec "{}" \;`

## Smart shield, antivirus and reputation

Official binaries for Windows provided by NetInvent are signed with a certificate, allowing to gain trust and reputation in antivirus analysis.  
Also, official binaries are compiled using Nuitka Commercial grade, which is more secure in storing secrets.  

Pre-compiled builds for Windows have been code signed with NetInvent's EV certificate, using [windows_tools.signtool](github.com/netinvent/windows_tools)  
Signing on a Windows machine with Windows SDK installed can be done via `windows\sign_windows.py` script.  
Alternatively, you can sign executables via:
```
from windows_tools.signtool import SignTool
signer = SignTool()
signer.sign(r"c:\path\to\executable", bitness=64)
```

Or as singleliner to use in scripts:
```
python.exe -c "from windows_tools.signtool import SignTool; s=SignTool(); s.sign(r'C:\GIT\npbackup\BUILDS\public\windows\x64\npbackup-viewer-x64.exe')"
```

This will open a window asking for your EV certificate password, if the hardware token is installed and working