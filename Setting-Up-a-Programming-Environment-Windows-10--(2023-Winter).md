These are the Windows 10 instructions. If you get stuck, ping the programming slack channel and include the step or command you got stuck on. **PLEASE ATTEMPT TO INSTALL AT HOME AND AT LEAST DOWNLOAD THE [`FRCLibResoures2023Windows10+.zip`](https://drive.google.com/drive/u/0/folders/1GcSrRmxbC65yopH1OPJ6GHF1JWbG6KRX) BEFORE COMING TO LAB. DO NOT WAIT UNTIL THE LAST MINUTE!** It may take 2-3 hours.

Before starting:
* Make sure you have admin access on this computer
* Disable antivirus
* Save other application work (installation may require restarting computer)
* Connect to good wifi (LAB WIFI IS NOT GOOD WIFI)

This instruction set will install the 2023 resources for:
* VSCode with WPILib
* FRC Game Tools
* REV Hardware Clients
* Phoenix Tuner

Additionally, the following command line and version control utilities will also be installed:
* choco -- a windows package manager, like apt and homebrew
* git
* llvm -- includes clang-format
* pre-commit
* unzip
* python
* pip

***

## Initial instructions (Bare minimum before lab)
* Download and unzip FRCLibResoures2023Windows10+.zip
    * There now should be a folder with necessary resources at ~/Downloads/FRCLibResoures2023Windows10.

## VSCode & WPILIB
Installs WPILib 2023.1.1 with VSCode 1.74.2.

1. In Downloads/FRCLibResoures2023Windows10+, open WPILib_Windows64-2023.3.1.iso to mount the installer
2. Open the WPILibInstaller
3. Inside the installer
    * Select Start
    * Select Install for this User
    * Select Select existing VS Code zip for offline install on this computer and in the pop up file selection window choose `WPILib-VSCode-1.74.2.zip` found in the `~/Downloads/FRCLibResoures2023Windows10+` directory.
![VS CODE](https://cdn.discordapp.com/attachments/667908923226849288/1019643621655457882/vscode.png)
4. Click Finish .

## Install Visual Studio 2022 (skip if already installed in 2022)
1. In `~/Downloads/FRCLibResoures2023Windows10+` run `VisualStudioSetup.exe`
2. Select and make sure the `Desktop Development with C++` box is checked for installation
3. Select `Install` and follower any remaining installer instructions

## 3rd party WPILib library installers
1. NI Game tools
    * Uninstall the previous years game tools if you have them already installed
    * Use the `ni-frc-2023-game-tools_23.0.0_offline` installer to install all default tools
    * Disable fast bootup during this installation
2. FRC Radio Configuration Utility
    * Open the `FRC_Radio_Configuration_23_0_2` installer and follow the installer instructions
3. CTRE Phoenix Framework
    * Use the `CTRE_Phoenix_Framework_v5.30.2.1` application to install all CTRE tools and libraries
4. Rev Hardware Client
    * Use `REV-Hardware-Client-Setup-1.4.3` to install REV's hardware toolset

## Developer tools and more 3rd part WPILib libraries (skip if already installed in 2022)
1. Run a new `Command Prompt` window in administrator mode
    * Search for command prompt, right click the application, and select run as admin
2. Copy and paste the following commands to install choco:
```
PowerShell -ExecutionPolicy Bypass
SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```
3. Copy and paste the following commands **ONE AT A TIME** to install developer tools:
```
choco install git -y
choco install llvm -y
choco install unzip -y
choco install python -y
```
4. Run another `Command Prompt` window in administrator mode
5. Copy and paste the following commands to install pre-commit:
```
pip install pre-commit
```

## Install VSCode plugins
1. Open VSCode
2. Select `Extensions` from the left navigation bar

![Extensions](https://cdn.discordapp.com/attachments/667908923226849288/1019642563751313408/extensions.png)

3. Search for `ms-vsliveshare.vsliveshare`
4. Install the `Live Share` extension
5. Search for `xaver.clang-format`
6. Install the `Clang-Format` extension

![Clang Format](https://cdn.discordapp.com/attachments/667908923226849288/1019642109143298118/clang_format.png)