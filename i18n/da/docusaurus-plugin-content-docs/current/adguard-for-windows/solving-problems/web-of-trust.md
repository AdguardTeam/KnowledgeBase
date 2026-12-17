---
title: Web of Trust understøttes ikke længere
sidebar_position: 14
---

:::info

Denne artikel omhandler AdGuard til Windows, en multifunktionel adblocker, der beskytter enheden på systemniveau. For at se, hvordan den fungerer, [download AdGuard-appen](https://agrd.io/download-kb-adblock)

:::

Web of Trust (WOT)-userscriptet understøttes ikke længere. Vi har omdøbt den til _Web of Trust (udfaset)_ og erstattet dens kode med en tom pladsholder — den kører ikke længere på noget websted.

:::note

Den ses muligvis stadig på listen over udvidelser, men den er helt inaktiv. Den fjernes fra listen over standardudvidelser i en kommende app-opdatering.

:::

## Derfor blev den deaktiveret

Web of Trust-userscriptet gik i stykker og begyndte at forstyrre almindelig browsing: Advarselsmeddelelser ophørte med at blive vist ordentligt, og populære tjenester (såsom Discord) kunne ikke åbnes.

Da Web of Trust afhænger af tredjeparts-API'er og eksterne data, kan vi ikke rette disse fejl i vores ende. For at forhindre ødelagte sider og uventet adfærd erstattede vi scriptet med en inaktiv pladsholder.

## Alternativ: Browsingsikkerhed

For at forblive beskyttet mod skadelige og phishing-websteder, slå _Browsingsikkerhed_ til i _Beskyttelse_.

Browsingsikkerhed advarer, før mistænkelige eller malware-inficerede sider besøges, og blokerer adgang til upålidelige domæner. For detaljer om, hvordan det fungerer, se vores [guide til Browsingsikkerhed](/adguard-for-windows/protection/browsing-security.md).

## Sådan fjernes userscriptet manuelt

Hvis Web of Trust stadig er synlig på listen over udvidelser:

1. Åbn AdGuard til Windows og vælg _Beskyttelse_ på sidebjælken.
2. Klik på _Udvidelser_.
3. Deaktivér _Web of Trust (udfaset)_.
