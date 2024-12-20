# cromite_ubuntu
Install and keep Cromite up to date on Ubuntu Linux Desktop

Uazo and team have done amazing work with Cromite - A privacy focused chromium browser that was forked from Bromite. I wanted to create a script that makes it easy for the average user to add this to their Ubuntu desktop installations. Check out his amazing work, here: https://github.com/uazo/cromite

Setup
The goal of this project is to make installing and updating Cromite easy for all users.
Installing Cromite
Video
Click [here](https://github.com/cloudcoroner/cromite_ubuntu/wiki/Installing-Cromite-on-Ubuntu-24.04) to watch a short install video that walks through all the steps to install Cromite on a fresh install of Ubuntu Desktop 24.04.
Instructions
    1. Download the latest zip package from [here](https://github.com/cloudcoroner/cromite_ubuntu/releases)
    2. Go to your Downloads folder.
    3. Double-click on the zip file to unpack it. It will extract the files in a new folder.
    4. Double-click on the newly created folder.
    5. Right-click on the setup_cromite.sh file, click Properties (at the bottom of the list).
    6. In the properties window, turn on the toggle at the bottom named "Executable as a program" and then close the window by clicking the X in the top right corner.
    7. Right click on the file setup_cromite.sh again and click "Run as a Program" to begin setup
    8. On the first screen, “Install” should already be chosen in the the drop-down for Setup Choice. If not, choose “Install” and Click OK.
    9. You will be asked to confirm you want to Install Cromite and set it as the default browser (you can change it back to Firefox later).
    10. Next you will be asked for a root password (the same as a Windows admin password). This is used to put Cromite in the /usr/bin path, make desktop application changes as well as update Apparmor definitions in Ubuntu.

Uninstalling Cromite
Video
Click [here](https://github.com/cloudcoroner/cromite_ubuntu/wiki/Uninstalling-Cromite-on-Ubuntu) to watch a short install video that walks through uninstalling Cromite on Ubuntu Desktop 24.04.
Instructions
    1. If you have pinned Cromite to the dash or added it to your favorites (in older versions of Ubuntu), you should first undo that by right clicking on the Cromite icon and clicking un-pin or remove from favorites.
    2. If you still have the zip package and extracted folder from installation, skip to Step 11.
    3. Download the latest zip package from [here](https://github.com/cloudcoroner/cromite_ubuntu/releases)
    4. Go to your Downloads folder.
    5. Double-click on the zip file to unpack it. It will extract the files in a new folder.
    6. Double-click on the newly created folder.
    7. Right-click on the setup_cromite.sh file, click Properties (at the bottom of the list).
    8. In the properties window, turn on the toggle at the bottom named "Executable as a program" and then close the window by clicking the X in the top right corner.
    11. Right click on the file setup_cromite.sh again and click "Run as a Program" to begin setup
    12. On the first screen, click the drop-down for Setup Choice, choose “Uninstall” and Click OK.
    13. You will be asked to confirm you want to Uninstall Cromite and set Firefox back to the default browser.
    14. Next you will be asked for a root password. This is used to undo all the changes made during the installation.
    15. Finally, you will be asked if you want to remove your Cromite user profile. If you only have Firefox and Cromite installed on your system – choose “Yes”. If you have another Chrome or Chromium Browser installed, this could mess up your settings in those browsers, so chose “No”.


FAQs

    1. Why focus on Ubuntu? Ubuntu is the most common distro of choice for average and first time Linux users due to it's ease of use and compatibility with the tools people use at work (including VPN clients). For many users, the steps required to manually install a binary can be daunting and I think it is important for users of all skillsets to have an accessible option for a private browser. This is my way of contributing.
    2. What does this script do? It checks that the user is running Ubuntu, downloads the binary package from Uazo's repo, and installs it into /usr/bin/cromite for all users. It also creates the necessary desktop icons, permissions and update mechanism.
    3. How does it update? When the script installs Cromite, it saves the version it downloads from Uazo's repo. Each time Cromite is started, the script checks Uazo's repo for an updated version. if one exists, the user will be prompted to install it. If the user never opens Cromite, the script never checks for an update. There is no running service. I wanted to give the user as much control and privacy as possible.
    4. Why does it ask for a root password? For new Linux users, going into a command prompt can be scary. I know this is a bash script, but I figured putting a GUI on it and asking for a password once is more user friendly. You can lok through the script, the password is only kept during script execution.