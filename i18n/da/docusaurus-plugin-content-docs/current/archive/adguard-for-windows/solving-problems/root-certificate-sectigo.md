---
title: Sådan genoprettes AdGuard på Windows 7 efter rodcertifikatopdateringen
sidebar_position: 3
---

:::info

Denne artikel omhandler AdGuard til Windows, en multifunktionel adblocker, der beskytter enheden på systemniveau. For at se, hvordan den fungerer, [download AdGuard-appen](https://agrd.io/download-kb-adblock)

:::

:::tip

Der kan findes oplysninger om andre [certifikatrelaterede problemer](/archive/adguard-for-windows/solving-problems/connection-not-trusted/) i en dedikeret artikel i AdGuard Vidensbase.

:::

På Windows 7 kan AdGuard muligvis ikke starte efter Windows-opdateringen fra oktober 2026: Appen kan ikke bekræfte signaturen på sine filer og viser fejlen 0x800B0109.

Dette er ikke en fejl i AdGuard til Windows: Den certifikatkæde, v7 er afhængig af, er ikke længere betroet af Windows.

## Hvorfor dette sker

AAA Certificate Services, en ældre rodcertifikatmyndighed driftet af Sectigo, anvender en ældre SHA-1-signaturalgoritme og er gyldig indtil 31. december 2028. Selvom det nominelt stadig er i brug, bliver det allerede fjernet fra de store platformes tillidslagre.

Pr. 26. oktober 2026 fjernede Microsoft AAA Certificate Services-certifikatet fra Windows-tillidslisten i en out-of-band-opdatering. På Windows 7 ødelagde denne fjernelse AdGuard: Appen kunne ikke længere validere sine komponenters signaturer. Validering mislykkedes med `CERT_E_UNTRUSTEDROOT`, og AdGuard ville ikke starte.

Årsagen ligger i certifikatkæden. AdGuards kodesigneringscertifikat er udstedt af Sectigo Public Code Signing CA R36, som er baseret på Sectigo Public Code Signing Root R46. Windows 7 har intet tillidsanker for R46, så roden alene kunne ikke validere certifikatet. Den eneste gyldige sti løb igennem krydscertifikatet for R46 signeret af AAA — hvilket betyder, at kæden afsluttedes ved AAA, netop det certifikat, som Microsoft netop havde fjernet.

Installation af den selvsignerede R46-rod retter problemet. Det opretter en sti, der slutter ved R46 og aldrig berører AAA, så AdGuard starter normalt igen.

## Sådan genoprettes AdGuards funktionalitet på Windows 7

For at installere certifikatet kræves administratorrettigheder på computeren og AdGuard til Windows v7.

### 1. Download certifikatet

Download filen fra det [officielle Sectigo-websted](http://crt.sectigo.com/SectigoPublicCodeSigningRootR46.crt).

### 2. Start installationen

Dobbeltklik på den downloadede fil, og klik på _Installér certifikat_.

### 3. Vælg certifikatlageret

:::caution

Certifikatet skal placeres i _Trusted Root Certification Authorities_, ikke i _Trusted Publishers_. I alle andre lagre vil det ikke hjælpe.

:::

Windows vil advare om, at det ikke kan bekræfte certifikatets udgiver. Dette er forventet for et rodcertifikat — installationen kan blot fortsættes.

1. Vises en Brugerkontokontrol-prompt (UAC), tillad installationen.
2. Vælg _Placér alle certifikater i flg. lager_, og klik på _Gennemse_.
3. Vælg _Betroede rodcertificeringsmyndigheder_ → _OK_.
4. Klik på _Næste_ → _Udfør_.

### 4. Genstart computeren

Efter genstarten bør AdGuard starte normalt.

## Sådan tjekkes, at certifikatet er installeret

1. Klik på _Start_, skriv _certmgr.msc_ i søgefeltet og tryk på _Retur_.
2. Åbn _Betroede rodcertificeringsmyndigheder_ → _Certifikater_.
3. Listen bør indeholde _Sectigo Public Code Signing Root R46_.

## Starter AdGuard stadig ikke

Starter AdGuard stadig ikke efter installation af certifikatet, kontakt supporten via [support@adguard.com](mailto:support@adguard.com) og vedhæft logfilerne: Disse kan findes i `C:\ProgramData\AdGuard`.

:::caution

Disse mapper er skjulte, så de skal først gøres tilgængelige/synlige.

:::

Dette gøres ved at åbne _Start_ → _Kontrolpanel_ → _Udseende og personlige indstillinger_ → _Mappeindstillinger_ → _Vis_. Find dernæst på listen _Avancerede indstillinger_ _Skjulte filer og mapper_ → _Vis skjulte filer, mapper og drev_ → _OK_.

## Til administratorer

Det samme certifikat kan installeres fra en administrator-kommandoprompt:

`certutil -addstore -f Root "SectigoPublicCodeSigningRootR46.crt"`

For at udrulle det på flere computere, anvend Gruppepolitik: _Computeropsætning_ → _Politikker_ → _Windows-indstillinger_ → _Sikkerhedsindstillinger_ → _Politikker for offentlig nøgle_ → _Betroede rodcertifikationsmyndigheder_.

## Sådan fjernes certifikatet

Er der ikke længere behov for certifikatet, gør følgende:

Åbn _certmgr.msc_ → _Betroede rodcertificeringsmyndigheder_ → _Certifikater_ → højreklik på _Sectigo Public Code Signing Root R46_ → _Slet_.

Der er en anden måde at fortsætte på:

Kør `mmc.exe` som administrator → _Fil_ → _Tilføj/Fjern Snap-in_ → _Certifikater_ → _Tilføj_ → _Computerkonto_ → _Næste_ → _Lokal computer_ → _Udfør_ → _OK_. Åbn dernæst _Certifikater (lokal computer)_ → _Betroede rodcertificeringsmyndigheder_ → _Certifikater_ → højreklik på _Sectigo Public Code Signing Root R46_ → _Slet_.
