---
title: Problémy související s certifikátem
sidebar_position: 15
---

:::info

Tento článek popisuje AdGuard pro Windows, multifunkční blokátor reklam, který chrání vaše zařízení na úrovni systému. To see how it works, download the AdGuard app.

:::

To be able to filter HTTPS traffic and efficiently block ads and trackers, AdGuard generates a special and unique root certificate and installs it into the system storage. [Learn why a certificate is required](https://adguard.com/kb/general/https-filtering/what-is-https-filtering/).

Normally browsers trust the AdGuard certificate once it’s added to the system certificate storage during the installation process. V některých případech to však nestačí a můžete narazit na varování nebo chyby. This happens most often in Firefox-based browsers like Mozilla Firefox, PaleMoon, Waterfox, etc., or in Yandex Browser.

Zde jsou některé běžné problémy:

- [Potential Security Risk error in Firefox-based browsers](#potential-security-risk-error-in-firefox-based-browsers)
- [Yandex Browser certificate warning](#yandexbrowser-certificate-warning)
- [Non-official add-ons don’t update in Firefox-based browsers](#non-official-add-ons-dont-update-in-firefox-based-browsers)

## _Potential Security Risk_ error in Firefox-based browsers

![Security risk error](https://cdn.adtidy.org/public/Adguard/kb/en/certificate/cert_error_en.png)

Old Firefox versions, as well as browsers based on them, do not trust certificates from the system storage, but only those from their local storage. Since v68, Firefox trusts the system certificates, but you still can face the “Connection is untrusted” error. If something like this happens, first try to click the _Reinstall Certificate_ button — you will find it in the _Network_ tab.

![Reinstall Certificate](https://cdn.adtidy.org/content/kb/ad_blocker/windows/solving-problems/reinstall-certificate.png)

If that doesn’t help, follow the instructions for manually adding the AdGuard certificate to the Firefox storage.

Tento návod je určen pro prohlížeč Firefox. Názvy tlačítek a položek menu se mohou v různých prohlížečích Firefox lišit.

1. Spusťte AdGuard.
2. Go to https://local.adguard.org/cert and click the _Download_ button. The browser should start downloading **cert.cer** file.

    Zakazuje prohlížeči Google Chrome odesílat informace o verzi a modifikaci s požadavky na domény Google (včetně DoubleClick a Google Analytics).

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

You’ve successfully installed AdGuard certificate. Restartujte prohlížeč a chyba by měla zmizet.

## Yandex Browser certificate warning

If you are a user of both AdGuard for Windows and Yandex Browser, you may have come across this warning:

![Yandex certificate warning](https://cdn.adtidy.org/content/kb/ad_blocker/windows/solving-problems/yandex-cert.png)

### Proč k tomu došlo

Both AdGuard and Yandex take users’ security on the Internet very seriously. Současná politika společnosti Yandex je varovat uživatele před certifikátem, který není prohlížečem rozpoznán. Není to nepodložené, protože někdy mohou škodlivé aplikace vložit vlastní certifikáty a využít je k poškození systému a krádeži soukromých dat.

AdGuard však mezi důvěryhodné certifikáty přidává také svůj certifikát. To vede k varovné zprávě, na kterou jste narazili.

### Jak tento problém vyřešit

The easiest way is to click the _Go to site_ button. This will tell Yandex Browser to remember AdGuard certificate as a trusted one, at least for a while. Normally, you won’t have to see this message anymore, but it is not beyond the realm of possibility for it to appear occasionally, for whatever reasons. In such cases, simply press the same button again (make sure it is **AdGuard’s certificate**!).

Disabling the HTTPS filtering in AdGuard will also prevent Yandex Browser from showing this message again, but it comes with a big price: all ads that are loaded by HTTPS (including **Yandex’s own ads**) will show up — on such websites as YouTube, Facebook, Instagram, and many more. Pokud chcete zachovat vysokou kvalitu blokování reklam, důrazně vám to nedoporučujeme.

## V prohlížečích Firefox se neaktualizují neoficiální doplňky

Pokud používáte prohlížeče Firefox a máte doplňky, které nejsou z oficiálního katalogu Mozilly — a v AdGuardu je povoleno filtrování HTTPS — tyto doplňky nebude možné aktualizovat. Zde je důvod.

Při aktualizaci doplňků Firefox kontroluje, zda je připojení k aktualizačnímu serveru zabezpečeno certifikátem vydaným důvěryhodnou certifikační autoritou. Prohlížeče založené na prohlížeči Firefox důvěřují pouze certifikátům certifikačních autorit zařazených do integrovaného seznamu Mozilly — jedná se o bezpečnostní opatření k blokování potenciálně nebezpečných aktualizací.

Certifikát AdGuardu, ačkoliv je zabezpečený, není na tomto seznamu. Proto jsou domény Mozilla z filtrování HTTPS v AdGuardu vyloučeny.

Neoficiální doplňky však používají pro aktualizace servery třetích stran a ty nejsou ve výchozím nastavení z filtrování HTTPS vyloučeny. Když tedy Firefox kontroluje připojení, vidí místo původního certifikátu certifikát AdGuard — a aktualizaci zablokuje.

Pokud potřebujete zkontrolovat aktualizace takových doplňků, zvažte dočasné vypnutí AdGuardu.
