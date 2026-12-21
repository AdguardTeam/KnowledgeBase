---
title: Защита от трекинга (ранее Антитрекинг)
sidebar_position: 3
---

:::info

Эта статья о Браузерном расширении AdGuard, которое защищает только ваш браузер. [Скачайте приложение AdGuard](https://agrd.io/download-kb-adblock), чтобы защитить устройство целиком

:::

Цель _Защиты от трекинга_ — защитить ваши конфиденциальные личные данные от онлайн-трекеров и мошенников. Существуют небольшие различия в функциях защиты от трекинга между браузерами на базе Chromium, которые поддерживают MV3, и не-Chromium браузерами, которые поддерживают MV2.

_Tracking protection_ in Chromium-based browsers
![Tracking protection in Chromium-based browsers \*border](https://cdn.adtidy.org/content/Kb/ad_blocker/browser_extension/tracking_protection_mv3.png)

_Tracking protection_ in non-Chromium browsers
![Tracking protection in non-Chromium browsers \*border](https://cdn.adtidy.org/content/Kb/ad_blocker/browser_extension/tracking_protection_mv2.png)

Функции _Защиты от трекинга_ не позволяют сайтам видеть поисковые запросы, с помощью которых вы нашли их в интернете, автоматически удаляют сторонние куки и куки сайта. Всем этим функциям посвящена [отдельная статья](/general/stealth-mode).

:::note

Браузерные расширения ограничены конкретным браузером и подвержены его техническим ограничениям. Поэтому они не могут предложить все функции защиты от трекинга, доступные в комплексных приложениях для блокировки рекламы.

:::

:::caution

В расширении AdGuard для браузера параметр _Заблокировать WebRTC_ действует глобально — он либо блокирует, либо разрешает WebRTC для всех сайтов. Этой функцией нельзя управлять для каждого сайта отдельно. Правила исключений, такие как `@@||example.com^$stealth=webrtc`, не действуют в браузерном расширении, поскольку параметр `webrtc` отсутствует среди [поддерживаемых параметров модификатора `$stealth`](/general/ad-filtering/create-own-filters#stealth-modifier). Если вам нужно управлять WebRTC отдельно для каждого сайта, используйте полнофункциональное приложение AdGuard для Windows, Mac или Android.

:::

## Block fingerprinting {#fingerprinting}

Starting with version 5.6, the _General_ section of _Tracking protection_ has the _Block fingerprinting_ option. It slightly changes the images that websites read from a canvas, so websites can’t use them to identify your browser and device. A [separate article](/general/stealth-mode#fingerprinting) describes how it works.

The option is off by default. It works only while AdGuard protection and _Tracking protection_ are on. Changes to the option, the allowlist, and user rules apply to pages you open or reload afterwards.

_Block fingerprinting_ is available in all browsers that AdGuard Browser Extension supports, including Firefox for Android. How early the protection starts depends on the browser:

- In the [MV3 version](/adguard-browser-extension/mv3-version) of the extension and in Firefox 128 or later, the protection starts before the website’s own scripts.
- In the MV2 version for Chromium-based browsers, the protection may start too late on some pages, so a website can read the original image.
- In Firefox versions earlier than 128, the protection starts before the website’s own scripts, except on websites with a strict Content Security Policy: there it may start too late or not at all.

In the MV3 version, _Block fingerprinting_ needs the same browser setting as custom filters: _Allow user scripts_, or _Developer mode_ in Chrome versions prior to 138. While the option is on and the setting is off, AdGuard shows a reminder under the option. Learn [how to enable the setting](/adguard-browser-extension/user-scripts-api). Then return to the _Tracking protection_ page in AdGuard settings: you don’t need to turn the option off and on again.

In private windows, the protection works only if you allow AdGuard to run there.

The protection is off on websites in the [allowlist](/adguard-browser-extension/features/filters#allowlist). With _Invert allowlist_ on, it works only on websites from the list. To turn off only _Block fingerprinting_ for a website and keep other _Tracking protection_ features, add a user rule like `@@||example.com^$stealth=fingerprinting`. Learn more about the [`$stealth` modifier](/general/ad-filtering/create-own-filters#stealth-modifier) and its [limitations](/general/ad-filtering/create-own-filters#stealth-modifier-limitations).

In Firefox, a frame from another website, such as an embedded widget, may not know which page it is on: always in versions earlier than 148, and in later versions when the page hides its address from the frame. Such a frame gets the same result on every website that embeds it, and the allowlist does not turn off the protection in it. To turn off the protection in such a frame, add a rule for the frame’s domain, for example `@@||widget.example.com^$stealth=fingerprinting`.
