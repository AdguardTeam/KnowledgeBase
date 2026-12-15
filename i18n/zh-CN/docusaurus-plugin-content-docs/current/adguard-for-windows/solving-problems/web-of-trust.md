---
title: Web of Trust is no longer supported
sidebar_position: 14
---

:::info

This article covers AdGuard for Windows, a multifunctional ad blocker that protects your device at the system level. To see how it works, [download the AdGuard app](https://agrd.io/download-kb-adblock)

:::

The Web of Trust (WOT) userscript is no longer supported. We have renamed it to **Web of Trust (deprecated)** and replaced its code with an empty placeholder — it no longer runs on any website.

:::note

You may still see it in your extensions list, but it is completely inactive. It will be removed from the default extensions list in an upcoming app update.

:::

## Why it was disabled

The Web of Trust userscript became broken and started interfering with regular browsing: warning messages stopped displaying properly, and popular services (such as Discord) failed to open.

Because Web of Trust relies on third-party APIs and external data, we cannot fix these errors on our side. To prevent broken pages and unexpected behavior, we replaced the script with an inactive placeholder.

## Alternative: Browsing security

To stay protected from malicious and phishing websites, turn on *Browsing security* in *Protection*.

Browsing security warns you before you visit suspicious or malware-infected pages and blocks access to untrusted domains. For details on how it works, see our [Browsing security guide](/kb/adguard-for-windows/protection/browsing-security/).

## How to remove the userscript manually

If Web of Trust is still visible in your extensions list:

1. Open AdGuard for Windows and select *Protection* in the sidebar.
2. Click *Extensions*.
3. Disable *Web of Trust (deprecated)*.
