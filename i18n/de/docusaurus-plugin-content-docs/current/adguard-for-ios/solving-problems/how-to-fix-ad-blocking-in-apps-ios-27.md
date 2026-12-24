---
title: Wie man Werbeblockierung in Apps unter iOS 27 behebt
sidebar_position: 6
---

:::info

Dieser Artikel behandelt AdGuard für iOS, einem multifunktionalen Werbeblocker, der Ihr Gerät auf Systemebene schützt. Um die Funktionsweise aus erster Hand zu erfahren, [laden Sie die AdGuard-App herunter](https://agrd.io/download-kb-adblock).

:::

Selbst bei aktiviertem [DNS-Schutz](/adguard-for-ios/features/dns-protection/) kann es vorkommen, dass Sie in Apps und anderen Browsern als Safari auf Werbung stoßen. Auf Geräten mit iOS 27 oder neuer mit der _AdGuard_-DNS-Implementierung im Modus _Split-Tunnel_ kann die Systemfunktion _Verbindungshilfe_ den DNS-Schutz beeinträchtigen.

Da dies ein bekanntes Problem ist, zeigt AdGuard proaktiv einen einmaligen Warndialog an — **Verbindungshilfe kann die Werbeblockierung beeinträchtigen** — wenn alle folgenden Bedingungen erfüllt sind:

- Auf dem Gerät läuft iOS 27 oder höher
- _DNS-Schutz_ ist aktiviert
- _DNS-Implementierung_ ist auf _AdGuard_ eingestellt
- _Tunnel-Modus_ ist auf _Split_ eingestellt
- Die Warnung wurde bisher weder angezeigt noch geschlossen

![Warndialog der Verbindungshilfe](https://cdn.adtidy.org/content/kb/ad_blocker/iOS/connectivity-assist-warning-new.png)

Dieser Hinweis kann auf dem Hauptbildschirm, dem Bildschirm _Schutz_ oder dem Bildschirm _DNS-Schutz_ erscheinen. Dies weist lediglich auf einen potenziellen Konflikt hin: iOS schränkt Drittanbieter-Apps beim Auslesen von Systemschaltern ein, sodass AdGuard nicht erkennen kann, ob die _Verbindungshilfe_ tatsächlich aktiviert ist. Wenn Sie den Dialog bereits geschlossen haben, wird er nicht mehr angezeigt.

:::note

Die Werbeblockierung in Safari funktioniert möglicherweise weiterhin normal, selbst wenn Werbung in anderen Apps erscheint. Safari verwendet Inhaltsblockierungsregeln direkt im Browser, die unabhängig vom DNS-Schutz arbeiten und vom Netzwerk-Routing nicht beeinflusst werden.

:::

## Was ist Verbindungshilfe und warum sie wichtig ist

In iOS 27 hat Apple _WLAN-Unterstützung_ in _Verbindungshilfe_ umbenannt und nach _Einstellungen_ → _WLAN_ verschoben. Wenn diese Funktion aktiviert ist, kann Ihr Gerät mobile Daten nutzen, um die WLAN-Verbindung zu ergänzen, wenn die drahtlose Verbindung langsam oder instabil ist.

Dieser Mechanismus steht im direkten Konflikt mit dem DNS-Schutz. Wenn eine App über WLAN eine Werbedomain anfragt, erreicht die Abfrage den lokalen Tunnel von AdGuard und wird wie erwartet blockiert. Da jedoch keine gültige Antwort zurückgegeben wird, interpretiert iOS die Blockierung fälschlicherweise als Fehler bei der Netzwerkauflösung im WLAN. _Verbindungshilfe_ greift dann ein und wiederholt automatisch genau dieselbe DNS-Anfrage über das Mobilfunknetzwerk. Im _Split-Tunnel_-Modus umgeht dieser Mobilfunk-Fallback den lokalen VPN-Tunnel von AdGuard vollständig. Infolgedessen wird die Werbedomain über mobile Daten ungefiltert aufgelöst und Werbung schlüpft durch.

## So beheben Sie dieses Problem

1. Öffne die iOS-App _Einstellungen_.
2. Tippen Sie auf _WLAN_ und stellen Sie sicher, dass WLAN aktiviert ist.
3. Scrollen Sie nach unten zu _Verbindungshilfe_ und deaktivieren Sie ihn. Wenn diese Option nicht sichtbar ist, stellen Sie sicher, dass _Mobile Daten_ (oder _Mobilfunk_) in den _Einstellungen_ aktiviert ist, damit der Schalter angezeigt wird.
4. Überprüfen Sie das Ergebnis: Öffnen Sie die Apps oder Websites, in denen zuvor Werbung angezeigt wurde, um zu bestätigen, dass sie nicht mehr geladen wird.

:::note

Verwenden Sie nicht den Bildschirm _Aktivität_, um die Fehlerbehebung zu überprüfen. AdGuard protokolliert blockierte DNS-Anfragen auf der WLAN-Benutzeroberfläche, unabhängig davon, ob iOS den Tunnel anschließend über Mobilfunk umgeht. Infolgedessen zeigt das Protokoll _Aktivität_ blockierte Anfragen an, selbst wenn auf Ihrem Gerät aktiv Werbung geladen wird.

:::

Wenn weiterhin Werbung durchkommt, nachdem Sie die _Verbindungshilfe_ ausgeschaltet haben, kontaktieren Sie uns unter [support@adguard.com](mailto:support@adguard.com), damit wir Ihr Setup diagnostizieren können.

## Alternativen und ihre Grenzen

Wenn Sie die _Verbindungshilfe_ lieber nicht deaktivieren möchten, werden manchmal zwei andere Konfigurationen verwendet. Dies sind Workarounds mit Kompromissen, keine dauerhafte Lösung, und keiner von beiden ist ein gleichwertiger Ersatz für das Deaktivieren.

### Native Implementierung

Wenn die _DNS-Implementierung_ auf _Nativ_ eingestellt ist, wird der DNS-Server direkt von iOS statt von AdGuard konfiguriert. In diesem Modus baut AdGuard keinen lokalen VPN-Tunnel auf, was die Wahrscheinlichkeit verringern kann, dass DNS-Anfragen vom System umgeleitet werden.

Sie verlieren jedoch Kernfunktionen des DNS-Schutzes von AdGuard:

- Keine lokale DNS-Filterung
- Keine benutzerdefinierten DNS-Regeln
- Keine Statistiken zu DNS-Anfragen in AdGuard

Darüber hinaus funktioniert die _native_ Implementierung nicht, wenn ein VPN aktiv ist.

### Full-Tunnel

Im _Full-Tunnel_-Modus wird der gesamte DNS-Datenverkehr über AdGuard geleitet, anstatt selektiv gefiltert zu werden. Während dies verhindern kann, dass Datenverkehr den Tunnel umgeht, bringt es erhebliche Einschränkungen mit sich:

- Der _Full_-Tunnel-Modus kann nicht neben anderen VPN-Apps ausgeführt werden — es kann kein anderes persönliches VPN gleichzeitig ausgeführt werden.
- Es kann zu Verbindungsproblemen führen: Wenn der ausgewählte DNS-Server nicht antwortet, funktioniert der Internetwork-Zugang überhaupt nicht mehr.
- Es kann sich negativ auf bestimmte Apps und Dienste wie FaceTime auswirken.
