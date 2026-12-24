---
title: Zertifikatsbezogene Probleme
sidebar_position: 15
---

:::info

Dieser Artikel behandelt AdGuard für Windows, einem multifunktionalen Werbeblocker, der Ihr Gerät auf Systemebene schützt. To see how it works, download the AdGuard app.

:::

To be able to filter HTTPS traffic and efficiently block ads and trackers, AdGuard generates a special and unique root certificate and installs it into the system storage. [Learn why a certificate is required](https://adguard.com/kb/general/https-filtering/what-is-https-filtering/).

Normally browsers trust the AdGuard certificate once it’s added to the system certificate storage during the installation process. In manchen Fällen reicht dies jedoch nicht aus, und Sie können auf Warnungen oder Fehler stoßen. This happens most often in Firefox-based browsers like Mozilla Firefox, PaleMoon, Waterfox, etc., or in Yandex Browser.

Hier einige häufig auftretende Probleme:

- [Potential Security Risk error in Firefox-based browsers](#potential-security-risk-error-in-firefox-based-browsers)
- [Yandex Browser certificate warning](#yandexbrowser-certificate-warning)
- [Non-official add-ons don’t update in Firefox-based browsers](#non-official-add-ons-dont-update-in-firefox-based-browsers)

## _Potential Security Risk_ error in Firefox-based browsers

![Security risk error](https://cdn.adtidy.org/public/Adguard/kb/en/certificate/cert_error_en.png)

Old Firefox versions, as well as browsers based on them, do not trust certificates from the system storage, but only those from their local storage. Since v68, Firefox trusts the system certificates, but you still can face the “Connection is untrusted” error. If something like this happens, first try to click the _Reinstall Certificate_ button — you will find it in the _Network_ tab.

![Reinstall Certificate](https://cdn.adtidy.org/content/kb/ad_blocker/windows/solving-problems/reinstall-certificate.png)

If that doesn’t help, follow the instructions for manually adding the AdGuard certificate to the Firefox storage.

Diese Anleitung gilt für den Firefox-Browser. Die Namen der Schaltflächen und Menüpunkte können in anderen Firefox-basierten Browsern abweichen.

1. Starten Sie AdGuard.
2. Go to https://local.adguard.org/cert and click the _Download_ button. The browser should start downloading **cert.cer** file.

    :::note

    You can also open the download page by clicking the link in the AdGuard app via _Settings → App settings → Network → HTTPS filtering_.

    :::

    ![Certificate settings](https://cdn.adtidy.org/content/kb/ad_blocker/windows/solving-problems/download-certificate.png)

3. Open your browser and then open _Settings_.
4. Go to the _Privacy & Security_ tab.
5. Scroll down to _Certificates_ and click the _View Certificates_ button.

    ![View certificates window](https://cdn.adtidy.org/content/kb/ad_blocker/windows/solving-problems/import1.jpeg)

6. Select the _Authorities_ tab.
7. Click _Import...._

    ![Certificate settings — import](https://cdn.adtidy.org/content/kb/ad_blocker/windows/solving-problems/import2.jpeg)

8. Browse the downloaded **cert.cer** file and click _Open_.
9. Check the _Trust this CA to identify websites_ box and then click _OK_.

    ![Certificate settings — checkbox](https://cdn.adtidy.org/content/kb/ad_blocker/windows/solving-problems/cert_checkbox.jpg)

You’ve successfully installed AdGuard certificate. Starten Sie den Browser neu und der Fehler sollte behoben sein.

## Yandex Browser certificate warning

If you are a user of both AdGuard for Windows and Yandex Browser, you may have come across this warning:

![Yandex certificate warning](https://cdn.adtidy.org/content/kb/ad_blocker/windows/solving-problems/yandex-cert.png)

### Warum geschieht das?

Both AdGuard and Yandex take users’ security on the Internet very seriously. Derzeit warnt Yandex vor jedem Zertifikat, das vom Browser nicht erkannt wird. Dies ist nicht unbegründet, denn manchmal können böswillige Anwendungen ihre eigenen Zertifikate einschleusen und dies nutzen, um das System zu schädigen und private Daten zu stehlen.

AdGuard fügt jedoch auch sein Zertifikat zu den vertrauenswürdigen Zertifikaten hinzu. Dies führt zu der Warnmeldung, die Sie erhalten haben.

### So kann das Problem gelöst werden

The easiest way is to click the _Go to site_ button. This will tell Yandex Browser to remember AdGuard certificate as a trusted one, at least for a while. Normally, you won’t have to see this message anymore, but it is not beyond the realm of possibility for it to appear occasionally, for whatever reasons. In such cases, simply press the same button again (make sure it is **AdGuard’s certificate**!).

Disabling the HTTPS filtering in AdGuard will also prevent Yandex Browser from showing this message again, but it comes with a big price: all ads that are loaded by HTTPS (including **Yandex’s own ads**) will show up — on such websites as YouTube, Facebook, Instagram, and many more. Wir raten dringend davon ab, wenn Sie die Qualität der Werbeblockierung hoch halten möchten.

## Nicht-offizielle Add-ons lassen sich in Firefox-basierten Browsern nicht aktualisieren

Wenn Sie Firefox-basierte Browser verwenden und Add-ons nutzen, die nicht aus Mozillas offiziellem Katalog stammen — und die HTTPS-Filterung in AdGuard aktiviert ist — können diese Add-ons nicht aktualisiert werden. Hier ist der Grund dafür.

Um Add-ons zu aktualisieren, prüft Firefox, ob die Verbindung zum Update-Server durch ein Zertifikat gesichert ist, das von einer vertrauenswürdigen Zertifizierungsstelle (CA) ausgestellt wurde. Firefox-basierte Browser vertrauen nur Zertifikaten von Zertifizierungsstellen, die in Mozillas integrierter Liste enthalten sind — eine Sicherheitsmaßnahme, um potenziell unsichere Aktualisierungen zu verhindern.

Das Zertifikat von AdGuard ist zwar sicher, ist aber nicht in dieser Liste enthalten. Aus diesem Grund sind Mozilla-Domains von der HTTPS-Filterung im AdGuard ausgeschlossen.

Nicht-offizielle Add-ons verwenden jedoch Server von Drittanbietern für Updates, und diese sind nicht standardmäßig von der HTTPS-Filterung ausgeschlossen. Sobald Firefox die Verbindung überprüft, wird er erkennt, dass das AdGuard-Zertifikat anstelle des Originalzertifikats verwendet wird und unterbindet das Update.

Wenn Sie Updates für solche Add-ons benötigen, sollten Sie AdGuard vorübergehend deaktivieren.
