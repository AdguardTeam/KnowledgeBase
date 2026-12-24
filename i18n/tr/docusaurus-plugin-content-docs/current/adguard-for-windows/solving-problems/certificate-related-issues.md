---
title: Sertifika ile ilgili konular
sidebar_position: 15
---

:::info

Bu makale, cihazınızı sistem düzeyinde koruyan çok işlevli bir reklam engelleyici olan Windows için AdGuard'ı ele alır. To see how it works, download the AdGuard app.

:::

To be able to filter HTTPS traffic and efficiently block ads and trackers, AdGuard generates a special and unique root certificate and installs it into the system storage. [Learn why a certificate is required](https://adguard.com/kb/general/https-filtering/what-is-https-filtering/).

Normally browsers trust the AdGuard certificate once it’s added to the system certificate storage during the installation process. Ancak bazı durumlarda bu yeterli olmaz ve uyarı veya hatalarla karşılaşabilirsiniz. This happens most often in Firefox-based browsers like Mozilla Firefox, PaleMoon, Waterfox, etc., or in Yandex Browser.

İşte bazı yaygın sorunlar:

- [Potential Security Risk error in Firefox-based browsers](#potential-security-risk-error-in-firefox-based-browsers)
- [Yandex Browser certificate warning](#yandexbrowser-certificate-warning)
- [Non-official add-ons don’t update in Firefox-based browsers](#non-official-add-ons-dont-update-in-firefox-based-browsers)

## _Potential Security Risk_ error in Firefox-based browsers

![Security risk error](https://cdn.adtidy.org/public/Adguard/kb/en/certificate/cert_error_en.png)

Old Firefox versions, as well as browsers based on them, do not trust certificates from the system storage, but only those from their local storage. Since v68, Firefox trusts the system certificates, but you still can face the “Connection is untrusted” error. If something like this happens, first try to click the _Reinstall Certificate_ button — you will find it in the _Network_ tab.

![Reinstall Certificate](https://cdn.adtidy.org/content/kb/ad_blocker/windows/solving-problems/reinstall-certificate.png)

If that doesn’t help, follow the instructions for manually adding the AdGuard certificate to the Firefox storage.

Bu talimat Firefox tarayıcısı içindir. Names of buttons and menu items may differ in other Firefox-based browsers.

1. AdGuard'ı çalıştırın.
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

You’ve successfully installed AdGuard certificate. Tarayıcıyı yeniden başlatın; hata ortadan kalkmalıdır.

## Yandex Browser certificate warning

If you are a user of both AdGuard for Windows and Yandex Browser, you may have come across this warning:

![Yandex certificate warning](https://cdn.adtidy.org/content/kb/ad_blocker/windows/solving-problems/yandex-cert.png)

### Bu neden oluyor

Both AdGuard and Yandex take users’ security on the Internet very seriously. Yandex'in mevcut politikası, kullanıcılarını tarayıcı tarafından tanınmayan sertifikalar konusunda uyarmaktır. Bu kanıtlanmamış bir durum değildir, çünkü bazen kötü amaçlı uygulamalar kendi sertifikalarını enjekte edebilir ve bunu sisteme zarar vermek ve özel verileri çalmak için kullanabilir.

Ancak AdGuard, sertifikasını da güvenilir olanların arasına ekler. Bu karşılaştığınız uyarı mesajına yol açar.

### Sorun nasıl çözülür

The easiest way is to click the _Go to site_ button. This will tell Yandex Browser to remember AdGuard certificate as a trusted one, at least for a while. Normally, you won’t have to see this message anymore, but it is not beyond the realm of possibility for it to appear occasionally, for whatever reasons. In such cases, simply press the same button again (make sure it is **AdGuard’s certificate**!).

Disabling the HTTPS filtering in AdGuard will also prevent Yandex Browser from showing this message again, but it comes with a big price: all ads that are loaded by HTTPS (including **Yandex’s own ads**) will show up — on such websites as YouTube, Facebook, Instagram, and many more. Reklam engelleme kalitesini yüksek tutmak istiyorsanız kesinlikle bunu yapmamanızı öneririz.

## Resmi olmayan uzantılar Firefox tabanlı tarayıcılarda güncellenmiyor

Firefox tabanlı tarayıcılar kullanıyorsanız ve Mozilla'nın resmi kataloğundan olmayan eklentileriniz varsa — ve AdGuard'da HTTPS filtreleme etkinse — bu uzantılar güncellenemeyecektir. İşte nedeni.

Uzantıları güncellemek için Firefox, güncelleme sunucusuna olan bağlantının güvenilir bir sertifika yetkilisi (CA) tarafından verilen bir sertifikayla güvenli olup olmadığını kontrol eder. Firefox tabanlı tarayıcılar yalnızca Mozilla'nın yerleşik listesinde yer alan sertifika yetkililerinden gelen sertifikalara güvenir — bu, potansiyel olarak güvenli olmayan güncellemeleri engellemek için alınan bir güvenlik önlemidir.

AdGuard'ın sertifikası güvenli olmasına rağmen bu listede yer almıyor. Bu nedenle Mozilla alan adları AdGuard'da HTTPS filtrelemeden hariç tutulur.

Ancak resmi olmayan uzantılar güncellemeler için üçüncü taraf sunucularını kullanır ve bunlar varsayılan olarak HTTPS filtrelemesinin dışında değildir. Yani Firefox bağlantıyı kontrol ettiğinde orijinal sertifika yerine AdGuard'ın sertifikasını görüyor — ve güncellemeyi engelliyor.

Bu tür uzantılar için güncellemeleri denetlemeniz gerekiyorsa, AdGuard'ı geçici olarak devre dışı bırakmayı düşünün.
