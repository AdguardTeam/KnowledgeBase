---
title: Como coletar logs do AdGuard
sidebar_position: 5
---

:::info

Este artigo é sobre o AdGuard para Mac, um bloqueador de anúncios multifuncional que protege seu dispositivo no nível do sistema. Para ver como funciona, [baixe o aplicativo AdGuard](https://agrd.io/download-kb-adblock)

:::

:::note

Data and files provided in logs are processed in accordance with the [AdGuard Privacy Policy](https://adguard.com/en/privacy.html).

:::

To diagnose problems you may encounter while using AdGuard for Mac, our support team may need the app’s log files. These files record errors and other events that occur in the application. This article explains how to change the logging level, collect the logs, and send them to support.

AdGuard for Mac offers two logging levels: _Default_ and _Debug_. Default logs are usually sufficient and easy to collect, but sometimes our support team needs debug logs to track down and fix a problem. Debug logging slows the app down, so only enable it while reproducing the issue.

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

4. Reproduza o problema. Note the exact time — it will help our support team find the relevant log entries and solve the problem faster.

5. Click _Export logs and system info_.

6. In the system dialog, choose the folder where you want to save the archive and click _Save_.

7. Once the export is complete, set the logging level back to _Default_.

    Proíbe o Google Chrome de enviar sua versão e informações de modificação com solicitações para domínios do Google (incluindo Double Click e Google Analytics).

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

O AdGuard tem o compromisso de proteger sua privacidade. We strictly follow our [Privacy Policy](https://adguard.com/privacy/mac.html) and do not collect any private information about users. Antes de enviar seus registros para a equipe de suporte, revise o arquivo, pois ele pode conter informações adicionais que você não deseja compartilhar. Se contiver tais informações pessoais, recomendamos que você as exclua primeiro.

:::
