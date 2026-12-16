---
title: iOS 27以降で、アプリ内広告がブロックされない場合
sidebar_position: 6
---

:::info

この記事は、システムレベルでお使いのデバイスを保護する多機能な広告ブロッカー、「AdGuard for iOS」についてです。どのように機能するのかを、実際に触って確認するには、[AdGuard アプリ](https://agrd.io/download-kb-adblock)をダウンロードしてください。

:::

「[DNS通信を保護](/adguard-for-ios/features/dns-protection/)」を有効にしていても、Safari以外のアプリやブラウザで広告が表示されることがあります。 iOS 27以降をご利用で、「_AdGuard_」DNS実装が「_Split-Tunnel_」モードになっている場合、iOSの「_接続アシスト_」という機能がDNS保護に干渉する可能性があります。

これは既知の問題であるため、以下の条件がすべて満たされた場合、AdGuardは事前に1回限りの警告ダイアログ（「**接続アシストが広告ブロックに影響を与える可能性があります。**」）を表示します:

- デバイスがiOS 27以降になっている
- 「_DNS通信を保護_」がオンになっている
- 「_DNSの実装_」が「_AdGuard_」に設定されている
- 「_トンネルモード_」が「_Split-tunnel_」に設定されている
- 警告が以前に表示または閉じられてことがない

![Connectivity Assist 警告ダイアログ](https://cdn.adtidy.org/content/kb/ad_blocker/iOS/connectivity-assist-warning-new.png)

このアラートは、メイン画面、_保&#x8B77;_&#x753B;面、または「_DNS通信を保護_」画面に表示される場合があります。 ※このアラートは、潜在的な競合を示しているに過ぎません。iOSはサードパーティ製アプリがシステムの有効/無効を読み取ることを制限しているため、AdGuardは「_接続アシスト_」機能が実際にオンになっているかどうかを検出できず、オフの場合でも表示されます。すでにダイアログを閉じた場合は、再度表示されません。

:::note

他のアプリで広告が表示されても、Safariでの広告ブロックは正常に機能し続ける場合があります。 Safariはブラウザ内で直接コンテンツブロックルールを使用しており、「DNS通信を保護」とは独立して動作し、ネットワークルーティングの影響を受けません。

:::

## 「接続アシスト」とは何か、なぜ重要なのか

iOS 27では、Appleは「_Wi-Fi アシスト_」の名称を「_接続アシスト_」に変更し、_設定_ → 「_Wi-Fi_」に移動しました。オンにすると、ワイヤレス接続が遅い場合や不安定な場合に、デバイスでモバイルデータ通信を使用してWi-Fiを補完できるようになります。

この仕組みは「DNS通信を保護」機能と直接競合します。アプリがWi-Fi経由で広告ドメインをリクエストすると、お問い合わせはAdGuardのローカルトンネルに到達し、想定どおりブロックされます。しかし、有効なレスポンスが返されないため、iOSはブロックをWi-Fiでのネットワーク解決の失敗と誤認します。その後、「_接続アシスト_」が介入し、セルラーネットワーク経由でまったく同じDNSリクエストを自動的に繰り返します。 「_Split-Tunnel_」モードでは、このセルラーフォールバックはAdGuardのローカルVPNトンネルを完全にバイパスします。その結果、広告ドメインがモバイルデータ経由でフィルタリングされずに解決され、広告がすり抜けます。

## この問題を解決する方法

1. iOSの「_設定_」アプリを開きます。
2. 「Wi-Fi」をタップして、Wi-Fiがオンになっていることを確認してください。
3. 「接続アシスト」までスクロールダウンして、オフにしてください。このオプションが表示されない場合は、有効/無効スイッチが表示されるように、_設&#x5B9A;_&#x3067;「_モバイルデータ通信_」（または「_モバイル通信_」）がオンになっていることを確認してください。
4. 結果の確認: 以前広告が表示されていたアプリやウェブサイトを開き、広告が読み込まれなくなったことを確認します。

:::note

Do not use the _Activity_ screen to verify the fix. AdGuard records blocked DNS queries on the Wi-Fi interface regardless of whether iOS subsequently circumvents the tunnel via cellular. As a result, the _Activity_ log will show blocked requests even when ads are actively loading on your device.

:::

If ads still get through after you turn _Connectivity Assist_ off, contact us at [support@adguard.com](mailto:support@adguard.com) so we can diagnose your setup.

## Alternatives and their limitations

If you prefer not to disable _Connectivity Assist_, two other configurations are sometimes used. These are workarounds with trade-offs, not a fix, and neither is an equal-value replacement for turning it off.

### Native implementation

With _DNS implementation_ set to _Native_, the DNS server is configured directly by iOS rather than AdGuard. In this mode, AdGuard does not establish a local VPN tunnel, which can reduce the possibility of DNS requests being diverted by the system.

However, you lose core features of AdGuard’s DNS protection:

- No local DNS filtering
- No custom DNS rules
- No statistics on DNS requests in AdGuard

Additionally, the _Native_ implementation does not work while a VPN is active.

### Full tunnel

In _Full-Tunnel_ mode, all DNS traffic is routed through AdGuard rather than filtered selectively. While this can prevent traffic from bypassing the tunnel, it comes with significant caveats:

- _Full_ tunnel mode cannot run alongside other VPN apps — no other personal VPN can run at the same time.
- It may cause connection problems: if the chosen DNS server does not respond, internet access will stop working entirely.
- It can negatively affect certain apps and services, such as FaceTime.
