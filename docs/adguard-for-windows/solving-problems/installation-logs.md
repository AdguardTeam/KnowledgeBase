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

If any problems occur during the installation or an update of AdGuard, the support team might ask you to collect and send them installation logs. 

>Logs have to be collected immediately after a failed installation or update attempt. Logs older than 3 days get deleted on the next run of the installer.

If you installed or updated the app using the AdGuard Installer program, you need to do the following in order to get installation logs:

1. Select the *Run* command in Start menu or press *Win + R* on the keyboard.

1. Type in *%tmp%* and click *OK*.

    ![Open temp folder *mobile](https://cdn.adtidy.org/content/kb/ad_blocker/windows/solving-problems/install-logs-1.png)

>If logs were successfully installed or uninstalled, they will be transferred to a sub-directory and can be found if you type %TEMP%\Adguard\

1. In the opened folder select files named `AdGuard_<date>.log` and (if applicable) the whole folder titled `AdGuard`, then archive them (using WinRAR or any other archiving software).

    ![AdGuard installation log files *border](https://cdn.adtidy.org/content/kb/ad_blocker/windows/solving-problems/install-logs-2.png)

1. Send this archive to AdGuard tech support at **support@adguard.com**.

:::note

Other things to be noted concerning logs allocation:

When the logs are successfully installed or uninstalled, they are transferred to *%TEMP%\Adguard\* which means you won't find them in *temp* directory. If the installation fails (or is cancelled), the transfer doesn't take place and the log remains in the root of the corresponding *temp* directory — which also means support will be looking in the wrong place.

:::

If you followed the in-app prompt to update AdGuard, the path to get the logs will be different:

1. Select the *Run* command in Start menu or press *Win + R* on the keyboard.

1. Type in *C:\Windows\Temp*, or *C:\Windows\Temp\Adguard* and click *OK*. 

1. In the opened folder select files named `AdGuard_<date>.log` and (if applicable) the whole folder titled `AdGuard`, then archive them.

1. Send the archive to AdGuard tech support at **support@adguard.com**.
