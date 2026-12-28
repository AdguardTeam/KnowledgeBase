---
title: How to reinstall AdGuard for Windows when updates don’t install
sidebar_position: 16
---

:::info

This article covers AdGuard for Windows, a multifunctional ad blocker that protects your device at the system level. To see how it works, [download the AdGuard app](https://agrd.io/download-kb-adblock).

:::

## Symptoms

When you update AdGuard for Windows, the installer finishes without an error message, but the version in *Settings* → *About* stays the same. If you run the installer again, it closes right away and changes nothing.

This is a rare case caused by an unusual Windows Installer state left after a previous installation. The updater records the new version, while the app files aren’t updated. After that, the installer treats subsequent attempts as already completed.

## How to reinstall AdGuard

Remove AdGuard with the uninstaller tool, then install the latest version again.

1. [Download the uninstaller tool](https://static.adtidy.org/windows/uninstaller/uninstall_utility.zip) created by our developers. Extract the archive to any folder on your computer and run `Adguard.UninstallUtility.exe`, then allow the app to make changes to your device.

1. Select *AdGuard Ad Blocker* and *Standard*, then click *Uninstall*.

1. Wait until the uninstall finishes and restart your computer.

    :::note

    The uninstaller saves a backup of your settings in `C:\ProgramData\Adguard\Backups`. Copy the backup ZIP file to another folder (for example, your Desktop) before reinstalling, then [restore your settings](/adguard-for-windows/solving-problems/backup-and-restore#reinstall-v8).

    :::

1. Download the latest version of AdGuard for Windows from the [official website](https://adguard.com) and install it.

## Avoid repair commands

Avoid Windows Installer repair commands from forums, especially `msiexec` commands that use the `ADDLOCAL=ALL` parameter. When run on an installed copy of AdGuard, they delete the `C:\Program Files\AdGuard` folder and remove the app registration, so AdGuard disappears from your computer. They can’t fix this update issue.

## If updates still fail

Contact support at **support@adguard.com**. Right after a failed update attempt, before running the installer again, [collect installation logs](/adguard-for-windows/solving-problems/installation-logs) and attach them to your email — installer logs older than three days are deleted on the next installer run.
