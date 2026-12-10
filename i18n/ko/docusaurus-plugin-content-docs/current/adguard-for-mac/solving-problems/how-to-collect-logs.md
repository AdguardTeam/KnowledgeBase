---
title: AdGuard 로그 수집하는 방법
sidebar_position: 5
---

:::info

이 글은 시스템 수준에서 기기를 보호하는 광고 차단기인 Mac용 AdGuard에 관한 내용입니다. 이용하고자 한다면 [AdGuard 앱을 다운로드](https://agrd.io/download-kb-adblock)해 보세요.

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

4. Reproduce the issue. Note the exact time — it will help our support team find the relevant log entries and solve the problem faster.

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

AdGuard는 사용자의 개인정보를 보호하기 위해 최선을 다하고 있습니다. We strictly follow our [Privacy Policy](https://adguard.com/privacy/mac.html) and do not collect any private information about users. 지원팀에 로그를 보내기 전에 파일에 전달하고 싶지 않은 추가 정보가 포함되어 있는지 확인하세요. 이러한 정보가 포함되어 있는 경우, 먼저 삭제하는 것이 좋습니다.

:::
