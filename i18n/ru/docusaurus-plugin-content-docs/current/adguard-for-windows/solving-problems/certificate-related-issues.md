---
title: Ошибки, связанные с сертификатом
sidebar_position: 15
---

:::info

В этой статье рассказывается об AdGuard для Windows — многофункциональном блокировщике рекламы, который защищает ваше устройство на системном уровне. To see how it works, download the AdGuard app.

:::

To be able to filter HTTPS traffic and efficiently block ads and trackers, AdGuard generates a special and unique root certificate and installs it into the system storage. [Learn why a certificate is required](https://adguard.com/kb/general/https-filtering/what-is-https-filtering/).

Normally browsers trust the AdGuard certificate once it’s added to the system certificate storage during the installation process. Но в некоторых случаях этого недостаточно, и вы можете столкнуться с предупреждениями или ошибками. This happens most often in Firefox-based browsers like Mozilla Firefox, PaleMoon, Waterfox, etc., or in Yandex Browser.

Вот некоторые распространённые проблемы:

- [Potential Security Risk error in Firefox-based browsers](#potential-security-risk-error-in-firefox-based-browsers)
- [Yandex Browser certificate warning](#yandexbrowser-certificate-warning)
- [Неофициальные дополнения не обновляются в браузерах на базе Firefox](#non-official-add-ons-dont-update-in-firefox-based-browsers)

## Ошибка _«Потенциальная угроза безопасности»_ в браузерах на базе Firefox

![Ошибка, связанная с риском для безопасности](https://cdn.adtidy.org/public/Adguard/kb/en/certificate/cert_error_en.png)

Old Firefox versions, as well as browsers based on them, do not trust certificates from the system storage, but only those from their local storage. Since v68, Firefox trusts the system certificates, but you still can face the “Connection is untrusted” error. Если произойдёт нечто подобное, сначала попробуйте нажать кнопку _Переустановить сертификат_ — она находится на вкладке _Сеть_.

![Reinstall Certificate](https://cdn.adtidy.org/content/kb/ad_blocker/windows/solving-problems/reinstall-certificate.png)

If that doesn’t help, follow the instructions for manually adding the AdGuard certificate to the Firefox storage.

Эта инструкция предназначена для браузера Firefox. Названия кнопок и пунктов меню могут отличаться в других браузерах на основе Firefox.

1. Запустите AdGuard.
2. Go to https://local.adguard.org/cert and click the _Download_ button. Браузер должен начать загрузку файла **cert.cer**.

    :::note

    You can also open the download page by clicking the link in the AdGuard app via _Settings → App settings → Network → HTTPS filtering_.

    :::

    ![Certificate settings](https://cdn.adtidy.org/content/kb/ad_blocker/windows/solving-problems/download-certificate.png)

3. Откройте браузер, а затем откройте _Настройки_.
4. Go to the _Privacy & Security_ tab.
5. Прокрутите вниз до раздела _Сертификаты_ и нажмите кнопку _Просмотр сертификатов_.

    ![View certificates window](https://cdn.adtidy.org/content/kb/ad_blocker/windows/solving-problems/import1.jpeg)

6. Select the _Authorities_ tab.
7. Click _Import...._

    ![Certificate settings — import](https://cdn.adtidy.org/content/kb/ad_blocker/windows/solving-problems/import2.jpeg)

8. Найдите загруженный файл **cert.cer** и нажмите _Открыть_.
9. Установите флажок _Доверять этому центру сертификации при идентификации веб-сайтов_, а затем нажмите _ОК_.

    ![Certificate settings — checkbox](https://cdn.adtidy.org/content/kb/ad_blocker/windows/solving-problems/cert_checkbox.jpg)

You’ve successfully installed AdGuard certificate. Перезапустите браузер, ошибка должна исчезнуть.

## Yandex Browser certificate warning

If you are a user of both AdGuard for Windows and Yandex Browser, you may have come across this warning:

![Yandex certificate warning](https://cdn.adtidy.org/content/kb/ad_blocker/windows/solving-problems/yandex-cert.png)

### Почему это происходит

Both AdGuard and Yandex take users’ security on the Internet very seriously. Текущая политика Яндекса заключается в том, чтобы предупреждать своих пользователей о любом сертификате, который не распознаётся браузером. Это небезосновательно, потому что иногда вредоносные приложения могут внедрять свои собственные сертификаты и использовать их для нанесения вреда системе и кражи личных данных.

Однако AdGuard также добавляет свой сертификат в список доверенных. Это и приводит к появлению предупреждения.

### Как решить проблему

The easiest way is to click the _Go to site_ button. This will tell Yandex Browser to remember AdGuard certificate as a trusted one, at least for a while. Normally, you won’t have to see this message anymore, but it is not beyond the realm of possibility for it to appear occasionally, for whatever reasons. In such cases, simply press the same button again (make sure it is **AdGuard’s certificate**!).

Disabling the HTTPS filtering in AdGuard will also prevent Yandex Browser from showing this message again, but it comes with a big price: all ads that are loaded by HTTPS (including **Yandex’s own ads**) will show up — on such websites as YouTube, Facebook, Instagram, and many more. Мы настоятельно не рекомендуем делать это, если вы хотите сохранить высокое качество блокировки рекламы.

## Неофициальные расширения не обновляются в браузерах на базе Firefox

В браузерах на базе Firefox при включённой HTTPS-фильтрации в AdGuard расширения не из официального каталога Mozilla не могут обновляться. И вот почему.

Чтобы обновить расширения, Firefox проверяет, защищено ли соединение с сервером обновлений сертификатом, выданным доверенным центром сертификации (CA). Браузеры на базе Firefox доверяют сертификатам только от удостоверяющих центров, включённых во встроенный список Mozilla — это мера безопасности для блокирования потенциально небезопасных обновлений.

Сертификат AdGuard, несмотря на то что он безопасный, отсутствует в этом списке. Вот почему домены Mozilla исключены из HTTPS-фильтрации в AdGuard.

Однако неофициальные расширения используют сторонние серверы для обновлений, и они не исключены из HTTPS-фильтрации по умолчанию. Поэтому, когда Firefox проверяет соединение, он видит сертификат AdGuard вместо оригинального — и блокирует обновление.

Если вам нужно проверить наличие обновлений для таких расширений, рассмотрите возможность временно отключить AdGuard.
