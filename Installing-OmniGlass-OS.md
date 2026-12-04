# Installing OmniGlass OS

**OmniGlass OS™** is a free Windows app that runs beside Star Citizen.

## Requirements
- Windows 10 or 11, 64-bit.
- Star Citizen installed (the app finds your `LIVE` folder; you can also set it by hand in Settings).

## Download
1. Open the **[latest release](https://github.com/FinTac-Omniglass/omniglass-release/releases/latest)**.
2. Download `OmniGlass-OS-<version>-x64-setup.exe`.

### Check the download (optional)
Every installer is listed with its **SHA-256** checksum in `SHA256SUMS.txt` on the same release. In PowerShell:

```powershell
Get-FileHash .\OmniGlass-OS-1.5.2-x64-setup.exe -Algorithm SHA256
```

The result must match the line for that file in `SHA256SUMS.txt`.

## Install
1. Run the installer.
2. If Windows SmartScreen says *"Windows protected your PC"*, choose **More info › Run anyway**. This appears because the installer is not code-signed yet. A signed installer is coming. The checksum above shows the file is the one published.
3. The app opens in a window and keeps running in the **system tray**.

## First run
- The app looks for your `Game.log`. If it cannot find your install, set the folder in **Settings › Game files & vaults**.
- To link it to your profile on the site, see **[Linking the App and Site](Linking-the-App-and-Site)**.
- To read your past sessions (blueprints received, contracts and more), use **Scan history** in Settings. It reads the game's `logbackups` folder once. It only reads; it never changes or deletes those files.

## Updates
The app checks [omniglass.org/latest.json](https://omniglass.org/latest.json), which points to the newest release, and **updates itself**. You never need to uninstall first.

## Uninstall
Use **Windows Settings › Apps › Installed apps › OmniGlass OS › Uninstall**. Nothing in your Star Citizen folder is changed, so the game and its logs are left as they were. Data synced to your profile stays on omniglass.org until you delete it there (**Log & Bridge › Your data › Delete my data**).

## Open source
The app's source code is published under **GPL-3.0** in the [`source/`](https://github.com/FinTac-Omniglass/omniglass-release/tree/main/source) folder of this repository, refreshed with every release.
