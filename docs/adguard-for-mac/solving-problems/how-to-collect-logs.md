---
title: How to collect AdGuard logs
sidebar_position: 5
---

:::info

This article is about AdGuard for Mac, a multifunctional ad blocker that protects your device at the system level. To see how it works, [download the AdGuard app](https://agrd.io/download-kb-adblock)

:::

:::note

Data and files provided in logs are processed in accordance with the [AdGuard Privacy Policy](https://adguard.com/en/privacy.html).

:::

To diagnose problems you may encounter while using AdGuard for Mac, our support team may need the app’s log files. These files record errors and other events that occur in the application. This article explains how to change the logging level, collect the logs, and send them to support.

AdGuard for Mac offers two logging levels: *Default* and *Debug*. Default logs are usually sufficient and easy to collect, but sometimes our support team needs debug logs to track down and fix a problem. Debug logging slows the app down, so only enable it while reproducing the issue.

![Logging level](https://cdn.adtidy.org/content/kb/ad_blocker/mac/logging-level.png)

:::note

All logging controls are on the *Advanced* tab of the AdGuard settings. Don’t confuse it with the *Advanced Settings* button on the same tab — the *Logging level* selector, *Export logs and system info*, and *Reset logs* are on the tab itself.

:::

## Collecting default logs {#default-logs}

If the support team hasn’t asked you for debug logs, the logs the app collects at the default level may be enough:

1. Open AdGuard, click the gear icon, and select *Advanced*.

1. Click *Export logs and system info*.

    ![Export logs and system info](https://cdn.adtidy.org/content/kb/ad_blocker/mac/export-logs.png)

1. Save the archive and send it to [support@adguard.com](mailto:support@adguard.com), describing the problem.

    ![Save logs](https://cdn.adtidy.org/content/kb/ad_blocker/mac/export-logs-save.png)

## Collecting debug logs {#debug-logs}

1. Open AdGuard, click the gear icon, and select *Advanced*.

1. In the *Logging level* section, select *Debug*.

1. If you want the archive to contain only the events around the issue, click *Reset logs*. This deletes the log entries collected so far.

1. Reproduce the issue. Note the exact time — it will help our support team find the relevant log entries and solve the problem faster.

1. Click *Export logs and system info*.

1. In the system dialog, choose the folder where you want to save the archive and click *Save*.

1. Once the export is complete, set the logging level back to *Default*.

    :::note

    The *Debug* level slows down the application and produces much larger log files, so don’t leave it on after exporting the logs.

    :::

1. Send the archive to [support@adguard.com](mailto:support@adguard.com), describe the problem, and mention the time you reproduced the issue.

**If you’d rather track your issue on GitHub:**

Go to the [AdGuard for Mac GitHub repo](https://github.com/AdguardTeam/AdguardForMac/issues) and click *New issue*. Then send the archive to [devteam@adguard.com](mailto:devteam@adguard.com). Include the time of the bug and a link to your issue (or its number). Alternatively, upload the archive to Google Drive and add the link to your issue.

## Collecting logs when AdGuard app is not responding {#crash-logs}

In cases when you need to collect logs, but AdGuard is not responding, it is possible to use the Terminal. Open **Terminal** and run the following command:

```text
log show --style compact --predicate '(subsystem == "com.adguard.mac.adguard") || (subsystem == "com.adguard.mac.adguard.network-extension")' --info --debug --last 1d > ~/Desktop/adguard-log.log
```

This will save the last day’s logs to a file named *log.log* in the directory, where the terminal was launched.

If the app stops working completely, run the following command in Terminal before trying to reproduce the issue:

```text
defaults write com.adguard.mac.adguard LogStartWithDebug -bool YES
```

This will enable debug logging at startup, so the app starts writing logs from launch and up to the crash. After you collect the logs, turn startup debug logging off:

```text
defaults delete com.adguard.mac.adguard LogStartWithDebug
```

:::note

AdGuard is committed to protecting your privacy. We strictly follow our [Privacy Policy](https://adguard.com/privacy/mac.html) and do not collect any private information about users. Before sending your logs to the support team, please review the file as it may contain additional information that you don’t want to share. If it contains such personal information, we recommend that you delete it first.

:::
