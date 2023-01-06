These are the MacOS instructions. If you get stuck, ping the programming slack channel and include the log.txt file that if there are script failures. **PLEASE ATTEMPT TO INSTALL AT HOME AND AT LEAST DOWNLOAD THE [`FRCLibResources2023IntelMac.zip`](https://drive.google.com/drive/u/3/folders/1GcSrRmxbC65yopH1OPJ6GHF1JWbG6KRX) BEFORE COMING TO LAB. DO NOT WAIT UNTIL THE LAST MINUTE!** It may take 2-3 hours.

Before starting:
* Save and close other application work (installation may require restarting computer)
* Connect to good wifi (LAB WIFI IS NOT GOOD WIFI)
* Verify your Mac OS version is above Catalina (Big Sur, Monterey, Ventura are the supported OS versions)

This instruction set will install the 2023 resources for:
* VSCode with WPILib
* Phoenix Library from CTRE
* Phoenix Pro Library from CTRE
* Spark Max software from Rev Robotics
* PhotonVision resources

Additionally, the following command line and version control utilities will also be installed:
* brew
* clang-format
* pre-commit

## Initial instructions (Bare minimum before lab)

### Install Xcode
1. Run `xcode-select --install`
2. Follow the App Store instructions to install Xcode Developer Tools

### Install Homebrew
1. Run `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"`
2. You will need to enter your password to install
3. Run `echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile`
4. Run `echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.bash_profile`
5. Run `eval "$(/opt/homebrew/bin/brew shellenv)"`

### Downloads
* Download and unzip [`FRCLibResources2023IntelMac.zip`](https://drive.google.com/drive/u/3/folders/1GcSrRmxbC65yopH1OPJ6GHF1JWbG6KRX)

    * There now should be a folder with necessary resources at `~/Downloads/FRCLibResources2023IntelMac`.

## VSCode & WPILIB

Installs `WPILib 2023.1.1` with `VSCode 1.74.2`.

1. In `~/Downloads/FRCLibResources2023IntelMac`, open `WPILib_macOS-Intel-2023.1.1.dmg` to mount the installer
2. Open the `WPILibInstaller`
3. Inside the installer
  * Select `Start`
  * Select `Install for this User`
  * Select `Select existing VS Code zip for offline install on this computer` and in the pop up file selection window choose `WPILib-VSCode-1.74.2.zip` found in the `~/Downloads/FRCLibResources2023IntelMac` directory.

![VS CODE](https://cdn.discordapp.com/attachments/667908923226849288/1019643621655457882/vscode.png)

4. Click Finish and move the shortcut to the dock.

## 3rd party WPILib libraries

1. Open a terminal
2. Navigate to the unzipped and downloaded resources
```
cd ~/Downloads/FRCLibResources2023IntelMac
```
3. Run the install script
```
./frc_install.sh
```

![bash file](https://cdn.discordapp.com/attachments/667908923226849288/1019643621370253442/bash.png)

## Install VSCode plugins
1. Open VSCode
2. Select `Extensions` from the left navigation bar

![Extensions](https://cdn.discordapp.com/attachments/667908923226849288/1019642563751313408/extensions.png)

3. Search for `ms-vsliveshare.vsliveshare`
4. Install the `Live Share` extension
5. Search for `xaver.clang-format`
6. Install the `Clang-Format` extension

![Clang Format](https://cdn.discordapp.com/attachments/667908923226849288/1019642109143298118/clang_format.png)