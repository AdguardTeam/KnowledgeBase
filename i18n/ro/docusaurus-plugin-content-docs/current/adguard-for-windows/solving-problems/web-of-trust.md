---
title: Web of Trust is no longer supported
sidebar_position: 14
---

:::info

Acest articol se referă la AdGuard pentru Windows, un blocant de reclame multifuncțional care protejează dispozitivul dumneavoastră la nivel de sistem. Pentru a vedea cum funcționează, [descărcați aplicația AdGuard](https://agrd.io/download-kb-adblock)

:::

The Web of Trust (WOT) userscript is no longer supported. We have renamed it to _Web of Trust (deprecated)_ and replaced its code with an empty placeholder — it no longer runs on any website.

:::note

You may still see it in your extensions list, but it is completely inactive. It will be removed from the default extensions list in an upcoming app update.

:::

## Why it was disabled

The Web of Trust userscript became broken and started interfering with regular browsing: warning messages stopped displaying properly, and popular services (such as Discord) failed to open.

Because Web of Trust relies on third-party APIs and external data, we cannot fix these errors on our side. To prevent broken pages and unexpected behavior, we replaced the script with an inactive placeholder.

## Alternative: Browsing security

To stay protected from malicious and phishing websites, turn on _Browsing security_ in _Protection_.

Browsing security warns you before you visit suspicious or malware-infected pages and blocks access to untrusted domains. For details on how it works, see our [Browsing security guide](/adguard-for-windows/protection/browsing-security.md).

## How to remove the userscript manually

If Web of Trust is still visible in your extensions list:

1. Open AdGuard for Windows and select _Protection_ in the sidebar.
2. Click _Extensions_.
3. Disable _Web of Trust (deprecated)_.
