---
title: Sådan indsamles AdGuard-logger
sidebar_position: 5
---

:::info

Denne artikel omhandler AdGuard til Mac, en multifunktionel adblocker, der beskytter enheden på systemniveau. For at se, hvordan den fungerer, [download AdGuard-appen](https://agrd.io/download-kb-adblock)

:::

:::note

Data og filer indeholdt i logfiler behandles i overensstemmelse med [AdGuard Fortrolighedspolitik](https://adguard.com/en/privacy.html).

:::

For at diagnosticere problemer, som måtte opleves på under brugen af AdGuard til Mac, kan vores kundesupport få behov for appens logfiler. Disse filer indeholder poster over fejl og andre hændelser, som opstår med softwaren. Denne artikel forklarer, hvordan man ændrer logningsniveauet, indsamler logfilerne og indsender dem til supporten.

AdGuard til Mac tilbyder to logningsniveauer: _Standard_ og _Fejlfinding_. Default logs are usually sufficient and easy to collect, but sometimes our support team needs debug logs to track down and fix a problem. Debug logging slows the app down, so only enable it while reproducing the issue.

![Logging level](https://cdn.adtidy.org/content/kb/ad_blocker/mac/logging-level.png)

:::note

All logging controls are on the _Advanced_ tab of the AdGuard settings. Don’t confuse it with the _Advanced Settings_ button on the same tab — the _Logging level_ selector, _Export logs and system info_, and _Reset logs_ are on the tab itself.

:::

## Collecting default logs {#default-logs}

If the support team hasn’t asked you for debug logs, the logs the app collects at the default level may be enough:

1. Open AdGuard, click the gear icon, and select _Advanced_.

2. Click _Export logs and system info_.

    ![Export logs and system info](https://cdn.adtidy.org/content/kb/ad_blocker/mac/export-logs.png)

3. Save the archive and send it to [support@adguard.com](mailto:support@adguard.com), describing the problem.

    ![Save logs](https://cdn.adtidy.org/content/kb/ad_blocker/mac/export-logs-save.png)

## Collecting debug logs {#debug-logs}

1. Open AdGuard, click the gear icon, and select _Advanced_.

2. In the _Logging level_ section, select _Debug_.

3. If you want the archive to contain only the events around the issue, click _Reset logs_. This deletes the log entries collected so far.

4. Genskab problematikken. Notér det nøjagtige tidspunkt — det hjælper vores supportteam med at finde de relevante logposter og løse problemet hurtigere.

5. Click _Export logs and system info_.

6. In the system dialog, choose the folder where you want to save the archive and click _Save_.

7. Once the export is complete, set the logging level back to _Default_.

    :::note

    The _Debug_ level slows down the application and produces much larger log files, so don’t leave it on after exporting the logs.

    :::

8. Send the archive to [support@adguard.com](mailto:support@adguard.com), describe the problem, and mention the time you reproduced the issue.

**If you’d rather track your issue on GitHub:**

Go to the [AdGuard for Mac GitHub repo](https://github.com/AdguardTeam/AdguardForMac/issues) and click _New issue_. Then send the archive to [devteam@adguard.com](mailto:devteam@adguard.com). Include the time of the bug and a link to your issue (or its number). Alternatively, upload the archive to Google Drive and add the link to your issue.

## Collecting logs when AdGuard app is not responding {#crash-logs}

In cases when you need to collect logs, but AdGuard is not responding, it is possible to use the Terminal. Open **Terminal** and run the following command:

```text
log show --style compact --predicate '(subsystem == "com.adguard.mac.adguard") || (subsystem == "com.adguard.mac.adguard.network-extension")' --info --debug --last 1d > ~/Desktop/adguard-log.log
```

This will save the last day’s logs to a file named _log.log_ in the directory, where the terminal was launched.

If the app stops working completely, run the following command in Terminal before trying to reproduce the issue:

```text
defaults write com.adguard.mac.adguard LogStartWithDebug -bool YES
```

This will enable debug logging at startup, so the app starts writing logs from launch and up to the crash. After you collect the logs, turn startup debug logging off:

```text
defaults delete com.adguard.mac.adguard LogStartWithDebug
```

:::note

AdGuard er dedikeret til beskyttelse af brugerfortrolighed. We strictly follow our [Privacy Policy](https://adguard.com/privacy/mac.html) and do not collect any private information about users. Før indsendelse af logfiler til supportteamet, bedes filen gennemgået, da den også kan indeholde oplysninger, som muligvis ikke ønskes delt. Indeholder den sådanne uønskede oplysninger, anbefaler disse slettet først.

:::
