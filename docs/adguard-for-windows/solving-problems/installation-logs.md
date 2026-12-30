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

:::note

Please collect the logs right after a failed installation or update attempt. Log files matching `AdGuard_*.log` in the temp folder root that are older than 3 days get deleted.

:::

Depending on how the installer was started, the logs go to one of two folders:

- *%TEMP%* — if you ran the AdGuard installer manually;
- *%SystemRoot%\Temp* (usually *C:\Windows\Temp*) — if the update or uninstallation was started from the app.

Check both folders and do the following for each of them:

1. Select *Run* in the Start menu or press *Win + R*.

1. Enter the folder path and click *OK*.

    ![Open temp folder *mobile](https://cdn.adtidy.org/content/kb/ad_blocker/windows/solving-problems/install-logs-1.png)

1. Select **all** files named `AdGuard_*.log` and the entire `Adguard` folder (if present), then archive them.

    ![AdGuard installation log files *border](https://cdn.adtidy.org/content/kb/ad_blocker/windows/solving-problems/install-logs-2.png)

1. Send the archive to AdGuard tech support at **support@adguard.com**.

:::note Where the logs are stored

If the installation or uninstallation completes successfully, the logs are moved from the temp folder root to its `Adguard` subfolder — look for them in *%TEMP%\Adguard* or *C:\Windows\Temp\Adguard*. If the installation fails or is canceled, the logs stay in the temp folder root.

:::
