---
title: How to collect AdGuard installation logs
sidebar_position: 5
---

:::info

This article covers AdGuard for Windows, a multifunctional ad blocker that protects your device at the system level. To see how it works, [download the AdGuard app](https://agrd.io/download-kb-adblock)

:::

:::note

Data and/or files provided in system logs are processed in accordance with [the AdGuard Privacy Policy](https://adguard.com/en/privacy.html).

:::

If any problems occur during installation, update, or uninstallation of AdGuard, the support team may ask you to collect and send installation logs.

::: note

Please collect the logs right after a failed installation or update attempt. On the next run of the installer, log files matching `AdGuard_*.log` in the temp folder root that are older than 3 days get deleted. After successful installation or uninstallation, the files are moved from the root of the `*temp*` directory to the `*Adguard*` subfolder, meaning they are no longer located in the root directory.

:::

If you ran AdGuard installer manually, you need to do the following in order to get installation logs:

1. Select the *Run* command in Start menu or press *Win + R* on the keyboard.

1. Type in *%TEMP%* and click *OK*.

    ![Open temp folder *mobile](https://cdn.adtidy.org/content/kb/ad_blocker/windows/solving-problems/install-logs-1.png)

1. In the opened folder select all files named `AdGuard_*.log` and (if applicable) the entire folder titled `Adguard`, then archive them (using WinRAR or any other archiving software).

    ![AdGuard installation log files *border](https://cdn.adtidy.org/content/kb/ad_blocker/windows/solving-problems/install-logs-2.png)

1. Send this archive to AdGuard tech support at **support@adguard.com**.

If the update started from the Adguard app, the path to get the logs will be different. When AdGuard is updated from the app, the installer runs as a system service, so its temp folder is *C:\Windows\Temp* instead of your user temp folder:

1. Select the *Run* command in Start menu or press *Win + R* on the keyboard.

1. Type in `*C:\Windows\Temp*`, and click *OK*. Optionally, you can use `*%SystemRoot%\Temp*`. This command works even if Windows is not installed in a regular fashion.

1. In the opened folder select all files named `AdGuard_*.log` and (if applicable) the entire folder titled `Adguard`, then archive them.

1. Send the archive to AdGuard tech support at **support@adguard.com**.

:::note 

Where the logs are stored

If the manual installation or uninstallation completes successfully, the logs are moved to `*%TEMP%*` or `*%TEMP%\Adguard*`, which means you won't find them in the temp folder. If the installation fails or is canceled, the transfer doesn't happen and the log stays in the temp folder root — look for it there. 
If the installation/uninstallation was done from the app, the path to the logs will be in `*C:\Windows\Temp*` or `*C:\Windows\Temp\Adguard*`. Similarly, the log stays in the temp folder root if the installation/uninstallation doesn't succeed.

:::
