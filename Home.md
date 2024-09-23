# Welcome to the SLAM wiki

## Installation Video

[![SLAM](https://img.youtube.com/vi/vYdIOOG0fUM/0.jpg)](https://www.youtube.com/watch?v=vYdIOOG0fUM "SymLink Advanced Mod-manager (SLAM) for DCS")

---

## Installation Steps

1. **Download & Install Powershell v7**: Found here [PowerShell-7.4.5-win-x64.msi](https://github.com/PowerShell/PowerShell/releases/download/v7.4.5/PowerShell-7.4.5-win-x64.msi)

2. **Download the Release ZIP**: Found here [Releases](https://github.com/halfmanbear/SLAM/releases)

3. **Extract the ZIP**: Extract the `SLAM` folder to your desired Mod Files location.

4. **Configure DCS Install Location**:
   - Open `\SLAM\config.txt` and edit `CoreGameDirectory=` and `SavedGamesDirectory=` paths if needed. The default is 'Release'.

5. **Add Mod Folders**:
   - Add mod folders and files to `\SLAM\Games\DCS\Core Mods\` and `\SLAM\Games\DCS\Saved Games Mods\` as needed.

6. **Run the Setup**:
   - **Note**: If a blue SmartScreen warning appears click `More info` then `Run anyway`
   - **For Windows**: Double-click `install.bat` to create the `SLAM` desktop shortcut.
   - Use the desktop shortcut to launch SLAM with the necessary permissions.

---

## Using SLAM

1. **Run SLAM**: Use the desktop shortcut created during the installation to run `SLAM`.

2. **Select Game**: Choose `DCS`.

3. **Select Mod Destination**: Select either `Core Mods` or `Saved Game Mods`.

4. **View Your Mods**: You will now see all mods located in the respective `Core Mods` or `Saved Game Mods` folders.

5. **Manage Mods**: Select a mod to toggle installation or uninstallation. Enabled mods will be marked with an `*` and displayed in `green`.

6. **Original Game File Backups**: Original game file backups are automatically stored in `\SLAM\Games\DCS\Backup` by default. Note: Some mods may not replace original game files, so no Backup folder will be created.

**Important: When you update DCS World be sure to disable all Core Mods beforehand & re-enable after the update has completed.**

---

## Updating Slam

1. **Download the Release ZIP**: Found here [Releases](https://github.com/halfmanbear/SLAM/releases)

2. **Extract**: Extract the .zip / `SLAM` folder.

3. Copy the new `install.bat`,`create-shortcut.ps1` & `main.ps1` to your previously configured `SLAM` folder & replace the files there.

4. Run `install.bat` and use the new desktop shortcut (it should overwrite any duplicate/previous shortcuts there)

---

Thank you for using SLAM! If you encounter any issues or have feedback, please visit our [GitHub Issues page](https://github.com/halfmanbear/SLAM/issues).