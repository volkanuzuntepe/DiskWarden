# DiskWarden

DiskWarden is a Windows notification-area (tray) app that counts which processes and folders **actually** write to your disks. It was built to keep an eye on SSD wear and to catch software that quietly writes gigabytes while idle.

- **What it shows:** how many GB each process wrote, and to which folders and files. Data is kept in 10-minute slices; you can view the last hour, 24 hours or 7 days.
- **Alert limits:** hourly and daily limits can be set:
  - a general limit,
  - per-process limits,
  - limits for a watched file or folder.

  You get a notification when a limit is exceeded. Past alerts are listed in a separate view.
- **Cross-check:** the SSD's own SMART "Data Written" counter is shown alongside.
- **Observe only:** it never touches any process or file. It goes online only to check this repository for updates.
- **Languages:** English and Turkish. It follows the Windows display language by default; you can change it in Settings.

## Installation

1. Download `DiskWarden-Setup-x.y.z.exe` from the [latest release](../../releases/latest).
2. Run it. It asks for administrator permission; reading disk events from the kernel requires it.
3. If Windows SmartScreen says "Windows protected your PC", click **More info → Run anyway**. The installer is not code-signed.

The installer:

- installs to `C:\App\DiskWarden`;
- adds a scheduled task that starts the app in the tray when you sign in (you can turn this off in **Settings**);
- adds an update task that checks this repository for a new release every 30 minutes. A new release is:
  1. verified with SHA256,
  2. installed silently,
  3. rolled back to the previous version if it fails to start.

**Requirements:** Windows 10 or 11 (64-bit), .NET Framework 4.8 (included with Windows).

## Usage

- **Window:** double-click the tray icon or open DiskWarden from the Start menu. There are four views: Processes, Folders, Watched, Alerts.
- **Right-click a row:** set an alert limit, turn alerts off, watch a file or folder, show in Explorer.
- **Double-click a row:** the files that process or folder wrote most.
- **Settings:** general alert limits, start at sign-in, and language. Everything is stored in `C:\App\DiskWarden\ayar.ini`, which can also be edited by hand.
- **Logs:** `C:\App\DiskWarden\log\` holds one CSV file per day and `uyarilar.csv` for alerts.

## Uninstall

**Settings → Apps → DiskWarden → Uninstall**. Logs (`log\`) and `ayar.ini` are kept.

## Third-party components

The SMART counter is read with LibreHardwareMonitorLib (MPL-2.0): <https://github.com/LibreHardwareMonitor/LibreHardwareMonitor>. Details are in `THIRD-PARTY-NOTICES.txt` in the installation folder.
