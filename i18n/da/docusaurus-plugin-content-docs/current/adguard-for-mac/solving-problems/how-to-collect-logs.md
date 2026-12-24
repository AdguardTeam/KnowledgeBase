---
title: Sådan indsamles AdGuard-logger
sidebar_position: 5
---

:::info

Denne artikel omhandler AdGuard til Mac, en multifunktionel adblocker, der beskytter enheden på systemniveau. For at se, hvordan den fungerer, [download AdGuard-appen](https://agrd.io/download-kb-adblock)

:::

:::note

Data og filer indeholdt i logfiler behandles i overensstemmelse med [AdGuard Fortrolighedspolitik](https://adguard.com/en/privacy.html).

:::

For at diagnosticere problemer, som måtte opleves på under brugen af AdGuard til Mac, kan vores kundesupport få behov for appens logfiler. Disse filer indeholder poster over fejl og andre hændelser, som opstår med softwaren. Denne artikel forklarer, hvordan man ændrer logningsniveauet, indsamler logfilerne og indsender dem til supporten.

AdGuard til Mac tilbyder to logningsniveauer: _Standard_ og _Fejlfinding_. Standardlogfiler er som regel tilstrækkelige og nemme at indsamle, men nogle gange har vores supportteam brug for fejlfindingslogfiler til at opspore og rette et problem. Fejlfindingslogning gør appen langsommere, så aktivér den kun, mens problemet forsøges genskabt.

![Logningsniveau](https://cdn.adtidy.org/content/kb/ad_blocker/mac/logging-level.png)

:::note

Alle logningskontroller er på fanen _Avanceret_ i AdGuard-indstillingerne. Forveksl det ikke med knappen _Avancerede indstillinger_ på samme fane — vælgeren _Logningsniveau_, _Eksportér logfiler og systemoplysninger_ og _Nulstil logfiler_ er på selve fanen.

:::

## Indsamling af standardlogfiler {#default-logs}

Har supportteamet ikke anmodet om fejlfindingslogfiler, kan de logfiler, appen indsamler på standardniveauet, være nok:

1. Åbn AdGuard, klik på tandhjulsikonet, og vælg _Avanceret_.

2. Klik på _Eksportér logfiler og systeminfo_.

    ![Eksportér logfiler og systeminfo](https://cdn.adtidy.org/content/kb/ad_blocker/mac/export-logs.png)

3. Gem arkivet og indsend det til [support@adguard.com](mailto:support@adguard.com) med en beskrivelse af problemet.

    ![Gem logfiler](https://cdn.adtidy.org/content/kb/ad_blocker/mac/export-logs-save.png)

## Indsamling af fejlfindingslogfiler {#debug-logs}

1. Åbn AdGuard, klik på tandhjulsikonet, og vælg _Avanceret_.

2. I afsnittet _Logningsniveau_, vælg _Fejlfinding_.

3. Skal arkivet kun indeholde hændelserne vedr. problemet, klik på _Nulstil logfiler_. Dette sletter de logposter, som indtil videre er indsamlet.

4. Genskab problematikken. Notér det nøjagtige tidspunkt — det hjælper vores supportteam med at finde de relevante logposter og løse problemet hurtigere.

5. Klik på _Eksportér logfiler og systeminfo_.

6. I systemdialogboksen, vælg den mappe, hvori arkivet ønskes gemt, og klik på _Gem_.

7. Når eksporten er fuldført, skift logningsniveauet tilbage til _Standard_.

    :::note

    _Fejlfinding_-niveauet gør appen langsommere og producerer meget større logfiler, så lad det ikke være slået til efter eksport af logfilerne.

    :::

8. Indsend arkivet til [support@adguard.com](mailto:support@adguard.com), beskriv problemet og angiv det klokkeslæt, hvor problemet blev genskabt.

**Hvis problemet i stedet ønskes sporet på GitHub:**

Gå til [AdGuard til Mac GitHub-repo'et](https://github.com/AdguardTeam/AdguardForMac/issues) og klik på _Ny problematik_. Indsend dernæst arkivet til [devteam@adguard.com](mailto:devteam@adguard.com). Inkludér klokkeslættet for fejlen og et link til problematikken (eller dens nummer). Alternativt kan arkivet uploades til Google Drive og linket føjes til problematikken.

## Indsamling af logfiler, når AdGuard-appen ikke svarer {#crash-logs}

I tilfælde med behov for at indsamle logfiler, men AdGuard ikke svarer, kan Terminal benyttes. Åbn **Terminal** og eksekvér flg. kommando:

```text
log show --style compact --predicate '(subsystem == "com.adguard.mac.adguard") || (subsystem == "com.adguard.mac.adguard.network-extension")' --info --debug --last 1d > ~/Desktop/adguard-log.log
```

Dette gemmer den seneste dags logfiler i en fil ved navn _log.log_ i mappen, hvorfra terminalen blev startet.

Ophører appen helt med at fungere, kør flg. kommando i Terminal, inden problemet forsøges reproduceret:

```text
defaults write com.adguard.mac.adguard LogStartWithDebug -bool YES
```

Dette aktiverer fejlfindingslogning ved opstart, så appen begynder at skrive logfiler fra start og op til nedbruddet. Efter indsamling af logfilerne, slå fejlfindingslogning ved opstart fra:

```text
defaults delete com.adguard.mac.adguard LogStartWithDebug
```

:::note

AdGuard er dedikeret til beskyttelse af brugerfortrolighed. Vi følger strikst vores [Fortrolighedspolitik](https://adguard.com/privacy/mac.html) og indsamler ingen private oplysninger om brugere. Før indsendelse af logfiler til supportteamet, bedes filen gennemgået, da den også kan indeholde oplysninger, som muligvis ikke ønskes delt. Indeholder den sådanne uønskede oplysninger, anbefaler disse slettet først.

:::
