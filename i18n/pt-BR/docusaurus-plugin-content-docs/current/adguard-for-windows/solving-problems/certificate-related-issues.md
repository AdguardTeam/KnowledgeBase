---
title: Questões relacionadas a certificados
sidebar_position: 15
---

:::info

Este artigo aborda o AdGuard para Windows, um bloqueador de anúncios multifuncional que protege seu dispositivo a nível de sistema. To see how it works, download the AdGuard app.

:::

To be able to filter HTTPS traffic and efficiently block ads and trackers, AdGuard generates a special and unique root certificate and installs it into the system storage. [Learn why a certificate is required](https://adguard.com/kb/general/https-filtering/what-is-https-filtering/).

Normally browsers trust the AdGuard certificate once it’s added to the system certificate storage during the installation process. Mas, em alguns casos, isso não é suficiente e você pode se deparar com avisos ou erros. This happens most often in Firefox-based browsers like Mozilla Firefox, PaleMoon, Waterfox, etc., or in Yandex Browser.

Here are some common issues:

- [Potential Security Risk error in Firefox-based browsers](#potential-security-risk-error-in-firefox-based-browsers)
- [Yandex Browser certificate warning](#yandexbrowser-certificate-warning)
- [Non-official add-ons don’t update in Firefox-based browsers](#non-official-add-ons-dont-update-in-firefox-based-browsers)

## _Potential Security Risk_ error in Firefox-based browsers

![Security risk error](https://cdn.adtidy.org/public/Adguard/kb/en/certificate/cert_error_en.png)

Old Firefox versions, as well as browsers based on them, do not trust certificates from the system storage, but only those from their local storage. Since v68, Firefox trusts the system certificates, but you still can face the “Connection is untrusted” error. If something like this happens, first try to click the _Reinstall Certificate_ button — you will find it in the _Network_ tab.

![Reinstall Certificate](https://cdn.adtidy.org/content/kb/ad_blocker/windows/solving-problems/reinstall-certificate.png)

If that doesn’t help, follow the instructions for manually adding the AdGuard certificate to the Firefox storage.

Estas instruções são para o navegador Firefox. Os nomes dos botões e itens de menu podem ser diferentes em outros navegadores baseados no Firefox.

1. Execute o AdGuard.
2. Go to https://local.adguard.org/cert and click the _Download_ button. The browser should start downloading **cert.cer** file.

    Proíbe o Google Chrome de enviar sua versão e informações de modificação com solicitações para domínios do Google (incluindo Double Click e Google Analytics).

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

You’ve successfully installed AdGuard certificate. Reinicie o navegador e o erro deverá desaparecer.

## Yandex Browser certificate warning

If you are a user of both AdGuard for Windows and Yandex Browser, you may have come across this warning:

![Yandex certificate warning](https://cdn.adtidy.org/content/kb/ad_blocker/windows/solving-problems/yandex-cert.png)

### Por que isso está acontecendo?

Both AdGuard and Yandex take users’ security on the Internet very seriously. A política atual do Yandex é avisar seus usuários sobre qualquer certificado que não seja reconhecido pelo navegador. Isso não é infundado, porque às vezes aplicativos maliciosos podem injetar seus próprios certificados e usá-los para danificar o sistema e roubar dados privados.

No entanto, o AdGuard também adiciona seu certificado aos confiáveis. Isso leva à mensagem de aviso que você encontrou.

### Como resolver o problema?

The easiest way is to click the _Go to site_ button. This will tell Yandex Browser to remember AdGuard certificate as a trusted one, at least for a while. Normally, you won’t have to see this message anymore, but it is not beyond the realm of possibility for it to appear occasionally, for whatever reasons. In such cases, simply press the same button again (make sure it is **AdGuard’s certificate**!).

Disabling the HTTPS filtering in AdGuard will also prevent Yandex Browser from showing this message again, but it comes with a big price: all ads that are loaded by HTTPS (including **Yandex’s own ads**) will show up — on such websites as YouTube, Facebook, Instagram, and many more. Aconselhamos fortemente que você não o faça se quiser manter a qualidade do bloqueio de anúncios alta.

## Non-official add-ons don’t update in Firefox-based browsers

If you use Firefox-based browsers and have add-ons that aren’t from Mozilla’s official catalog — and HTTPS filtering is enabled in AdGuard — those add-ons won’t be able to update. Here’s why.

To update add-ons, Firefox checks whether the connection to the update server is secured with a certificate issued by a trusted certificate authority (CA). Firefox-based browsers only trust certificates from CAs included in Mozilla’s built-in list — it’s a security measure to block potentially unsafe updates.

AdGuard’s certificate, although secure, isn’t on that list. That is why Mozilla domains are excluded from HTTPS filtering in AdGuard.

However, non-official add-ons use third-party servers for updates, and those are not excluded from HTTPS filtering by default. So when Firefox checks the connection, it sees AdGuard’s certificate instead of the original one — and blocks the update.

If you need to check for updates for such add-ons, consider temporarily disabling AdGuard.
