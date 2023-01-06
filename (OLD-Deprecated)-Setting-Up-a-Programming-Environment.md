Please read **ALL** instructions. This has more and different steps from the workshop installation.

Only follow instructions for the correct computer type. If you get stuck: skip, and go through to the bottom and download everything but DO NOT install it yet. **YOU CANNOT DOWNLOAD THESE FILES AT THE LAB. DO NOT WAIT UNTIL THE LAST MINUTE!** These may take 2-3 hours.

Before starting:
* disable antivirus
* save other application work (installation may require restarting computer)
* connect to good wifi (LAB WIFI IS NOT GOOD WIFI)

Be sure to finish with the LATEST VERSIONS of:
* VSCode and WPILib 2022
* NavX Library from KauaiLabs
* Phoenix Library from CTRE
* Spark Max software from Rev Robotics
* FRC tools (Windows only)

Sources (refer only if needed)
* [2022.1.1 FRC Documentation](https://docs.wpilib.org/en/latest/docs/yearly-overview/yearly-changelog.html#new-for-2022)
* [Offline Installation](https://docs.wpilib.org/en/latest/docs/getting-started/getting-started-frc-control-system/offline-installation-preparations.html)
* [VS Code & WPILIB](https://docs.wpilib.org/en/latest/docs/software/vscode-overview/index.html)
* [FRC Game Tools](https://docs.wpilib.org/en/latest/docs/getting-started/getting-started-frc-control-system/frc-game-tools.html)

***

## WPILIB
MANDATORY BEFORE CONTINUING (applies to rookies too) **uninstall previous FRC programming software completely**
### MacOS

Drag VScode, navX folder, phoenix folder, and rev robotics folder into the trash. Empty trash. If there is no navX, phoenix, or rev folder, it's okay, you probably didn't install it before.

Delete the appropriate wpilib folder:
* 2019: `~/frc2019, `
* 2020 and later: `~/wpilib/YYYY` where `YYYY` is the year to uninstall)

### Windows
Search for “Add or Remove Programs,” under “Search,” type the name of the programs below and “Uninstall” for all of the following. New windows will appear, simply click “next” or “yes” to finish.
* CTRE Phoenix Framework
* navX-MXP
* FRC radio configuration utility
* National Instruments Software (instructions [here](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/frc-game-tools.html))
R* EV SPARK MAX CLIENT 

***

## VSCode & WPILIB

[Installation](https://github.com/wpilibsuite/allwpilib/releases)
(Scroll down to **Assets** and download the appropriate installer. This is over 1.2 GB and may take several minutes).

**Note: if you are getting a 404 error, make sure that you are downloading the MOST RECENT RELEASE of wpilib…** Most recent release: v2022.4.1

### MacOS

Note: If you had downloaded VSCode, Dependencies + Extensions in the past, make sure you [uninstall](https://docs.wpilib.org/en/latest/docs/zero-to-robot/step-2/wpilib-setup.html#uninstalling) first.

Follow the instructions [here](https://docs.wpilib.org/en/latest/docs/getting-started/getting-started-frc-control-system/wpilib-setup.html) for VSCode, Dependencies and Extensions. Make sure to click on the macOS tab for the correct instructions.

Download from the link above [(or here)](https://github.com/wpilibsuite/allwpilib/releases/tag/v2022.1.1-beta-4) (download `WPILib_macOS-2022.1.1-beta-4.dmg`).
Follow the [Post-Installation](https://docs.wpilib.org/en/latest/docs/getting-started/getting-started-frc-control-system/wpilib-setup.html) steps as well, selecting the macOS tab.
* download for your user, and download for this computer only (DO NOT INSTALL WITH PRE EXISTING VS CODE)
![This Computer Only](https://cdn.discordapp.com/attachments/667908923226849288/1007383522765443135/this_comp_only.png)

If you receive a ToolsUpdater error: 
*For “Run the ToolsUpdater.py script”*

Open your Terminal and run these commands:

`cd ~/wpilib/2022/tools`

`python ToolsUpdater.py `

`[press enter]`

* Note: replace wpilib/2022 with whatever your project name is (see step 4 of “ALL” below, you can do step 4 out of order from the other steps)

### Windows
VSCode (and dependencies), SmartDashboard, Shuffleboard. Refer to link above for details on specifically what is installed.

Uninstallation Process for wpilib/VSCode:

1. Delete the appropriate wpilib folder 
* (2021: `c:\Users\Public\frc2021` `c:\Users\Public\wpilib\YYYY` where `YYYY` is the year to uninstall)
2. Delete the desktop icons at C:\Users\Public\Public Desktop
3. Delete the path environment variable.
4. In the start menu, type environment and select “edit the system environment variables”
5. Click on the environment variables button (1).
6. In the user variables, select path (2) and then click on edit (3).
7. Select the path with roborio\bin (4) and click on delete (5). Select the path with frccode and click on delete (5).
8. Repeat steps 6-7 in the Systems Variable pane.

1. Confirm uninstallation: Make sure the folder `C:\Users\yourname\Public\frcYYYY` **does not exist.**

2. Install the [WPILib installer](https://github.com/wpilibsuite/allwpilib/releases) for your computer (64 bit or 32 bit) under “Kickoff Release” section.

![Installation Screenshot](https://cdn.discordapp.com/attachments/667908923226849288/1007382775126569030/windows_installation.png)

3. Right-click on the downloaded `.iso` file and click mount. Click the installer (`.exe`) to run, click run when a security warning pops up (more info->run anyway)

![Mount](https://cdn.discordapp.com/attachments/667908923226849288/1007383168673927349/mount.png)![Installer](https://cdn.discordapp.com/attachments/667908923226849288/1007383168304820445/installer.png)

4. Click Next and install “EVERYTHING” for “ALL USERS”
5. Click Download VS Code for “Download for this computer only." Press Next.


![This Computer Only](https://cdn.discordapp.com/attachments/667908923226849288/1007383522765443135/this_comp_only.png)


6. It will now install and cmd may open. Just sit and hang tight and say yes.  
7. Verify that there are 2 generated Desktop Icons and folder (2022 WPILib VS Code, 2022 WPILib Documentation, 2022 WPILib Tools)


![Folders & Icons](https://cdn.discordapp.com/attachments/667908923226849288/1007383770527186954/folders.png)

### All

To complete installations, create a project in VSCode. This is what will be used for future code.
1. First, create a folder in your Desktop and name it `frc2022`.
2. Now, Open VSCode
3. Click the ![VSCode](https://cdn.discordapp.com/attachments/667908923226849288/1007383970247348354/image15.png) icon in the top right.
4. Type “Create a new project” in the bar, select what shows up. A new tab called “WPILib project creator” will open.
5. For the options at top, select: template, cpp, **Command Robot**
* Select that folder you created, uncheck create new folder
* Project Name: frc2022
* Team Number: 1868
* Click Generate Project
* Click yes to anything
6. Open this new project. If your VSCode randomly closed, `file->open folder->select that folder`
7. If project was properly created, a lot of text will appear in the window (and sometimes in new windows). Allow this to run to completion and **DO NOT INTERRUPT IT**. Files will be generated in your folder. Your build.gradle is among those files (for future reference)
8. Right click `build.gradle` **in project**, select “manage vendor libraries” and then "install new libraries offline", check wpilib-old-commands and confirm. Refresh VS Code.
* remember the project you created
9. You should see a BUILD SUCCESSFUL in the Terminal tab in VS Code, and Problems tab should not have any issues listed.

***

## CTRE Phoenix
Go to VS Code, right click `build.gradle` in project, navigate to "manage vendor libraries," then click "install new online," and copy paste this link then enter.  
* alternative way: do `cmd+shift+p` on mac and `ctrl+shift+p` on windows, then type "manage vendor libraries," "install new online," etc.
* [https://maven.ctr-electronics.com/release/com/ctre/phoenix/Phoenix-frc2022-latest.json](https://maven.ctr-electronics.com/release/com/ctre/phoenix/Phoenix-frc2022-latest.json)
It will begin building (text will appear at bottom).  Leave your computer on until it is finished (BUILD SUCCESSFUL)

***

## NavX
Use [online installation](https://pdocs.kauailabs.com/navx-mxp/software/roborio-libraries/c/) [https://www.kauailabs.com/dist/frc/2022/navx_frc.json](https://www.kauailabs.com/dist/frc/2022/navx_frc.json), same as CTRE.

***

## SparkMax Software
Online version now works for 2022!

Use online installation [https://software-metadata.revrobotics.com/REVLib.json](https://software-metadata.revrobotics.com/REVLib.json), same as CTRE.

***
## PhotonLib (vision)
Use online installation [https://maven.photonvision.org/repository/internal/org/photonvision/PhotonLib-json/1.0/PhotonLib-json-1.0.json](https://maven.photonvision.org/repository/internal/org/photonvision/PhotonLib-json/1.0/PhotonLib-json-1.0.json), same as CTRE.
***

## FRC Tools (WINDOWS ONLY)

### Driverstation, Phoenix Tuner, RoboRio Imaging Tool

Download from [this site](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/frc-game-tools.html).

1. Download from [here](https://www.ni.com/en-us/support/downloads/drivers/download.frc-game-tools.html#369633).
2. Launch the `.exe` by double clicking. Accept. Next.
3. Don’t install a certificate. Next. Accept. More Next.
4. Enter the 2022 activation Code: `B05P07957`
5. Activate. Next. Close.
6. 3 Desktop icons should appear (roboRIO Imaging Tool, Phoenix Tuner, FRC Driver Station)


![FRC Tools](https://cdn.discordapp.com/attachments/667908923226849288/1007385909752246272/image12.png)

### Radio Configuration Utility
1. Open [this link](https://firstfrc.blob.core.windows.net/frc2020/Radio/FRC_Radio_Configuration_20_0_0.zip) (auto download).
2. Double click `.exe`. More info>Run Anyway (if applicable). Click Next until done.
3. Desktop icon should appear.


![Radio Configuration](https://cdn.discordapp.com/attachments/667908923226849288/1007386157115510945/image18.png)

### Rev Robotics Configuration Tool
1. Open (this link)[https://www.revrobotics.com/content/sw/max/client/spark-max-client-setup-2.1.1.exe] (auto download) 
2. Double click to run. Click Next until done.
3. Desktop icon should appear.


![Rev](https://cdn.discordapp.com/attachments/667908923226849288/1007386465174573196/image20.png)

***

## (AFTER YOU INSTALL WPILIB) Cloning the `frc2022` repository from GitHub
1. In VSCode, in the View menu, select SCM
2. Enter the repo url: [https://github.com/spacecookies1868/frc2022](https://github.com/spacecookies1868/frc2022)
* (It may ask for your credentials (a personal access token. Enter them. If you don't have a personal access token, refer to the next section).
3. Select folder to clone to.
4. Open

### Generating a Personal Access Token
Go to [this link](https://github.com/settings/tokens).
The minimum required scopes are 'repo', 'read:org', 'workflow'. Save your token securely, you will not be able to access it again. Name it something informative like `frc`.

### Option 2
1. Log into GitHub
2. Search for `spacecookies1868` (username) and `frc2022` repository
* If you cannot find it, ask Alison to add you to it and send us your GitHub username (it is a private repository)
3. Open the repository. Click Code, then click the 2 squares button next to the link (this copies the link)

![Repo](https://cdn.discordapp.com/attachments/667908923226849288/1007387163672985610/image19.png)

4. Go to your terminal, then cd to the folder you want your repository in (e.g. Desktop)
5. Type:

`git clone [paste link here]`


*It should look like this:*

![Cloning](https://cdn.discordapp.com/attachments/667908923226849288/1007387383618080778/image6.png)

6. Open the `Desktop/frc2022` folder (or `whereveryouputthefolder/frc2022`) in VSCode. Right click `build.gradle` → Build Robot Code. It should say a green Build Successful at the bottom after a bit.


