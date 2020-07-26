Following are things about package **pyinstaller**

***

PyInstaller bundles a Python application and all its dependencies into a single package. The user can _**run the packaged app without installing a Python interpreter or any modules**_. PyInstaller supports Python 2.7 and Python 3.5+, and correctly bundles the major Python packages such as numpy, PyQt, Django, wxPython, and others. PyInstaller is tested against Windows, Mac OS X, and GNU/Linux. However, it is _**not a cross-compiler**_: to make a Windows app you run PyInstaller in Windows; to make a GNU/Linux app you run it in GNU/Linux, etc.(From pyinstaller manual)

For me, the first time I used it is when I need to turn a command line program into an executable file for being used by others without knowing what the codes are. 

Here is the homepage of official manual: [manual](https://pyinstaller.readthedocs.io/en/stable/)

***

## What Pyinstaller Does and How It Does It

_Pyinstaller_ reads a Python script written by you. It analyzes your code to discover every other module and library your script needs in order to execute. Then it collects copies of all those files--**including the active Python interpreter!**--and puts them with your script in a single folder, or optionally in a single executable file.

Then you can distribute the bundle as a folder or file to other people, and they can execute your program. To your users, the app is self-contained. They do not need to install any particular version of Python or any modules. They do not need to have Python installed at all. 

### Bundling to One Folder
The default result of applying pyinstaller to a .py file is a single folder. This folder contains all your script's dependencies, and an executable file with the same name. You can just compress the folder to .zip file and transmit it to your users. They install the program simply by unzipping it. A user runs your app by opening the folder and launching the executable inside it.

### Bundling to One File
Pyinstaller can bundle your script and all its dependencies into a single executable. 

The advantage is that your users get something they understand, a single executable to launch. A disadvantage is that any related files such as a README must be distributed separately. Also, **the single executable is a little slower to start up than the one-folder bundle.**(The bootloader uncompresses the support files and writes copies into the temporary folder. This can take a little time.)

## Install Pyinstaller

Use **_pip_** to install: `pip install pyinstaller`

or upgrade to a newer version: `pip install --upgrade pyinstaller`

Check installation by `pyinstaller --version` or `pyinstaller -v`

![](https://github.com/Leoni71/Python/blob/master/img/pyinstaller-version.png)
## Installed Commands

The complete installation places following commands on the execution path:
* `pyinstaller` is the main command to build a bundled application.

* `pyi-makespec` is used to create a spec file.
* `pyi-archive_viewer` is used to inspect a bundled application.
* `pyi-bindepend` is used to display dependencies of an executable.
* `pyi-grab_version` is used to extract a version resource from a Windows executable.
 

