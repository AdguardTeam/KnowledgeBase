---
title: Sådan oprettes egne adblockingfiltre
sidebar_position: 5
toc_min_heading_level: 2
toc_max_heading_level: 4
---

:::info

I denne artikel forklarer vi, hvordan der skrives tilpassede filtreringsregler til brug i AdGuard-produkter. For at teste reglerne, [download AdGuard-appen](https://agrd.io/download-kb-adblock)

:::

Et filter er et sæt filtreringsregler anvendt på specifikt indhold, såsom bannere eller pop op-vinduer. AdGuard har en liste over standardfiltre oprettet af teamet. Vi forbedrer og opdaterer dem konstant og stræber efter at opfylde behovene hos de fleste af vores brugere.

AdGuard muliggør at oprette egne tilpassede filtre ved brug samme type regler som i vores egne filtre.

Til at beskrive syntaksen for vores filtreringsregler bruges [Augmented BNF for Syntax Specifications](https://tools.ietf.org/html/rfc5234), men vi følger ikke altid denne specifikation slavisk.

:::info

Oprindeligt var AdGuards syntaks baseret på Adblock Plus-regelsyntaksen. Senere blev den udvidet med nye regeltyper for bedre annoncefiltrering. Visse dele af denne artikel om reglerne, som er fælles for både AdGuard og ABP, stammer fra [Adblock Plus-vejledningen til, hvordan der skrives filtre](https://adblockplus.org/en/filters).

:::

## Kommentarer

Enhver linje startende med et udråbstegn udgør en kommentar. På listen over regler vises den med grå. AdGuard ignorerer denne linje, så der kan skrives, hvad der ønskes. En kommentarer beskriver, hvad en regel gør, og den placeres normalt over reglen.

F.eks.:

```adblock
! Dette er en kommentar. Under denne linje er der en egentlig filtreringsregel.
||example.org^
```

## Eksempler

### Blokering efter domænenavn

![Blokering efter domænenavn](https://cdn.adtidy.org/content/kb/ad_blocker/general/0_blocking_domain.svg)

**Denne regel blokerer:**

- `https://example.org/ad1.gif`
- `https://subdomain.example.org/ad1.gif`
- `https://ads.example.org:8000/`

**Denne regel blokerer ikke:**

- `https://ads.example.org.us/ad1.gif`
- `https://example.com/redirect/https://ads.example.org/`

Som standard virker sådanne regler ikke for dokumentforespørgsler. Det betyder, at reglen `||example.org^` blokerer en forespørgsel til `example.org`, når domænet forsøges tilgået fra et andet websted, men skrives `example.org` på adresselbjælken, og det forsøges tilgået, åbnes webstedet. For at blokere dokumentforespørgslen skal der bruges en regel med modifikatoren [`$document`](#document-modifier): `||example.org^$document`.

### Blokering af præcis adresse

![Blokering af præcis adresse](https://cdn.adtidy.org/content/kb/ad_blocker/general/1_exact_address.svg)

**Denne regel blokerer:**

- `https://example.org/`

**Denne regel blokerer ikke:**

- `https://example.org/banner/img`

### Basisregelmodifikatorer {#basic-rule-modifiers-examples}

Filtreringsregler understøtter adskillige modifikatorer, som muliggør at finjustere regeladfærden. Eksempel på en regel med nogle simple modifikatorer.

![Basisregelmodifikatorer](https://cdn.adtidy.org/content/kb/ad_blocker/general/2_basic_rule_options.svg)

**Denne regel blokerer:**

- `https://example.org/script.js`, hvis dette script indlæses fra `example.com`.

**Denne regel blokerer ikke:**

- `https://example.org/script.js`, hvis dette script indlæses fra `example.org`.
- `https://eksempel.org/banner.png`, da det ikke er et script.

### Afblokering af en adresse

![Afblokering af en adresse](https://cdn.adtidy.org/content/kb/ad_blocker/general/3_basic_exception.svg)

**Denne regel afblokerer:**

- `http://eksempel.org/banner.png`, selv hvis der findes en blokeringsregel for adressen.

Blokeringsregler med modifikatoren [`$important`](#important-modifier) kan tilsidesætte undtagelser.

### Afblokering af et helt websted

![Afblokering af et helt websted](https://cdn.adtidy.org/content/kb/ad_blocker/general/4_unblock_entire_website.svg)

**Denne regel afblokerer**

- Den deaktiverer alle kosmetiske regler på `example.com`.
- Den afblokerer alle forespørgsler sendt fra webstedet, selv hvis der findes blokeringsregler matchende disse forespørgsler.

### Kosmetisk regel

![Kosmetisk regel](https://cdn.adtidy.org/content/kb/ad_blocker/general/5_cosmetic_rules.svg)

Kosmetiske regler er baseret på et særligt sprog kaldet CSS, hvilket enhver webbrowser forstår. Grundlæggende føjer den en ny CSS-typografi til webstedet beregnet på at skjule bestemte elementer. Der kan læses mere om CSS generelt [hér](https://developer.mozilla.org/en-US/docs/Learn/CSS/Introduction_to_CSS/Selectors).

AdGuard [udvider CSS](#extended-css-selectors), hvilket lader filterudviklere håndtere meget mere komplekse tilfælde. Brug af disse udvidede regler kræver dog, at almindelig CSS mestres.

**Populære CSS-vælgere**

| Navn                       | CSS-vælger                        | Beskrivelse                                                                                                                                                                                                            |
| -------------------------- | --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ID-vælger                  | `#banners`                        | Matcher alle elementer med `id`-attributten svarende til `bannere`.<br/>![ID-vælger](https://cdn.adtidy.org/public/Adguard/kb/en/rules_syntax/css_id_selector.png)                                               |
| Class-vælger               | `.banners`                        | Matcher alle elementer med `class`-attributten indeholdende `banners`.<br/>![Class-vælger](https://cdn.adtidy.org/public/Adguard/kb/en/rules_syntax/css_class_selector.png)                                      |
| Attributvælger             | `div[class="banners"]`            | Matcher alle `div`-elementer med `class`-attributten **nøjagtigt lig med** `banners`.<br/>![Attributvælger](https://cdn.adtidy.org/public/Adguard/kb/en/rules_syntax/css_class_attr.png)                         |
| Attributunderstrengsvælger | `div[class^="advert1"]`           | Matcher alle `div`-elementer med attributten `class` **startende med** strengen `advert1`.<br/>![Attributunderstrengsvælger](https://cdn.adtidy.org/public/Adguard/kb/en/rules_syntax/css_class_attr_start.png)  |
| Attributunderstrengsvælger | `div[class$="banners_ads"]`       | Matcher alle `div`-elementer med attributten `class` **sluttende med** strengen `banner_ads`.<br/>![Attributunderstrengsvælger](https://cdn.adtidy.org/public/Adguard/kb/en/rules_syntax/css_class_attr_end.png) |
| Attributunderstrengsvælger | `a[href^="https://example.com/"]` | Matcher alle links indlæst fra domænet `http://example.com/`.<br/>![Attributunderstrengsvælger](https://cdn.adtidy.org/public/Adguard/kb/en/rules_syntax/css_attr_start.png)                                     |
| Attributvælger             | `a[href="https://example.com/"]`  | Matcher alle links til **den eksakte** `http://example.com/`-adresse.<br/>![Attributvælger](https://cdn.adtidy.org/public/Adguard/kb/en/rules_syntax/css_attr_equal.png)                                         |

## Restriktioner og begrænsninger

### Betroede filtre {#trusted-filters}

Visse regler kan kun bruges i betroede filtre. Denne kategori omfatter:

- filterlister [oprettet af AdGuard-teamet](../adguard-filters),
- tilpassede filterlister installeret som `betroede`,
- brugerregler.
- prægodkendte tredjepartsfilterlister tilgængelige via fanen *Filtre*.

### AdGuard Mini til Android

AdGuard Mini til Android (tidligere AdGuard Content Blocker) er en udvidelse til Samsung- og Yandex-webbrowsere, der kan installeres fra Google Play. Den skal ikke forveksles med den fuldt funktionelle AdGuard til Android, der kun kan downloades fra [vores websted](https://adguard.com/adguard-android/overview.html). Desværre er mulighederne i AdGuard Mini til Android begrænset af, hvad webbrowserne tillader, og de understøtter kun en gammel Adblock Plus-filtersyntaks:

- Basisblokeringsregler med flg. modifikatorer: `$domain`, `$third-party`, [indholdstypemodifikatorer](#content-type-modifiers).
- Basisundtagelsesregler med flg. modifikatorer: `$document`, `$elemhide`.
- Basis [elementskjulningsregler](#cosmetic-elemhide-rules) uden udvidet CSS-understøttelse.

Grundet ovennævnte begrænsninger nævnes AdGuard Mini til Android ikke i kompatibilitetsnoterne.

### SafariConverterLib {#safari-converter-lib}

Målet med Safari Converter er at understøtte AdGuard-filtreringsregelsyntaks så meget som muligt, men der er stadig begrænsninger og mangler, som er svære at overvinde.

#### Basisregler (netværk)

Safari Converter understøtter et betydeligt udvalg af [basisregler](#basic-rules) og understøtter bestemt de vigtigste typer af disse regler.

##### Understøttet med begrænsninger {#safari-converter--basic--supported-with-limitations}

- [Regulære udtryk-regler](#regexp-support) er begrænset til udvalget af regex [understøttet af Safari](https://developer.apple.com/documentation/safariservices/creating-a-content-blocker#Capture-URLs-by-pattern).

- `$domain` - [domæne-modifikator](#domain-modifier) understøttes med flere begrænsninger.

    - Det er umuligt at blande tilladte og ikke-tilladte domæner (såsom `$domain=example.org|~sub.example.org`). Stem venligst for [funktionsanmodningen](https://bugs.webkit.org/show_bug.cgi?id=226076) til WebKit for at ophæve denne begrænsning.
    - "Ethvert TLD" (dvs. `domæne.*`) understøttes ikke fuldt ud. I den nuværende implementering erstatter konverteren blot `.*` med de 100 mest populære TLD'er. Denne implementering forbedres [i fremtiden](https://github.com/AdguardTeam/SafariConverterLib/issues/20#issuecomment-2532818732).
    - Brug af regulære udtryk i `$domain` understøttes ikke, men det forbedres også [i fremtiden](https://github.com/AdguardTeam/SafariConverterLib/issues/20#issuecomment-2532818732).

- `$denyallow` - denne modifikator understøttes via konvertering af `$denyallow`-reglen til et sæt af regler (én blokeringsregel + flere afblokeringsregler).

  Grundet denne begrænsning er `$denyallow` kun tilladt, når reglen også har `$domain`-modifikatoren.

    - Den generiske regel `*$denyallow=x.com,image,domain=a.com` konverteres til:

    ```adblock
    *$image,domain=a.com
    @@||x.com$image,domain=a.com
    ```

    - Reglen `/banner.png$image,denyallow=test1.com|test2.com,domain=example.org` konverteres til:

    ```adblock
    /banner.png$image,domain=example.org
    @@||test1.com/banner.png$image,domain=example.org
    @@||test1.com/*/banner.png$image,domain=example.org
    @@||test2.com/banner.png$image,domain=example.org
    @@||test2.com/*/banner.png$image,domain=example.org
    ```

    - Regler uden `$domain` er **uunderstøttet**: `$denyallow=a.com|b.com`.

- `$popup` - pop op-regler understøttes, men de er grundlæggende de samme som `$document`-blokeringsregler og vil ikke forsøge at lukke fanen.

- Undtagelsesregler (`@@`) deaktiverer kosmetisk filtrering på matchende domæner.

  Undtagelsesregler i Safari er afhængige af regeltypen `ignore-previous-rules`, så for at få det til at fungere, skal reglerne arrangeres i en bestemt rækkefølge. Undtagelsesregler uden modifikatorer placeres i slutningen af listen, og derfor deaktiverer de ikke kun URL-blokering, men også kosmetiske regler.

  Denne begrænsning kan ophæves, hvis [#70](https://github.com/AdguardTeam/SafariConverterLib/issues/70) implementeres.

- `$urlblock`, `$genericblock` er grundlæggende det samme som `$document`, dvs. den deaktiverer alle former for filtrering på websteder.

  Disse begrænsninger kan ophæves, når [#69](https://github.com/AdguardTeam/SafariConverterLib/issues/69) og [#71](https://github.com/AdguardTeam/SafariConverterLib/issues/71) implementeres.

- `$content` giver ingen mening ift. Safari, da HTML-filtreringsregler ikke understøttes, så den medtages kun af kompatibilitetshensyn. Regler med modifikatoren `$content` er begrænset til ressourcetypen `dokument`.

- `$specifichide` implementeres ved at skanne eksisterende elementskjulningsregler og fjerne måldomænet fra deres `if-domain`-struktur.

    - `$specifichide`-regler SKAL være målrettet et domæne, dvs. ligne dette: `||example.org^$specifichide`. Regler med mere specifikke mønstre kasseres, dvs. `||example.org/path$specifichide` er uunderstøttet.
    - `$specifichide`-regler dækker kun regler, som er målrettet det samme domæne som reglen selv, underdomæner ignoreres. Dvs. reglen `@@||example.org^$specifichide` deaktiverer `example.org##.banner`, men ignorerer `sub.example.org##.banner`. Denne begrænsning kan ophæves, hvis [#72](https://github.com/AdguardTeam/SafariConverterLib/issues/72) implementeres.

- Modifikatorerne `urlblock`, `genericblock`, `generichide`, `elemhide`, `specifichide` og `jsinject` kan kun bruges som én enkelt modifikator i en regel. Denne begrænsning kan blive ophævet i fremtiden: [#73](https://github.com/AdguardTeam/SafariConverterLib/issues/73).

- `$websocket` (fuldt understøttet fra Safari 15).

- `$ping` (fuldt understøttet fra Safari 14).

##### Uunderstøttet

- `$app`
- `$header`
- `$method`
- `$strict-first-party` (vil blive understøttet i fremtiden: [#64](https://github.com/AdguardTeam/SafariConverterLib/issues/64))
- `$strict-third-party` (vil blive understøttet i fremtiden: [#65](https://github.com/AdguardTeam/SafariConverterLib/issues/65))
- `$to` (vil blive understøttet i fremtiden: [#60](https://github.com/AdguardTeam/SafariConverterLib/issues/60))
- `$extension`
- `$stealth`
- `$cookie` (delvis understøttelse i fremtiden: [#54](https://github.com/AdguardTeam/SafariConverterLib/issues/54))
- `$csp`
- `$hls`
- `$inline-script`
- `$inline-font`
- `$jsonprune`
- `$xmlprune`
- `$network`
- `$permissions`
- `$redirect`
- `$redirect-rule`
- `$referrerpolicy`
- `$removeheader`
- `$removeparam`
- `$replace`
- `$urltransform`

#### Kosmetiske regler {#cosmetic-rules-safari-limitations}

Safari Converter understøtter de fleste af de [kosmetiske regler](#cosmetic-rules), selvom kun regler til elementskjulning med basis CSS-vælgere understøttes indbygget via Safari Content Blocking; alt andet kræver fortolkning af en ekstra udvidelse.

##### Begrænsninger af kosmetiske regler

- Specifikation af domæner er underlagt de samme begrænsninger som for modifikatoren `$domain` for basisregler.

- [Ikke-basisregelmodifikatorer](#non-basic-rules-modifiers) understøttes med visse begrænsninger:

    - `$domain` - de samme begrænsninger som alle andre steder.
    - `$path` - understøttet, men bruges regulære udtryk, vil disse være begrænset til udvalget af regulære udtryk, som [understøttes af Safari](https://developer.apple.com/documentation/safariservices/creating-a-content-blocker#Capture-URLs-by-pattern).
    - `$url` - bliver understøttet i fremtiden: [#68](https://github.com/AdguardTeam/SafariConverterLib/issues/68)

#### Script-/scriptlet-regler

Safari Converter understøtter fuldt ud både [script-regler](#javascript-rules) og [scriptlet-regler](#scriptlets). Imidlertid kan disse regler kun fortolkes af en separat udvidelse.

:::warning

For scriptlet-regler er det **meget vigtigt**, at de afvikles så tidligt som muligt, når siden indlæses. Årsagen er, at det er vigtigt, at de afvikles tidligere end selve side-scriptene. Med Safari vil der desværre altid være en lille forsinkelse, der kan reducere blokeringskvaliteten.

:::

#### HTML-filtreringsregler {#html-filtering-rules-safari-limitations}

[HTML-filtreringsregler](#html-filtering-rules) er **uunderstøttet**, hvilket ikke ændres fremadrettet. Desværre tilbyder Safari ikke de nødvendige tekniske funktioner til implementering heraf.

## Basisregler

De mest simple regler er såkaldte *Basisregler*. De bruges til at blokere forespørgsler til bestemte URL'er. Eller til afblokering, hvis reglen starter med den særlige markør "@@". Basisprincippet for denne regeltype er ret simpelt: Angiv adressen samt yderligere parametre, som begrænser eller udvider reglens omfang.

:::note Underforespørgsel

Basisregler til forespørgselsblokering anvendes kun på **underforespørgsler**. Det betyder, at de ikke vil blokere indlæsningen af siden, medmindre det udtrykkeligt er angivet med en `$document`-modifikator.

:::

:::note Svarstatus

Webbrowseren registrerer en blokeret forespørgsel som udført med en fejl.

:::

:::note Regellængde

Regler kortere end 4 tegn betragtes som ukorrekte og ignoreres.

:::

### Basisregelsyntaks {#basic-rules-syntax}

```text
      regel = ["@@"] mønster [ "$" modifikatorer ]
modifikatorer = [modifikator0, modifikator1[, ...[, modifikatorN]]]
```

- **`mønster`** — en adressemaske. Hver forespørgsels-URL kombineres til denne maske. I skabelonen kan der også bruges specialtegnene beskrevet [nedenfor](#basic-rules-special-characters). Bemærk, at AdGuard afkorter URL'er til en længde på 4.096 tegn for at accelerere matchning og undgå problemer med ekstremt lange URL'er.
- **`@@`** — en markør brugt i undtagelsesregler. For at deaktivere filtrering af en forespørgsel, skal reglen starte med denne markør.
- **`modifikatorer`** — parametre, som tydeliggør basisreglen. Nogle af dem begrænser regelomfanget, andre kan fuldstændig ændre dens måde at fungere på.

### Specialtegn {#basic-rules-special-characters}

- **`*`** — et jokertegn. Det bruges til at repræsentere et hvilket som helst tegn. Dette kan også være en tom streng eller en streng af enhver længde.
- **`||`** — en indikation om at anvende reglen på det angivne domæne, inkl. underdomæner. Med dette tegn kræves ingen bestemt protokol og underdomæne angivet i adressemasken. Det betyder, at `||` står for både `http://*.`, `https://*.`, `ws://*.` og `wss://*.`.
- **`^`** — et skilletegn. Skilletegn er et hvilket som helst tegn, undtagen et bogstav, et ciffer eller flg.: `_`, `-`, `.` og `%`. I dette eksempel vises skilletegn med fed: `http:`**`//`**`example.com`**`/?`**`t=1`**`&`**`t2=t3`. Slutningen på adressen accepteres også som et skilletegn.
- **`|`** — en reference til begyndelsen eller slutningen på adressen. Værdien afhænger af tegnplaceringen i masken. F.eks. svarer reglen `swf|` til `http://example.com/annoyingflash.swf`, men ikke til `http://example.com/swf/index.html`. `|http://example.org` svarer til `http://example.org`, men ikke til `http://domain.com?url=http://example.org`.

:::note

`|`, `||`, `^` kan kun bruges med regler, som har et URL-mønster. F.eks. er `||example.com##.advert` forkert og ignoreres derfor af blockeren.

:::

:::note Visuel repræsentation

Vi anbefaler også, at man sætter sig ind i [Adblock Plus filter-cheatsheet](https://adblockplus.org/filter-cheatsheet#blocking) for bedre at forstå, hvordan sådanne regler bør udarbejdes.

:::

### Understøttelse af regulære udtryk {#regexp-support}

Ønskes endnu mere fleksibilitet ved regeludarbejdelse, kan der bruges [regulære udtryk](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions) i stedet for en standard, forenklet maske med specialtegn.

:::caution Ydeevne

Regler med regulære udtryk fungerer langsommere, derfor anbefales det at undgå dem eller begrænse deres omfang til bestemte domæner.

:::

Skal en blocker bruge et regulært udtryk, skal `mønsteret` se således ud:

```text
mønster = "/" regexp "/"
```

F.eks. vil denne`/banner\d+/$third-party`-regel anvende det regulære udtryk `banner\d+` på alle tredjepartsforespørgsler. Undtagelsesregler med regulære udtryk ser således ud: `@@/banner\d+/`.

:::info Kompatibilitet

AdGuard Safari og AdGuard til iOS understøtter ikke fuldt ud regulære udtryk grundet [Begrænsninger for Indholdsblokings-API](https://webkit.org/blog/3476/content-blockers-first-look/) (se efter afsnittet "Format for regulære udtryk").

:::

### Understøttelse af jokertegn til TLD (topniveau-domæner) {#wildcard-for-tld}

Jokertegn understøttes for domænernes TLD'er i mønstre med regeltyperne [kosmetisk](#cosmetic-rules), [HTML-filtrering](#html-filtering-rules) og [JavaScript](#javascript-rules).

For kosmetiske regler, f.eks. `example.*##.banner`, matches flere domæner grundet delen `.*`, dvs. `example.com`, `sub.example.net`, `example.dk` mv.

For basisregler gælder den beskrevne logik kun for domænerne angivet i [`$domain`-modifikatoren](#domain-modifier), f.eks. `||*/banners/*$image,domain=example.*`.

:::info Kompatibilitet

I AdGuard til Windows-, Mac-, Android- samt AdGuard Browser Extension-regler med jokertegn `.*` matches ethvert [offentlige suffiks (eller eTLD)](https://publicsuffix.org/list/). Dog er [listen over understøttede topniveau-domæner](https://github.com/AdguardTeam/SafariConverterLib/blob/v2.0.31/Sources/ContentBlockerConverter/Compiler/BlockerEntryFactory.swift#L44) begrænset for AdGuard Mini til Mac (tidligere AdGuard til Safari) og AdGuard til iOS grundet Safari-begrænsniner.

:::

Regler med jokertegn for TLD understøttes ikke af AdGuard Mini til Android.

### Eksempler på basisregler

- `||example.com/ads/*` — en simpel regel svarende til adresser såsom `https://example.com/ads/banner.jpg` og selv `https://subdomain.example.com/ads/otherbanner.jpg`.

- `||example.org^$third-party` — denne regel blokerer tredjepartsforespørgsler til `example.org` inkl. underdomæner.

- `@@||example.com$document` — generel undtagelsesregel. Den deaktiverer fuldstændig filtrering for `example.com` samt alle underdomæner. Der er en række modifikatorer, som kan bruges i undtagelsesregler. For flere detaljer, tjek linket [nedenfor](#exception-modifiers).

### Basisregelmodifikatorer

- [Basismodifikatorer](#basic-rules-basic-modifiers)
- [Indholdstypemodifikatorer](#content-type-modifiers)
- [Undtagelsesmodifikatorer](#exception-modifiers)

:::note

Funktionerne beskrevet i dette afsnit er beregnet til erfarne brugere. De udvider mulighederne for "Basisregler", men brug af dem kræver en grundlæggende forståelse af, hvordan webbrowseren fungerer.

:::

Adfærden for en "basisregel" kan ændres ved at tilføje ekstra modifikatorer. Modifikatorer skal placeres i slutningen af reglen efter `$`-tegnet og adskilles med kommaer.

Eksempel:

```adblock
||domain.com^$popup,third-party
```

### Basismodifikatorer {#basic-rules-basic-modifiers}

Flg. modifikatorer er de mest enkle og hyppigst anvendte. Grundlæggende begrænser de blot reglernes anvendelsesområde.

<!-- Please keep them sorted -->

| Modifikator\Produkter                              |       [CoreLibs-apps][cl-apps]        |    [AdGuard til Chromium][ext-chr]     |   [AdGuard til Chrome MV3][ext-mv3]    |     [AdGuard til Firefox][ext-ff]      |       [AdGuard til iOS][ios-app]       |    [AdGuard Mini til Mac][mini-mac]    | [AdGuard Mini til Android][mini-android] |
| --------------------------------------------------- |:-------------------------------------:|:--------------------------------------:|:--------------------------------------:|:--------------------------------------:|:--------------------------------------:|:--------------------------------------:|:----------------------------------------:|
| [$app](#app-modifier)                               |                   ✅                   |                   ❌                    |                   ❌                    |                   ❌                    |                   ❌                    |                   ❌                    |                    ❌                     |
| [$denyallow](#denyallow-modifier)                   |                   ✅                   |                   ✅                    |                   ✅                    |                   ✅                    |                   ❌                    |                   ✅                    |                    ❌                     |
| [$domain](#domain-modifier)                         |                   ✅                   |                   ✅                    | ✅ [*[1]](#domain-modifier-limitations) |                   ✅                    | ✅ [*[1]](#domain-modifier-limitations) | ✅ [*[1]](#domain-modifier-limitations) |                    ✅                     |
| [$header](#header-modifier)                         |                   ✅                   | ✅ [*[2]](#header-modifier-limitations) | ✅ [*[2]](#header-modifier-limitations) | ✅ [*[2]](#header-modifier-limitations) |                   ❌                    |                   ❌                    |                    ❌                     |
| [$important](#important-modifier)                   |                   ✅                   |                   ✅                    |                   ✅                    |                   ✅                    |                   ✅                    |                   ✅                    |                    ❌                     |
| [$match-case](#match-case-modifier)                 |                   ✅                   |                   ✅                    |                   ✅                    |                   ✅                    |                   ✅                    |                   ✅                    |                    ✅                     |
| [$method](#method-modifier)                         |                   ✅                   |                   ✅                    |                   ✅                    |                   ✅                    | ✅ [*[2]](#method-modifier-limitations) | ✅ [*[2]](#method-modifier-limitations) |                    ❌                     |
| [$popup](#popup-modifier)                           | ✅ [*[3]](#popup-modifier-limitations) |                   ✅                    | ✅ [*[3]](#popup-modifier-limitations)  |                   ✅                    | ✅ [*[3]](#popup-modifier-limitations)  | ✅ [*[3]](#popup-modifier-limitations)  |                    ❌                     |
| [$strict-first-party](#strict-first-party-modifier) |                   ✅                   |                   ❌                    |                   ❌                    |                   ❌                    |                   ❌                    |                   ❌                    |                    ❌                     |
| [$strict-third-party](#strict-third-party-modifier) |                   ✅                   |                   ❌                    |                   ❌                    |                   ❌                    |                   ❌                    |                   ❌                    |                    ❌                     |
| [$third-party](#third-party-modifier)               |                   ✅                   |                   ✅                    |                   ✅                    |                   ✅                    |                   ✅                    |                   ✅                    |                    ✅                     |
| [$to](#to-modifier)                                 |                   ✅                   |                   ✅                    |                   ✅                    |                   ✅                    |                   ❌                    |                   ❌                    |                    ❌                     |

:::note

- ✅ — fuldt understøttet
- ✅ * — understøttet, men pålideligheden kan variere, eller begrænsninger kan forekomme; tjek modifikatorbeskrivelsen for flere detaljer
- ❌ — uunderstøttet

:::

#### **`$app`** {#app-modifier}

Med denne modifikator kan regeldækningen indsnævres til en bestemt applikation (eller en liste over applikationer). Dette er måske ikke så vigtigt på Windows og Mac, men det er meget vigtigt på mobilenheder, hvor visse filtreringsregler skal være app-specifikke.

- Android — brug app-pakkenavnet, f.eks. `org.example.app`.
- Windows — brug procesnavnet, f.eks. `chrome.exe`.
- Mac — brug pakke-ID'et eller procesnavnet, f.eks `com.google.Chrome`.

På Mac kan pakke-ID'et eller procesnavnet på appen findes ved at tjekke de respektive forespørgselsdetaljer i filtreringsloggen.

**Syntaks**

Modifikatoren er en liste over et eller flere udtryk, som hver især matches mod en applikation på en bestemt måde afhængigt af dens type. Disse udtryk adskilles af `|`-symbolet.

```text
applications = ["~"] entry_0 ["|" ["~"] entry_1 ["|" ["~"]entry_2 ["|" ... ["|" ["~"]entry_N]]]]
entry_i = ( regular_app / wildcard_app / regexp )
```

- **`regular_app`** — et alm. applikationsnavn (`example.app`). Det svarer til den angivne applikation og matches leksikografisk.
- **`wildcard_app`** — et applikationsnavn, der ender med et jokertegn `*`, såsom `org.example.*` eller `com.ad*`. Det matcher alle applikationer, hvis navne starter med det angivne præfiks. Matchning udføres leksikografisk.
- **`regexp`** — et regulært udtryk, der starter og slutter med `/`. Det fungerer på samme måde som basis URL-reglerne, men tegnene `/`, `$`, `,` og `|` skal escapes med `\`.

**Eksempler**

- `||baddomain.com^$app=org.example.app` — en regel til blokering af forespørgsler matchende den angivne maske og afsendt fra `org.exmple.app` Android-appen.
- `||baddomain.com^$app=org.example.app1|org.example.app2` — den samme regel, men omfattende både `org.example.app1` og `org.example.app2` apps.

Ønskes reglen ikke anvendt på visse apps, så start app-navnet med tegnet `~`.

- `||baddomain.com^$app=~org.example.app` — en regel til blokering af forespørgsler matchende den angivne maske og afsendt fra enhver app, undtagen `org.example.app`.
- `||baddomain.com^$app=~org.example.app1|~org.example.app2` — den samme regel, men undtaget to apps: `org.example.app1` og `org.example.app2`.

Der kan bruges jokertegn i modifikatoren `$app`:

- `||baddomain.com^$app=org.example.*` — anvendes på alle apps, hvis pakkenavne starter med `org.example.`

Der kan bruges regulære udtryk i modifikatoren `$app` ved at omslutte dem med skråstreger `/.../`. Dette tillader mere fleksibel matchning — f.eks. at målrette en gruppe apps fra samme udgiver eller match af komplekse mønstre.

- `||baddomain.com^$app=/org\.example\.[a-z0-9_]+/` — anvendes for alle apps, hvis pakkenavn starter med `org.example` (f.eks. `org.example.app1`, `org.example.utility` mv.).
- `||baddomain.com^$app=/^org\.example\.app\$\|^org\.example\.[ab].*/` — anvendes på `org.example.app` og på enhver app, hvis pakkenavn starter med `org.example.a` eller `org.example.b`.

Modifikatoren `$app` understøtter kombination af alle tre typer angivelser — alm. navne, jokertegn og regulære udtryk — inden for den samme regel, men den tillader ikke at kombinere negerede og ikke-negerede udtryk sammen.

- `||example.com^$app=org.example.app|org.example.*|/org\.example\.[a-z]+/` — anvendes på `org.example.app`, alle matchende `org.example.*` og `org.example.[a-z]+` apps.

:::caution Restriktioner

- Apps i modifikatorværdien kan ikke indeholde et jokertegn inde i strengen, f.eks. `$app=com.*.music`. Brug i stedet et regulært udtryk: `$app=/com\..*\.music/`.
- Negerede (`~`) og ikke-negerede udtryk kan ikke kombineres i den samme `$app`-modifikator, da dette ville være tvetydigt.

:::

:::info Kompatibilitet

- Kun AdGuard til Windows, Mac og Android er teknisk i stand til at bruge regler med modifikatoren `$app`.
- I Windows er procesnavnet ufølsomt overfor minuskler/majuskler, startende med AdGuard til Windows med [CoreLibs][] fra v1.12.
- Understøttelse af regulære udtryk og kombination af forskellige typer af angivelser (alm. navne, jokertegn og regulære udtryk) i `$app`-modifikatoren er tilgængelig fra og med CoreLibs v1.19.

:::

#### **`$denyallow`** {#denyallow-modifier}

`$denyallow`-modifikatoren muliggør at undgå at oprette yderligere regler, når deaktivering af en bestemt regel for bestemte domæner er nødvendig. `$denyallow` matcher kun måldomæner og ikke henvisende domæner.

Tilføjelse af denne modifikator til en regel svarer til at undtage domænerne efter reglens matchende mønster eller tilføjelse af de tilsvarende undtagelsesregler. Benyt tegnet `|` som separator, for at føje flere domæner til én regel.

**Eksempler**

Denne regel:

```adblock
*$script,domain=a.com|b.com,denyallow=x.com|y.com
```

svarer til denne:

```adblock
/^(?!.*(x.com|y.com)).*$/$script,domain=a.com|b.com
```

eller til kombinationen af disse tre:

```adblock
*$script,domain=a.com|b.com
@@||x.com$script,domain=a.com|b.com
@@||y.com$script,domain=a.com|b.com
```

:::caution Restriktioner

- Reglens matchende mønster kan ikke målrettes mod bestemte domæner, f.eks. kan det ikke starte med `||`.
- Domæner i modifikatorværdien kan ikke negeres, f.eks. `$denyallow=~x.com`, eller have et jokertegn-TLD, f.eks. `$denyallow=x.*`, eller være et regulært udtryk, f.eks. `$denyallow=/\.(com\|org)/`.
- `$denyallow` kan ikke bruges sammen med [`$to`](#to-modifier). Den kan udtrykkes med inverteret `$to`: `$denyallow=a.com|b.com` svarer til `$to=~a.com|~b.com`.

Regler, som overtræder disse restriktioner, anses for ugyldige.

:::

:::info Kompatibilitet

Regler med modifikatoren `$denyallow` understøttes ikke af AdGuard til iOS og Safari samt AdGuard Mini til Android.

:::

#### **`$domain`** {#domain-modifier}

`$domain` begrænser regelomfanget til forespørgsler **fra** de angivne domæner inkl. underdomæner (som indikeret af [Referer](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Referer) HTTP-headeren).

**Syntaks**

Modifikatoren er en liste over et eller flere udtryk adskilt af symbolet `|`, som hver især matches mod et domæne på en bestemt måde afhængigt af dets type (se nedenfor).

```text
domains = ["~"] entry_0 ["|" ["~"] entry_1 ["|" ["~"]entry_2 ["|" ... ["|" ["~"]entry_N]]]]
entry_i = ( regular_domain / any_tld_domain / regexp )
```

- **`regular_domain`** — et alm. domænenavn (`domain.com`). Svarer til det angivne domæne inkl. underdomæner. Det matches leksikografisk.
- **`any_tld_domain`** — et domænenavn sluttende på et jokertegn som et [offentligt suffiks](https://publicsuffix.org/learn/), for f.eks. `example.*` er det `co.uk` i `example.co.uk`. Svarer til det angivne domæne inkl. underdomæner med ethvert offentligt suffiks. Det matches leksikografisk.
- **`regexp`** — et regulært udtryk, starter og slutter med `/`. Mønsteret fungerer på samme måde som i basis-URL-reglerne, men tegnene `/`, `$`, `,` og `|` skal escapes med `\`.

:::info

Regler med modifikatoren `$domain` som `regular_domain` understøttes af alle AdGuard-produkter.

:::

**Eksempler**

**Blot `$domain`:**

- `||baddomain.com^$domain=example.org` blokerer forespørgsler matchende den angivne maske sendt fra domænet `example.org` eller dets underdomæner.
- `||baddomain.com^$domain=example.org|example.com` — den samme regel, men omfattende både `example.org` og `example.com`.

Ønskes reglen ikke anvendt på visse domæner, start domænenavnet med tegnet `~`.

**`$domain` og negation `~`:**

- `||baddomain.com^$domain=example.org` blokerer forespørgsler matchende den angivne maske sendt fra domænet `example.org` eller dets underdomæner.
- `||baddomain.com^$domain=example.org|example.com` — den samme regel, men omfattende både `example.org` og `example.com`.
- `||baddomain.com^$domain=~example.org` blokerer forespørgsler matchende det angivne mønster sendt fra ethvert domæne undtagen `example.org` og dets underdomæner.
- `||baddomain.com^$domain=example.org|~foo.example.org` blokerer forespørgsler sendt fra `example.org` og dets underdomæner, undtagen underdomænet `foo.example.org`.
- `||baddomain.com^$domain=/(^\|.+\.) example\.(com\|org)\$/` blokerede forespørgsler sendt fra `example.org` og `example.com` domæner inkl. underdomæner.
- `||baddomain.com^$domain=~a.com|~b.*|~/(^\|.+\.)c\.(com\|org)\$/` blokerer forespørgsler sendt fra alle domæner, undtagen `a.com`, `b` med ethvert offentligt suffiks (`b.com`, `b.co.uk` mv.), `c.com`, `c.org` inkl. underdomæner.

**`$domain`-modifikator matchende måldomæne:**

I nogle tilfælde kan `$domain`-modifikatoren matche ikke kun referrer-domænet, men også måldomænet.

Dette sker, når reglen har en af flg. modifikatorer: [`$cookie`](#cookie-modifier), [`$csp`](#csp-modifier), [`$permissions`](#permissions-modifier), [`$removeparam`](#removeparam-modifier).

Disse modifikatorer anvendes ikke, hvis henviseren matcher en regel med `$domain`, der eksplicit undtager henviserdomænet, selv hvis måldomænet også matcher reglen.

**Eksempler**

- `*$cookie,domain=example.org|example.com` blokerer cookies for alle forespørgsler til og fra `example.org` og `example.com`.
- `*$document,domain=example.org|example.com` blokerer alle forespørgsler til og fra `example.org` og `example.com`.

I de følgende eksempler er det underforstået, at forespørgsler sendes fra `http://example.org/page` (referrer), og mål-URL'en er `http://targetdomain.com/page`.

- `page$domain=example.org` matches, da den matcher henviserdomænet.
- `page$domain=targetdomain.com` matches, da det matcher måldomænet og opfylder alle ovennævnte krav.
- `||*page$domain=targetdomain.com,cookie` matches, da reglen indeholder `$cookie`-modifikatoren, selvom mønsteret `||*page` kan matche bestemte domæner.
- `side$domain=targetdomain.com|~example.org,cookie` matches ikke, da henviserdomænet eksplicit er undtaget.

##### `$domain`-modifikatorbegrænsninger {#domain-modifier-limitations}

:::caution Begrænsninger

I [AdGuard til Chromium MV3][ext-mv3] understøttes `regexp` og `any_tld_domain` angivelser samt modifikatoren `$removeparam` ikke.

AdGuard til iOS og AdGuard Mini til Mac understøtter modifikatoren `$domain`, men med visse begrænsninger. For flere detaljer, se afsnittet [SafariConverterLib](#safari-converter--basic--supported-with-limitations).

Regler med `regexp` i modifikatoren `$domain` understøttes ikke af AdGuard Mini til Mac og AdGuard til iOS.

:::

:::info Kompatibilitet

Regler med regulære udtryk i modifikatoren `$domain` understøttes af AdGuard til Windows, Mac, Android og Linux [CoreLins][] fra v1.11 samt AdGuard Browser Extension med [TSUrlFilter][] fra v3.0.0.

I AdGuard til Windows, Mac og Android med [CoreLibs][] fra v1.12, kan modifikatoren `$domain` alternativt staves som `$from`.

:::

#### **`$header`** {#header-modifier}

Modifikatoren `$header` muliggør at matche HTTP-svaret, der har en bestemt header, med en bestemt (valgfrit) værdi.

**Syntaks**

```text
$header "=" h_name [":" h_value]
h_value = string / regexp
```

hvor:

- **`h_name`** — obligatorisk, et HTTP-headernavn. Det matches efter minuskler/majuskler.
- **`h_value`** — valgfrit, en HTTP-header-værdimatchende udtryk, hvilket kan være ét af flg.:
    - **`streng`** — en tegnsekvens. Den matches mod header-værdien leksikografisk;
    - **`regexp`** — et regulært udtryk, starter og slutter med `/`. Mønsteret fungerer på samme måde som i basis-URL-reglerne, men tegnene `/`, `$` og `,` skal escapes med `\`.

Modifikatordelen `":" h_value` kan udelades. I så tilfælde matcher modifikatoren kun header-navnet.

**Eksempler**

- `||example.com^$header=set-cookie:foo` blokerer forespørgsler, hvis svar har `Set-Cookie`-headeren med værdien matchende `foo` bogstaveligt.
- `||example.com^$header=set-cookie` blokerer forespørgsler, hvis svar har `Set-Cookie`-headeren med en vilkår værdi.
- `||example.com^$header=set-cookie:foo\, bar\$/` blokerer forespørgsler, hvis svar har `Set-Cookie`-headeren med værdien matchende det regulære udtryk `foo, bar$`.
- `||example.com^$header=set-cookie` afblokerer forespørgsler, hvis svar har en `Set-Cookie`-header med en vilkårlig værdi.

##### `$header`-modifikatorbegrænsninger {#header-modifier-limitations}

:::caution Restriktioner

1. Modifikatoren `$header` kan kun matches, når headere modtages. Blokeres eller omdirigeres forespørgslen derfor på et tidligere trin, kan modifikationen ikke anvendes.

1. I AdGuard Browser Extension er modifikatoren `$header` kun kompatibel med [`$csp`](#csp-modifier), [`$removeheader`](#removeheader-modifier) (kun svar-headere), [`$important`](#important-modifier), [`$badfilter`](#badfilter-modifier), [`$domain`](#domain-modifier), [`$third-party`](#third-party-modifier), [`$match-case`](#match-case-modifier) og [indholdstype-modifikatorer](#content-type-modifiers), såsom [`$script`](#script-modifier) og [`$stylesheet`](#stylesheet-modifier). Regler med andre modifikatorer anses for ugyldige og kasseres.

1. I AdGuard Browser Extension MV3 understøttes regulære udtryk i `$header`-modifikatorværdierne ikke.

:::

:::info Kompatibilitet

Regler med modifikatoren `$header` understøttes af AdGuard til Windows, Mac, Android og Linux med [CoreLins][] fra v1.11 samt AdGuard Browser Extension med [TSUrlFilter][] fra v3.0.0 og AdGuard Browser Extension MV3 fra v5.3.

:::

#### **`$important`** {#important-modifier}

Modifikatoren `$important` anvendt på en regel øger dens prioritet over alle øvrige regler uden samme modifikator. Selv over basisundtagelsesregler.

Gå til [regelprioriteter](#rule-priorities) for flere detaljer.

**Eksempler**

```adblock
! blokeringsreglen blokerer alle forespørgsler trods undtagelsesreglen
||example.org^$important
@@||example.org^
```

```adblock
! har undtagelsesreglen også modifikatoren `$important`, vil den overtrumfe, og forespørgsler blokeres ikke
||example.org^$important
@@||example.org^$important
```

#### **`$match-case`** {#match-case-modifier}

Denne modifikator definerer en regel gældende kun for adresser med matchende minuskler/majuskler. Standardregler skelner ikke mellem minuskler/majuskler.

**Eksempler**

- `*/BannerAd.gif$match-case` — denne regel blokerer `http://example.com/BannerAd.gif`, men ikke `http://example.com/bannerad.gif`.

:::info Kompatibilitet

Regler med `$match-case` understøttes af AdGuard til iOS og AdGuard Mini til Mac med minimum SafariConverterLib v2.0.43.

Alle andre produkter understøtter allerede denne modifikator.

:::

#### **`$method`** {#method-modifier}

Denne modifikator begrænser regelomfanget til forespørgsler, som bruger det angivne sæt HTTP-metoder. Negerede metoder er tilladt. Metoderne skal angives med minuskler, men de matches uafhængigt af minuskler/majuskler. For at tilføje flere metoder til én regel, brug den lodrette streg `|` som separator.

**Eksempler**

- `||evil.com^$method=get|head` blokerer kun GET- og HEAD-forespørgsler til `evil.com`.
- På nær POST eller PUT, blokerer `||evil.com^$method=~post|~put` alle forespørgsler til `evil.com`.
- `@@||evil.com^$method=get` afblokerer kun GET-forespørgsler til `evil.com`.
- På nær POST, afblokerer `@@||evil.com$method=~post` alle forespørgsler til `evil.com`.

:::caution Restriktioner

1. I AdGuard til iOS og AdGuard Mini til Mac understøtter modifikatoren `$method` ikke negation. Derfor er regler, såsom `$method=~get`, ikke understøttet.

1. Regler med en kombination af negerede og ikke-negerede værdier betragtes som ugyldige. Så f.eks. reglen `||evil.com^$method=get|~head` vil blive ignoreret.

:::

:::info Kompatibilitet

Regler med modifikatoren `$method` understøttes af AdGuard til Windows, Mac, Android og Linus med <a href="https://adguard.com/en/blog/introducing-corelibs.html" for="17">CoreLibs</a> fra v1.12 samt AdGuard Browser Extension til Chrome, Firefox og Edge med [TSUrlFilter][] fra v2.1.1.

I AdGuard til iOS (fra v4.5.15) og AdGuard Mini til Mac (fra v2.1) understøttes modifikatoren `$method` med begrænsninger.

:::

#### **`$popup`** {#popup-modifier}

AdGuard vil forsøge at lukke en webbrowserfane med enhver adresse matchende en blokeringsregel med denne modifikator. Bemærk, at ikke alle faner kan lukkes.

**Eksempler**

- `||domain.com^$popup` — forsøges `http://domain.com/` tilgået fra en enhver side i webbrowseren, vil en ny fane, hvor den angivne side skal åbnes, blive lukket af denne regel.

##### `$popup`-modifikatorbegrænsninger {#popup-modifier-limitations}

:::caution Begrænsninger

1. Modifikatoren `$popup` fungerer bedst i AdGuard Browser Extension til Chromium-baserede webbrowsere samt Firefox.
1. I [AdGuard til Chromium MV3][ext-mv3] ville regler med modifikatoren [`$popup`][popup-in-mv3] ikke fungere, så vi deaktiverer konvertering af dem til deklarative regler. Vi vil forsøge kun at bruge dem i vores [TSUrlFilter][]-motor og lukke nye faner programmatisk.
1. I AdGuard til iOS og AdGuard Mini til Mac blokerer `$popup`-regler simpelthen siden omgående.
1. I AdGuard til Windows, Mac, Android og Linux detekterer modifikatoren `$popup` muligvis ikke altid en pop op, der derfor ikke blokeres. Modifkatoren `$popup` anvender indholdstypen `document` med et særligt flag, der sendes til en blokeringsside. Blokeringssiden selv kan foretage nogle tjek og lukke vinduet, hvis det reelt er en pop op. Ellers bør siden indlæses. Det kan kombineres med andre forespørgselstypemodifikatorer, såsom `$third-part`, `$strict-third-party`, `$strict-first-party`og `$important`.

:::

:::info Kompatibilitet

Regler med modifikatoren `$popup` understøttes ikke af AdGuard Mini til Android.

:::

#### **`$strict-first-party`** {#strict-first-party-modifier}

Fungerer på samme måde som modifikatoren [`$~third-party`](#third-party-modifier), men behandler kun forespørgslen som førstepart, hvis referrer og oprindelsen har nøjagtig det samme værtsnavn.

Forespørgsler uden en referrer behandles også som førstepartsforespørgsler, og reglerne med modifikatoren `$strict-first-party` anvendes på sådanne forespørgsler.

**Eksempler**

- domain.com$strict-first-party' — denne regel gælder kun for `domain.com`. En forespørgsel fra f.eks. `domain.com` til `http://domain.com/icon.ico` er en førstepartsforespørgsel. En forespørgsel fra `sub.domain.com` til `http://domain.com/icon.ico` behandles som en tredjepart (i modsætning til `$~third-party`-modifikatoren).

:::note

Et kortere navn (alias) kan bruges i stedet for det fulde modifikatornavn: `$strict1p`.

:::

:::info Kompatibilitet

Regler med modifikatoren `$strict-first-party` understøttes af AdGuard til Windows, Mac, Android og Linux med [CoreLibs][] fra v1.16.

Forespørgsler uden en referrer matches af regler med `$strict-first-party` i AdGuard til Windows, Mac, Android med [CoreLibs][] fra v1.18.

:::

#### **`$strict-third-party`** {#strict-third-party-modifier}

Fungerer på samme måde som modifikatoren [`$third-party`](#third-party-modifier), men behandler også forespørgsler fra domænet til dets underdomæner og omvendt som tredjepartsforespørgsler.

**Eksempler**

- `||domain.com^$strict-third-party` — denne regel gælder for alle domæner, undtagen `domain.com`. Et eksempel på en tredjepartsforespørgsel: `http://sub.domain.com/banner.jpg` (i modsætning til modifikatoren `$third-party`).

:::note

Et kortere navn (alias) kan bruges i stedet for det fulde modifikatornavn: `$strict3p`.

:::

:::info Kompatibilitet

Regler med modifikatoren `$strict-third-party` understøttes af AdGuard til Windows, Mac, Android og Linux med [CoreLibs][] fra v1.16.

:::

#### **`$third-party`** {#third-party-modifier}

Restriktion af tilpassede og tredjepartsforespørgsler. Tredjepartsforespørgsel er en forespørgsel fra et eksternt domæne. F.eks. er en forespørgsel til `example.org` fra `domain.eu` en tredjepartsforespørgsel.

:::note

For at blive betragtet som sådan skal en tredjepartsforespørgsel opfylde én af flg. betingelser:

1. Dens referrer er ikke et underdomæne af måldomænet eller omvendt. F.eks. er en forespørgsel til `subdomain.example.org` fra `example.org` ikke en tredjepartsforespørgsel
1. Dens `Sec-Fetch-Site`-header er sat til `cross-site`

:::

**Eksempler**

**`$third-party`:**

- `||domain.com^$third-part` — denne regel gælder for alle domæner, undtagen `domain.com` inkl. underdomæner. Reglen anvendes aldrig, hvis der ikke er nogen referrer. Et eksempel på en tredjepartsforespørgsel: `http://example.org/banner.jpg`.

Findes en `$~third-party`-modifikator, anvendes reglen kun på forespørgsler, som ikke er fra tredjeparter. Dette betyder, at de skal være sendt fra det samme domæne eller slet ingen referrer have.

**`$~third-party`:**

- `||domain.com$~thirdparty` — denne regel gælder udelukkende for `domain.com` inkl. underdomæner. Eksempel på en ikke-tredjepartsforespørgsel: `http://sub.domain.com/icon.ico`.

Forespørgsler uden en referrer behandles også som ikke-tredjepartsforespørgsler, og reglerne med modifikatoren `$~third-party` anvendes på sådanne forespørgsler.

:::note

Et kortere navn (alias) kan bruges i stedet for det fulde modifikatornavn: `$3p`.

:::

:::info Kompatibilitet

Forespørgsler uden en referrer matches af regler med `$~third-party` i AdGuard til Windows, Mac, Android med [CoreLibs][] fra v1.18.

:::

#### **`$to`** {#to-modifier}

`$to` begrænser regelomfanget til forespørgsler **til** de angivne domæner og deres underdomæner. Benyt tegnet `|` som separator, for at føje flere domæner til én regel.

**Eksempler**

- `/ads$to=evil.com|evil.org` blokerer alle forespørgseler til `evil.com` eller `evil.org` og deres underdomæner med en sti matchende `/ads`.
- `/ads$to=~not.evil.com|evil.com` blokerer alle forespørgseler til `evil.com` og dets underdomæner, med en sti matchende `/ads`, undtagen forespørgseler til `not.evil.com` og dets underdomæner.
- `/ads$to=~good.com|~good.org` blokerer alle forespørgseler med en sti matchende `/ads`, undtagen forespørgseler til `good.com` eller `good.org` og deres underdomæner.

:::caution Restriktioner

[`$denyallow`](#denyallow-modifier) kan ikke bruges sammen med `$to`. Den kan udtrykkes med inverteret `$to`: `$denyallow=a.com|b.com` svarer til `$to=~a.com|~b.com`.

:::

:::info Kompatibilitet

Regler med modifikatoren `$to` understøttes af AdGuard til Windows, Mac, Android og Linux med [CoreLins][] fra v1.12 samt AdGuard Browser Extension med [TSUrlFilter][] fra v2.1.3.

:::

### Indholdstypemodifikatorer {#content-type-modifiers}

Der er et sæt modifikatorer, som kan bruges til at begrænse reglens anvendelsesområde til en bestemt type indhold. Disse modifikatorer kan også kombineres til f.eks. at dække for både billeder og scripts.

:::info Kompatibilitet

Der er stor forskel på, hvordan AdGuard bestemmer indholdstype på forskellige platforme. I AdGuard Browser Extension leveres indholdstypen for hver forespørgsel af webbrowseren. AdGuard til Windows, Mac og Android bruger flg. metode: Først forøges typen af forespørgslen bestemt via `Sec-Fetch-Dest`-forespørgsels-headeren eller via filtypen. Blokeres forespørgslen ikke på dette stadium, bestemmes typen via `Content-Type`-headeren i begyndelsen af serversvaret.

:::

**Eksempler på indholdstypemodifikatorer**

- `||example.org^$image` — modsvarer alle billeder fra `example.org`.
- `||example.org^$script,stylesheet` — modsvarer alle scripts og typografier fra `example.org`.
- `||example.org^$~image,~script,~stylesheet` — modsvarer alle forespørgsler til `example.org`, undtagen billeder, scripts og typografier.

<!-- Please keep them sorted -->

| Modifikator\Produkter                                        |          [CoreLibs-apps][cl-apps]           | [AdGuard til Chromium][ext-chr] | [AdGuard til Chrome MV3][ext-mv3] | [AdGuard til Firefox][ext-ff] |        [AdGuard til iOS][ios-app]         |     [AdGuard Mini til Mac][mini-mac]      | [AdGuard Mini til Android][mini-android] |
| ------------------------------------------------------------- |:-------------------------------------------:|:-------------------------------:|:---------------------------------:|:-----------------------------:|:-----------------------------------------:|:-----------------------------------------:|:----------------------------------------:|
| [$document](#document-modifier)                               |                      ✅                      |                ✅                |                 ✅                 |               ✅               |                     ✅                     |                     ✅                     |                    ❌                     |
| [$font](#font-modifier)                                       |                      ✅                      |                ✅                |                 ✅                 |               ✅               |                     ✅                     |                     ✅                     |                    ✅                     |
| [$image](#image-modifier)                                     |                      ✅                      |                ✅                |                 ✅                 |               ✅               |                     ✅                     |                     ✅                     |                    ✅                     |
| [$media](#media-modifier)                                     |                      ✅                      |                ✅                |                 ✅                 |               ✅               |                     ✅                     |                     ✅                     |                    ✅                     |
| [$object](#object-modifier)                                   |                      ✅                      |                ✅                |                 ✅                 |               ✅               |                     ❌                     |                     ❌                     |                    ✅                     |
| [$other](#other-modifier)                                     |                      ✅                      |                ✅                |                 ✅                 |               ✅               |                     ✅                     |                     ✅                     |                    ❌                     |
| [$ping](#ping-modifier)                                       |    ✅ [*[1]](#ping-modifier-limitations)     |                ✅                |                 ✅                 |               ✅               |   ✅ [*[1]](#ping-modifier-limitations)    |   ✅ [*[1]](#ping-modifier-limitations)    |                    ✅                     |
| [$script](#script-modifier)                                   |                      ✅                      |                ✅                |                 ✅                 |               ✅               |                     ✅                     |                     ✅                     |                    ✅                     |
| [$stylesheet](#stylesheet-modifier)                           |                      ✅                      |                ✅                |                 ✅                 |               ✅               |                     ✅                     |                     ✅                     |                    ✅                     |
| [$subdocument](#subdocument-modifier)                         | ✅ [*[2]](#subdocument-modifier-limitations) |                ✅                |                 ✅                 |               ✅               |                     ✅                     |                     ✅                     |                    ❌                     |
| [$websocket](#websocket-modifier)                             |                      ✅                      |                ✅                |                 ✅                 |               ✅               | ✅ [*[3]](#websocket-modifier-limitations) | ✅ [*[3]](#websocket-modifier-limitations) |                    ❌                     |
| [$xmlhttprequest](#xmlhttprequest-modifier)                   |                      ✅                      |                ✅                |                 ✅                 |               ✅               |                     ✅                     |                     ✅                     |                    ✅                     |
| [$webrtc 🚫](#webrtc-modifier "fjernet")                       |                      ❌                      |                ❌                |                 ❌                 |               ❌               |                     ❌                     |                     ❌                     |                    ❌                     |
| [$object-subrequest 🚫](#object-subrequest-modifier "fjernet") |                      ❌                      |                ❌                |                 ❌                 |               ❌               |                     ❌                     |                     ❌                     |                    ❌                     |

:::note

- ✅ — fuldt understøttet
- ✅ * — understøttet, men pålideligheden kan variere, eller begrænsninger kan forekomme; tjek modifikatorbeskrivelsen for flere detaljer
- ❌ — uunderstøttet
- 🚫 — fjernet og ikke længere understøttet

:::

#### **`$document`** {#document-modifier}

Reglen svarer til hovedrammedokumentforespørgslerne, dvs. HTML-dokumenter indlæst på webbrowserfanen. Den matcher ikke iframes, der er en [`$subdocument`-modifikator](#subdocument-modifier) til disse.

Som standard blokerer AdGuard ikke de forespørgsler, som indlæses på webbrowserfanen (f.eks. "main frame bypass"). Tanken er ikke at forhindre sideindlæsninger, når brugeren tydeligt har angivet, at en side skal indlæses. Er `$document`-modifikatoren angivet eksplicit, bruger AdGuard dog ikke denne logik og forhindrer sideindlæsningen. I stedet svarer den med en "blokeringsside".

Bruges modifikatoren med en undtagelsesregel (`@@`), deaktiverer den fuldstændig blokering på modsvarende sider. Det svarer til brug af modifikatorerne `$elemhide`, `$content`, `$urlblock`, `$jsinject` og `$extension` samtidigt.

**Eksempler**

- `@@||example.com^$document` deaktiverer helt filtrering på alle sider på `example.com` inkl. underdomæner.

- `||example.com^$document` blokerer HTML-dokumentforespørgsler til `example.com` med en blokeringsside.
- `||example.com^$document,redirect=noopframe` omdirigerer HTML-dokumentforespørgsler til `example.com` til et tomt HTML-dokument.
- `||example.com^$document,removeparam=test` fjerner forespørgselsparameteren `test` fra HTML-dokumentforespørgsler til `example.com`.
- `||example.com^$document,replace=/test1/test2/` erstatter `test1` med `test2` i HTML-dokumentforespørgsler til `example.com`.

:::note

Et kortere navn (alias) kan bruges i stedet for det fulde modifikatornavn: `$doc`.

:::

#### **`$font`** {#font-modifier}

Reglen modsvarer forespørgsler om skrifttyper, f.eks. `.woff`-filtypenavnet.

#### **`$image`** {#image-modifier}

Reglen modsvarer billedforespørgsler.

#### **`$media`** {#media-modifier}

Reglen modsvarer mediefilforespørgsler — musik og video, såsom `.mp4`-filer.

#### **`$object`** {#object-modifier}

Reglen modsvarer webbrowser-plugins ressourcer, såsom. Java eller Flash.

:::info Kompatibilitet

Regler med modifikatoren `$object` understøttes ikke af AdGuard Mini til Mac og AdGuard til iOS.

:::

#### **`$other`** {#other-modifier}

Reglen gælder for forespørgsler, som ikke er typebestemte eller ikke matcher ovenfor anførte typer.

#### **`$ping`** {#ping-modifier}

Reglen modsvarer forespørgsler udløst af enten `navigator.sendBeacon()` eller `ping`-attributten på links.

##### `$ping`-modifikatorbegrænsninger {#ping-modifier-limitations}

:::caution Begrænsninger

AdGuard til Windows, Mac og Android kan ofte ikke detektere `navigator.sendBeacon()` præcist. Det anbefales ikke at bruge `$ping` i de filterlister, som skal bruges af CoreLibs-baserede AdGuard-produkter.

:::

:::caution Kompatibilitet

Regler med `$ping` (herunder `$~ping`) understøttes af AdGuard til iOS og AdGuard Mini til Mac. Fra iOS 14 og macOS Big Sur (version 11) knytter SafariConverterLib denne modifikator til Safaris indbyggede ping-ressourcetype. I ældre versioner af Safari betragtes sådanne regler som ugyldige og kasseres. For yderligere detaljer, se [afsnittet SafariConverterLib](#safari-converter-lib).

:::

#### **`$script`** {#script-modifier}

Reglen modsvarer script-forespørgsler, f.eks. javascript, vbscript.

#### **`$stylesheet`** {#stylesheet-modifier}

Reglen modsvarer CSS-filforespørgsler.

:::note

Et kortere navn (alias) kan bruges i stedet for det fulde modifikatornavn: `$css`.

:::

#### **`$subdocument`** {#subdocument-modifier}

Reglen modsvarer forespørgsler om indlejrede sider — HTML-tags `frame` og `iframe`.

**Eksempler**

- `||example.com^$subdocument` blokerer indlejrede sideforespørgsels-(`frame` og -`iframe`) til `example.com` inkl. underdomæner overalt.
- `||example.com^$subdocument,domain=domain.com` blokerer indlejrede sideforespørgsels-(`frame` и -`iframe`) til `example.com` (inkl. underdomæner) fra `domain.com` inkl. underdomæner.

:::note

Et kortere navn (alias) kan bruges i stedet for det fulde modifikatornavn: `$frame`.

:::

##### `$subdocument`-modifikatorbegrænsninger {#subdocument-modifier-limitations}

:::caution Begrænsninger

I AdGuard til Windows, Mac og Android registreres underdokumenter af [Sec-Fetch-Dest-headeren][], hvis den er til stede. Ellers kan nogle hovedsider blive behandlet som underdokumenter.

:::

:::info Kompatibilitet

Regler med modifikatoren `$subdocument` understøttes ikke af AdGuard Mini til Android.

:::

#### **`$websocket`** {#websocket-modifier}

Reglen gælder kun for WebSocket-forbindelser.

##### `$websocket`-modifikatorbegrænsninger {#websocket-modifier-limitations}

:::caution Begrænsninger

For AdGuard til Safari og iOS understøttes den på enheder med hhv. macOS Monterey (version 12) og fra og med iOS 16.

:::

:::info Kompatibilitet

`$websocket`-modifikatoren understøttes i alle AdGuard-produkter undtagen AdGuard Mini til Android.

:::

#### **`$xmlhttprequest`** {#xmlhttprequest-modifier}

Reglen gælder kun ajax-forespørgsler (forespørgsler sendt via javascript-objektet `XMLHttpRequest`).

:::note

Et kortere navn (alias) kan bruges i stedet for det fulde modifikatornavn: `$xhr`.

:::

:::info Kompatibilitet

AdGuard til Windows, Mac og Android kan ved filtrering af ældre webbrowsere ikke detektere denne type præcist, men detekterer den nogle gange som [`$other`](#other-modifier) eller [`$script`](#script-modifier). De kan kun detektere denne indholdstype pålideligt, når de filtrerer moderne webbrowsere, som understøtter [Fetch metadata request-headere](https://developer.mozilla.org/en-US/docs/Glossary/Fetch_metadata_request_header).

:::

#### **`$object-subrequest` (fjernet)** {#object-subrequest-modifier}

:::danger – Meddelelse om fjernelse

Modifikatoren `$object-subrequest` er fjernet og dermed uunderstøttet. Regler, som bruger den, anses som ugyldige. Reglen modsvarer forespørgsler fra webbrowser-plugins (hvilket normalt er Flash).

:::

#### **`$webrtc` (fjernet)** {#webrtc-modifier}

:::danger – Meddelelse om fjernelse

Denne modifikator er fjernet og dermed uunderstøttet. Regler, som bruger den, anses som ugyldige. Ved behov for at undertrykke WebRTC, kan brug af `nowebrtc` [scriptlet](#scriptlets) overvejes.

:::

Reglen gælder kun for WebSocket-forbindelser.

**Eksempler**

- `||example.com^$webrtc,domain=example.org` blokerer webRTC-forbindelser til `example.com` fra `example.org`.
- `@@*$webrtc,domain=example.org` deaktiverer RTC-indpakningen for `example.org`.

### Undtagelsesregelmodifikatorer {#exception-modifiers}

Undtagelsesregler deaktiverer de øvrige basisregler for deres modsvarende adresser. De begynder med et `@@`-dobbelttegn. Alle ovenfor nævnte basismodifikatorer kan anvendes på dem, og de har også et par særlige modifikatorer.

:::note Visuel repræsentation

Vi anbefaler også, at man sætter sig ind i [Adblock Plus filter-cheatsheet](https://adblockplus.org/filter-cheatsheet#blocking) for bedre at forstå, hvordan sådanne regler bør udarbejdes.

:::

<!-- Please keep them sorted -->

| Modifikator\Produkter                  | [CoreLibs-apps][cl-apps] | [AdGuard til Chromium][ext-chr] |    [AdGuard til Chrome MV3][ext-mv3]     | [AdGuard til Firefox][ext-ff] |          [AdGuard til iOS][ios-app]          |       [AdGuard Mini til Mac][mini-mac]       | [AdGuard Mini til Android][mini-android] |
| --------------------------------------- |:------------------------:|:-------------------------------:|:----------------------------------------:|:-----------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------------------------------------:|
| [$content](#content-modifier)           |            ✅             |                ❌                |                    ❌                     |               ✅               |                      ❌                       |                      ❌                       |                    ❌                     |
| [$elemhide](#elemhide-modifier)         |            ✅             |                ✅                |                    ✅                     |               ✅               |                      ✅                       |                      ✅                       |                    ✅                     |
| [$extension](#extension-modifier)       |            ✅             |                ❌                |                    ❌                     |               ❌               |                      ❌                       |                      ❌                       |                    ❌                     |
| [$jsinject](#jsinject-modifier)         |            ✅             |                ✅                | ✅ [*[1]](#jsinject-modifier-limitations) |               ✅               |                      ✅                       |                      ✅                       |                    ❌                     |
| [$stealth](#stealth-modifier)           |            ✅             |                ✅                | ✅ [*[2]](#stealth-modifier-limitations)  |               ✅               |                      ❌                       |                      ❌                       |                    ❌                     |
| [$urlblock](#urlblock-modifier)         |            ✅             |                ✅                |                    ❌                     |               ✅               |   ✅ [*[3]](#urlblock-modifier-limitations)   |   ✅ [*[3]](#urlblock-modifier-limitations)   |                    ❌                     |
| [$genericblock](#genericblock-modifier) |            ✅             |                ✅                |                    ✅                     |               ✅               | ✅ [*[4]](#genericblock-modifier-limitations) | ✅ [*[4]](#genericblock-modifier-limitations) |                    ❌                     |
| [$generichide](#generichide-modifier)   |            ✅             |                ✅                |                    ✅                     |               ✅               |                      ✅                       |                      ✅                       |                    ✅                     |
| [$specifichide](#specifichide-modifier) |            ✅             |                ✅                |                    ✅                     |               ✅               |                      ❌                       |                      ❌                       |                    ❌                     |

:::note

- ✅ — fuldt understøttet
- ✅ * — understøttet, men pålideligheden kan variere, eller begrænsninger kan forekomme; tjek modifikatorbeskrivelsen for flere detaljer
- ❌ — uunderstøttet

:::

:::info

Som standard, uden at angive yderligere indholdstypemodifikatorer, tilsidesætter undtagelsesregelmodifikatorer andre basisregler kun for hovedrammedokumentforespørgsler (se [`$document`](#document-modifier) for yderligere oplysninger om hovedrammedokument).

F.eks.:

- Webstedet `example.com` indeholder en `iframe` pegende på `example1.com`.
- Reglen `#%#//console.log('test')` anvendes.

I dette tilfælde vil loggen vises to gange i konsollen: Én gang for hovedrammedokumentet og én gang for `iframe`.

Tilføjes reglen `@@||example.com^$jsinject`, vises loggen kun én gang for `iframe`.

:::

#### **`$content`** {#content-modifier}

Deaktiverer [HTML-filtrering](#html-filtering-rules), [`$hls`](#hls-modifier), [`$replace`](#replace-modifier) og [`$jsonprune`](#jsonprune-modifier) regler på sider matchende reglen.

**Eksempler**

- `@@||example.com^$content` deaktiverer alle indholdsmodifikationsregler på sider på `example.com` inkl. underdomæner.

#### **`$elemhide`** {#elemhide-modifier}

Deaktiverer alle [kosmetiske regler](#cosmetic-rules) på sider matchende reglen.

**Eksempler**

- `@@||example.com^$elemhide` deaktiverer alle kosmetikregler på sider på `example.com` inkl. underdomæner.

:::note

Et kortere navn (alias) kan bruges i stedet for det fulde modifikatornavn: `$ehide`.

:::

#### **`$extension`** {#extension-modifier}

Deaktiverer bestemte eller alle userscripts for et givet domæne.

**Syntaks**

```text
$extension[="userscript_name1"[|"userscript_name2"[|"userscript_name3"[...]]]]
```

`userscript_name(i)` angiver et bestemt userscript-navn, der skal deaktiveres af modifikatoren. Modifikatoren kan indeholde et vilkårligt antal userscript-navne eller ingen overhovedet. I sidstnævnte tilfælde deaktiverer modifikationen alle userscripts.

Userscript-navne indeholder normalt mellemrum eller andre specialtegn, hvorfor navnet bør omkranses af anførselstegn. Både enkelte (`'`) og dobbelte (`"`) ASCII-anførselstegn understøttes. Flere brugerscript-navne skal adskilles med pipe-tegnet (`|`). Er et userscript-navn et enkelt ord uden specialtegn, kan det dog benyttes uden anførselstegn.

Et userscript kan også undtages med et foranstillet `~`-tegn. I så tilfælde deaktiveres userscriptet ikke af modifikatoren.

```adblock
$extension=~"userscript-navn"
```

:::note

Undtages et userscript skal tegnet `~` placeres udenfor anførselstegnene.

:::

Indeholder et usererscript-navn anførselstegn (`"`), kommaer (`,`) eller pipes (`|`), skal disse escapes med en omvendt skråstreg (`\`).

```adblock
$extension="userscript-navn \, med \"anførselstegn\""
```

**Eksempler**

- `@@||example.com^$extension="AdGuard Assistent"` deaktiverer `AdGuard Assistent`-userscriptet på webstedet `example.com`.
- `@@||example.com^$extension=MitUserscript` deaktiverer userscriptet `MitUserscript` på webstedet `example.com`.
- `@@||example.com^$extension='AdGuard Assistent'|'AdGuard Popup Blocker'` deaktiverer både `AdGuard Assistent` og `AdGuard Popup Blocker` userscripts på webstedet `example.com`.
- `@@||example.com^$extension=~"AdGuard Assistent"` deaktiverer ikke `AdGuard Assistent`-userscriptet, men alle øvrige, på webstedet `example.com`.
- `@@||example.com^$extension=~"AdGuard Assistent"|~"AdGuard Popup Blocker"` deaktiverer ikke `AdGuard Assistent` og `AdGuard Popup Blocker` userscripts, men alle øvrige, på webstedet `example.com`.
- `@@||example.com^$extension` ingen userscripts vil fungere på `example.com`.
- `@@||example.com^$extension="AdGuard \"Assistent\""` deaktiverer `AdGuard "Assistent"`-userscriptet på webstedet `example.com`.

:::info Kompatibilitet

- Kun AdGuard til Windows/Mac/Android er teknisk i stand til at anvende regler med modifikatoren `$extension`.
- Regler med modifikatoren `$extension` med et bestemt userscript-navn understøttes af AdGuard til Windows, Mac, Android og Linux med [CoreLibs][] fra v1.13.

:::

#### **`$jsinject`** {#jsinject-modifier}

Forbyder tilføjelse af javascript-kode på siden. Der kan læses mere om scriptlets og javascript-regler.

**Eksempler**

- `@@||example.com^$jsinject` deaktiverer javascript på sider på `example.com` inkl. underdomæner.

##### `$jsinject`-modifikatorbegrænsninger {#jsinject-modifier-limitations}

:::caution Begrænsninger

Regler med modifikatoren [`$jsinject`][jsinject-in-mv3] kan ikke konverteres til DNR i [AdGuard til Chromium MV3][ext-mv3]. Vi bruger dem kun i [TSUrlFilter][]-motoren for at deaktivere visse kosmetiske regler.

:::

:::info Kompatibilitet

Modifikatoren `$jsinject` understøttes ikke af AdGuard til Chromium MV3 ([endnu][jsinject-in-mv3]) samt AdGuard Mini til Android.

:::

#### **`$stealth`** {#stealth-modifier}

Deaktiverer Sporingsbeskyttelsesmodul (tidligere Stealth Mode) for alle korresponderende sider og forespørgsler.

**Syntaks**

```text
$stealth [= mulighed1 [| mulighed2 [| mulighed3 [...]]]]
```

`opt(i)` står for visse Sporingsbeskyttelsesindstillinger deaktiveret af modifikatoren. Modifikatoren kan indeholde et vilkårligt antal muligheder (se nedenfor) eller ingen. I sidstnævnte tilfælde deaktiverer modifikationen alle funktionerne i Sporingsbeskyttelse.

Liste over tilgængelige modifikatormuligheder:

- `fingerprinting` slår indstillingen [**Blokér fingerprinting**](../../stealth-mode#fingerprinting) fra
- `searchqueries` deaktiverer indstillingen [**Skjul søgeforespørgsler**](../../stealth-mode#searchqueries)
- `donottrack` deaktiverer indstillingen [**Bed websteder om at undlade sporing**](../../stealth-mode#donottrack)
- `3p-cookie` deaktiverer indstillingen [**Selvdestruerende tredjepartscookies**](../../stealth-mode#3p-cookie)
- `1p-cookie` deaktiverer indstillingen [**Selvdestruerende førstepartscookies**](../../stealth-mode#1p-cookie)
- `3p-cache` deaktiverer muligheden [**Deaktivér cache for tredjepartsforespørgsler**](../../stealth-mode#3p-cache)
- `3p-auth` deaktiverer muligheden [**Blokér tredjeparts Godkendelses-header**](../../stealth-mode#3p-auth)
- `webrtc` deaktiverer muligheden [**Blokér WebRTC**](../../stealth-mode#webrtc)
- `push` deaktiverer muligheden [**Blokér Push API**](../../stealth-mode#push)
- `location` deaktiverer muligheden [**Blokér Placerings-API**](../../stealth-mode#location)
- `flash` deaktiverer muligheden [**Blokér Flash**](../../stealth-mode#flash)
- `java` deaktiverer muligheden [**Blokér Java**](../../stealth-mode#java)
- `referrer` deaktiverer muligheden [**Skjul referrer fra tredjeparter**](../../stealth-mode#miscellaneous)
- `useragent` deaktiverer muligheden [**Skjul BrugerAgent**](../../stealth-mode#useragent)
- `ip` deaktiverer muligheden [**Skjul egen IP-adresse**](../../stealth-mode#ip)
- `xclientdata` deaktiverer muligheden [**Fjern X-Client-Data-header fra HTTP-forespørgsler**](../../stealth-mode#xclientdata)
- `dpi` deaktiverer muligheden [**Beskyt mod DPI**](../../stealth-mode#dpi)

**Eksempler**

- `@@||example.com^$stealth` deaktiverer Sporingsbeskyttelse for `example.com`-forespørgsler (inkl. underdomæner), bortset fra at blokere cookies og skjule sporingsparametre (se nedenfor).
- `@@||domain.com^$script,stealth,domain=example.com` deaktiverer på `example.com`, inkl. underdomæner, kun Sporingsbeskyttelse for script-forespørgsler til `domain.com` (inkl. underdomæner).
- `@@||example.com^$stealth=3p-cookie|dpi` deaktiverer blokering af tredjepartscookies og DPI-snydeforanstaltninger for `example.com`.
- `@@||example.com^$stealth=fingerprinting` slår fingerprinting-beskyttelse fra for `example.com` (inkl. underdomæner). Øvrige funktioner i Sporingsbeskyttelse fungerer fortsat.

:::note

Cookieblokering og fjernelse af sporingsparametre opnås ved brug af regler med modifikatorerne [`$cookie`](#cookie-modifier), [`$urltransform`](#urltransform-modifier) og [`$removeparam`](#removeparam-modifier). Undtagelsesregler kun med modifikatoren `$stealth` vil ikke gøre disse ting. Ønskes alle Sporingsbeskyttelsesfunktioner helt deaktiveret for et givet domæne, tilføj alle tre separate undtagelsesregler:

- `@@||example.org^$stealth`
- `@@||example.org^$removeparam`
- `@@||example.org^$cookie`

Disse modifikatorer kan ikke kombineres i én regel: `@@||example.org^$stealth,removeparam,cookie` vil ikke fungere.

:::

##### `$stealth` modifikatorbegrænsninger {#stealth-modifier-limitations}

:::caution Begrænsninger

- I [AdGuard til Chromium MV3][ext-mv3], påvirker `$stealth`-regler kun *Blokér fingerprinting*: `@@||example.com^$stealth` og `@@||example.com^$stealth=fingerprinting` deaktiverer den, og øvrige indstillinger vil være uden effekt.
- I AdGuard Browser Extension deaktiveres *Blokér fingerprinting* af hvidlisten og af regler på formen `@@||example.com^` med `$stealth`, `$stealth=fingerprinting` eller `$document`. Valgmuligheden `fingerprinting` kan kombineres med andre valgmuligheder, og reglen kan indeholde `$important`. Regler med stier, jokertegn, regulære udtryk eller andre modifikatorer, såsom `$domain` eller `$third-party`, deaktiverer det ikke.
- For *Blokér fingerprinting* tjekkes en `$stealth`-regel mod adressen på hver side og ramme. `@@||example.com^$stealth=fingerprinting` deaktiverer *Blokér fingerprinting* på `example.com`, inkl. underdomæner, herunder `example.com`-rammer på andre websteder. Rammer fra andre websteder på `example.com` forbliver beskyttet. Reglen `@@||example.com^$document` og hvidlisten deaktiverer *Blokér fingerprinting* på `example.com`-sider, inkl. rammer fra andre websteder, men ikke i `example.com`-rammer på andre websteder. I Firefox kan nogle rammer fra andre websteder forblive beskyttede, se [Sporingsbeskyttelse i AdGuard Browser Extension](/adguard-browser-extension/features/stealth-mode#fingerprinting).

:::

:::caution Restriktioner

- Modifikatorindstillinger skal være minuskler, dvs. `$stealth=DPI` afvises.
- Modifikatorindstillinger kan ikke negeres, dvs. `$stealth=~3p-cookie` afvises.
- AdGuard Browser Extension understøtter kun mulighederne `searchqueries`, `donottrack`, `referrer`, `xclientdata`, `1p-cookie`, `3p-cookie` og `fingerprinting`. AdGuard til Chromium MV3 understøtter kun `fingerprinting`.

:::

:::info Kompatibilitet

- Sporingsbeskyttelse (tidligere Skjult Tilstand) er tilgængelig i AdGuard til Windows, AdGuard til Mac, AdGuard til Android og AdGuard Browser Extension til Firefox og Chromium-baserede webbrowsere. AdGuard til Chromium MV3 v5.6 eller nyere understøtter `$stealth`-regler med [begrænsninger](#stealth-modifier-limitations). Alle andre produkter ignorerer regler med modifikatoren `$stealth`.
- Regler med modifikatoren `$stealth` med specifikke valgmuligheder understøttes af AdGuard til Windows/Mac/Android/Linux med [CoreLins][] fra v1.10 samt AdGuard Browser Extension med [TSUrlFilter][] fra v3.0.0.
- Valgmuligheden `fingerprinting` understøttes af AdGuard Browser Extension fra v5.6. AdGuard til Windows, AdGuard til Mac, AdGuard til Android, AdGuard til Linux og tidligere versioner af AdGuard Browser Extension betragter regler med denne indstilling som ugyldige og ignorerer hele reglen, inkl. dens øvrige indstillinger. I filterlister til flere produkter skal `fingerprinting` placeres i en separat regel: Anvend `@@||example.com^$stealth=3p-cookie` og `@@||example.com^$stealth=fingerprinting` i stedet for `@@||example.com^$stealth=3p-cookie|fingerprinting`.
- I AdGuard Browser Extension anvendes *Blokér WebRTC* globalt og kan ikke styres pr. websted. Undtagelsesregler, såsom `$stealth=webrtc`, har ingen effekt.

:::

#### **`$urlblock`** {#urlblock-modifier}

Deaktiverer blokering af alle forespørgsler sendt fra sider matchende reglen, og deaktiverer alle [`$cookie`](#cookie-modifier)-regler.

**Eksempler**

- `@@||example.com^$urlblock` — forespørgsler sendt fra siderne på `example.com` inkl. underdomæner blokeres ikke.

##### `$urlblock`-modifikatorbegrænsninger {#urlblock-modifier-limitations}

:::caution Begrænsninger

I AdGuard til iOS og AdGuard Mini til Mac fungerer regler med `$urlblock` som [$document-undtagelse](#document-modifier) — afblokér alt.

:::

:::info Kompatibilitet

Regler med modifikatoren `$urlblock` understøttes ikke af AdGuard Mini til Android og AdGuard til Chromium MV3.

:::

#### Generiske regler {#exception-modifiers-generic-rules}

Før vi kan gå videre til de næste modifikatorer, er en definition af *generiske regler* nødvendig. En regel er generisk, hvis den ikke er begrænset til bestemte domæner. Jokertegnet `*` understøttes også.

F.eks. er disse regler generiske:

```adblock
###banner
*###banner
#@#.adsblock
*#@#.adsblock
~domain.com###banner
||domain.com^
||domain.com^$domain=~example.com
```

Hvorimod disse ikke er:

```adblock
domain.com###banner
||domain.com^$domain=example.com
```

#### **`$genericblock`** {#genericblock-modifier}

Deaktiverer generiske basisregler på sider modsvarende undtagelsesreglen.

**Eksempler**

- `@@||example.com^$genericblock` deaktiverer generiske basisregler på alle sider på `example.com` inkl. underdomæner.

##### `$genericblock`-modifikatorbegrænsninger {#genericblock-modifier-limitations}

:::caution Begrænsninger

I AdGuard til iOS og AdGuard Mini til Mac fungerer regler med `$genericblock` som [$document-undtagelse](#document-modifier) — afblokér alt.

:::

:::info Kompatibilitet

Regler med modifikatoren `$genericblock` understøttes ikke af AdGuard Mini til Android og AdGuard til Chromium MV3.

:::

#### **`$generichide`** {#generichide-modifier}

Deaktiverer alle generiske [kosmetiske regler](#cosmetic-rules) på sider modsvarende undtagelsesreglen.

**Eksempler**

- `@@||example.com^$generichide` deaktiverer generiske kosmetikregler på alle sider på `example.com` inkl. underdomæner.

:::note

Et kortere navn (alias) kan bruges i stedet for det fulde modifikatornavn: `$ghide`.

:::

#### **`specifichide`** {#specifichide-modifier}

Deaktiverer al specifik elementskjulning og CSS-regler, undtagen generelle. Har den modsatte effekt af [`$generichide`](#generichide-modifier).

**Eksempler**

- `@@||example.org^$specifichide` deaktiverer `example.org##.banner`, men ikke `##.banner`.

:::note

Et kortere navn (alias) kan bruges i stedet for det fulde modifikatornavn: `$shide`.

:::

:::note

Alle kosmetiske regler — ikke kun specifikke — kan deaktiveres med modifikatoren [`$elemhide`](#elemhide-modifier).

:::

:::info Kompatibilitet

Regler med modifikatoren `$specifichide` understøttes ikke af AdGuard til iOS, AdGuard Mini til Mac og AdGuard Mini til Android.

:::

### Avancerede valgmuligheder {#advanced-modifiers}

Disse modifikatorer er i stand til fuldstændigt at ændre basisreglers adfærd.

<!-- Please keep them sorted -->

| Modifikator\Produkter                      |          [CoreLibs-apps][cl-apps]           |       [AdGuard til Chromium][ext-chr]        |      [AdGuard til Chrome MV3][ext-mv3]       |        [AdGuard til Firefox][ext-ff]         | [AdGuard til iOS][ios-app] | [AdGuard Mini til Mac][mini-mac] | [AdGuard Mini til Android][mini-android] |
| ------------------------------------------- |:-------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:--------------------------:|:--------------------------------:|:----------------------------------------:|
| [$all](#all-modifier)                       |                      ✅                      |                      ✅                       |     ✅ [*[1]](#all-modifier-limitations)      |                      ✅                       |             ✅              |                ✅                 |                    ❌                     |
| [$badfilter](#badfilter-modifier)           |                      ✅                      |                      ✅                       |  ✅ [*[2]](#badfilter-modifier-limitations)   |                      ✅                       |             ✅              |                ✅                 |                    ❌                     |
| [$cookie](#cookie-modifier)                 |                      ✅                      |                      ✅                       |    ✅ [*[3]](#cookie-modifier-limitations)    |                      ✅                       |             ❌              |                ❌                 |                    ❌                     |
| [$csp](#csp-modifier)                       |                      ✅                      |                      ✅                       |                      ✅                       |                      ✅                       |             ❌              |                ❌                 |                    ❌                     |
| [$hls](#hls-modifier)                       |                      ✅                      |                      ❌                       |                      ❌                       |                      ❌                       |             ❌              |                ❌                 |                    ❌                     |
| [$inline-font](#inline-font-modifier)       |                      ✅                      |                      ✅                       |                      ✅                       |                      ✅                       |             ❌              |                ❌                 |                    ❌                     |
| [$inline-script](#inline-script-modifier)   |                      ✅                      |                      ✅                       |                      ✅                       |                      ✅                       |             ❌              |                ❌                 |                    ❌                     |
| [$jsonprune](#jsonprune-modifier)           |                      ✅                      |                      ❌                       |                      ❌                       |                      ❌                       |             ❌              |                ❌                 |                    ❌                     |
| [$xmlprune](#xmlprune-modifier)             |                      ✅                      |                      ❌                       |                      ❌                       |                      ❌                       |             ❌              |                ❌                 |                    ❌                     |
| [$network](#network-modifier)               |                      ✅                      |                      ❌                       |                      ❌                       |                      ❌                       |             ❌              |                ❌                 |                    ❌                     |
| [$permissions](#permissions-modifier)       | ✅ [*[4]](#permissions-modifier-limitations) |                      ✅                       |                      ✅                       | ✅ [*[4]](#permissions-modifier-limitations)  |             ❌              |                ❌                 |                    ❌                     |
| [$redirect](#redirect-modifier)             |                      ✅                      |                      ✅                       |   ✅ [*[5]](#redirect-modifier-limitations)   |                      ✅                       |             ❌              |                ❌                 |                    ❌                     |
| [$redirect-rule](#redirect-rule-modifier)   |                      ✅                      |                      ✅                       |                      ❌                       |                      ✅                       |             ❌              |                ❌                 |                    ❌                     |
| [$referrerpolicy](#referrerpolicy-modifier) |                      ✅                      |                      ❌                       |                      ❌                       |                      ❌                       |             ❌              |                ❌                 |                    ❌                     |
| [$removeheader](#removeheader-modifier)     |                      ✅                      | ✅ [*[7]](#removeheader-modifier-limitations) | ✅ [*[7]](#removeheader-modifier-limitations) | ✅ [*[6]](#removeheader-modifier-limitations) |             ❌              |                ❌                 |                    ❌                     |
| [$removeparam](#removeparam-modifier)       |                      ✅                      |                      ✅                       | ✅ [*[7]](#removeparam-modifier-limitations)  |                      ✅                       |             ❌              |                ❌                 |                    ❌                     |
| [$replace](#replace-modifier)               |                      ✅                      |                      ❌                       |                      ❌                       |                      ✅                       |             ❌              |                ❌                 |                    ❌                     |
| [$urltransform](#urltransform-modifier)     |                      ✅                      |                      ✅                       | ✅ [*[8]](#urltransform-modifier-limitations) |                      ✅                       |             ❌              |                ❌                 |                    ❌                     |
| [$reason](#reason-modifier)                 |                      ✅                      |                      ✅                       |                      ✅                       |                      ✅                       |             ❌              |                ❌                 |                    ❌                     |
| [noop](#noop-modifier)                      |                      ✅                      |                      ✅                       |                      ✅                       |                      ✅                       |             ✅              |                ✅                 |                    ❌                     |
| [$empty 👎](#empty-modifier "udfaset")       |                      ✅                      |                      ✅                       |                      ✅                       |                      ✅                       |             ❌              |                ❌                 |                    ❌                     |
| [$mp4 👎](#mp4-modifier "udfaset")           |                      ✅                      |                      ✅                       |                      ✅                       |                      ✅                       |             ❌              |                ❌                 |                    ❌                     |

:::note

- ✅ — fuldt understøttet
- ✅ * — understøttet, men pålideligheden kan variere, eller begrænsninger kan forekomme; tjek modifikatorbeskrivelsen for flere detaljer
- ⏳ — funktion, der er planlagt implementeret, men som endnu ikke er tilgængelig i noget produkt
- ❌ — uunderstøttet
- 👎 — udfaset; dog stadig understøttet, men fjernes på et tidspunkt

:::

#### **`$all`** {#all-modifier}

Modifikatoren `$all` udgøres af [alle indholdstyper-modifikatorer](#content-type-modifiers) samt [`$popup`](#popup-modifier). F.eks. reglen `||example.org^$all` konverteres til reglen:

```adblock
||example.org^$document,subdocument,font,image,media,object,other,ping,script,stylesheet,websocket,xmlhttprequest,popup
```

:::caution Restriktioner

Denne modifikator kan ikke bruges som en undtagelse med markeringen `@@`.

:::

##### `$all`-modifikatorbegrænsninger {#all-modifier-limitations}

:::caution Begrænsninger

Da `$popup` er en del af `$all`, understøttes modifikatoren `$all` ikke af AdGuard til Chrome MV3 grundet [`$popup`-modifikatorbegrænsninger](#popup-modifier-limitations).

:::

:::info Kompatibilitet

Regler med modifikatoren `$all` understøttes ikke af AdGuard Mini til Android.

:::

#### **`$badfilter`** {#badfilter-modifier}

Regler med modifikatoren `$badfilter` deaktiverer andre basisregler, til hvilke de henviser. Dette betyder, at teksten i den deaktiverede regel bør matche teksten i reglen `$badfilter` (uden modifikatoren `$badfilter`).

**Eksempler**

- `||example.com$badfilter` dealtiverer `||example.com`
- `||example.com$image,badfilter` dealtiverer `||example.com$image`
- `@@||example.com$badfilter` dealtiverer `@@||example.com`
- `||example.com$domain=domain.com,badfilter` dealtiverer `||example.com$domain=domain`

Regler med modifikatoren `$badfilter` kan deaktivere andre basisregler for specifikke domæner, hvis de opfylder flg. betingelser:

1. Reglen har en `$domain`-modifikator
1. Reglen har ikke et negeret domæne `~` i modifikatorværdien `$domain`

I så fald vil reglen `$badfilter` deaktivere den modsvarende regel for domæner angivet i både `$badfilter` og basisregler. Bemærk, at [jokertegn-TLD-logik](#wildcard-for-tld) også fungerer her.

**Eksempler**

- `/some$domain=example.com|example.org|example.io` deaktiveres for `example.com` af `/some$domain=example.com,badfilter`
- `/some$domain=example.com|eksempel.org|example.io` er deaktiveret for `example.com` og `example.org` af `/some$domain=example.com|example.org,badfilter`
- `/some$domain=example.com|example.org` og `/some$domain=example.io` er helt deaktiveret af `/some$domain=example.com|example.org|example.io,badfilter`
- `/some$domain=example.com|example.org|example.io` er helt deaktiveret af `/some$domain=example.*,badfilter`
- `/some$domain=example.*` er deaktiveret for `example.com` og `example.org` af `/some$domain=example.com|example.org,badfilter`
- `/some$domain=example.com|example.org|example.io` er IKKE deaktiveret for `example.com` af `/some$domain=example.com|~example.org,badfilter`, da værdien af modifikatoren `$domain` indeholder et negeret domæne

##### `$badfilter`-modifikatorbegrænsninger {#badfilter-modifier-limitations}

:::caution Begrænsninger

I [AdGuard til Chromium MV3][ext-mv3], anvendes en regel med modifikatoren `$badfilter` kun i DNR, såfremt den helt annullerer kildereglen. Beregning er ikke mulig, hvis den kun delvist annulleres. [Eksempler][badfilter-in-mv3].

:::

:::info Kompatibilitet

Regler med modifikatoren `$badfilter` understøttes ikke af AdGuard Mini til Android.

:::

#### **`$cookie`** {#cookie-modifier}

Modifikatoren `$cookie` ændrer regeladfærden fuldstændigt. I stedet for at blokere en forespørgsel, får denne modifikator AdGuard til at undertrykke eller ændre headerne `Cookie` og `Set-Cookie`.

**Flere regler matchende én enkelt forespørgsel**

Matcher flere `$cookie`-regler én enkelt forespørgsel, anvendes hver af dem én efter én.

**Syntaks**

```adblock
$cookie [= navn[; maxAge = sekunder [; sameSite = strategi ]]]
```

hvor:

- **`navn`** — valgfrit, streng eller regulært udtryk til at matche cookienavnet.
- **`sekunder`** — antal sekunder fra det aktuelle tidspunkt til udskydelse af cookieudlløbsdatoen.
- **`strategy`** — streng til [Same-Site](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie/SameSite)-strategi, der skal anvendes på cookien.

F.eks.

```adblock
||example.org^$cookie=NAME;maksAge=3600;sameSite=lax
```

hver gang AdGuard støder på en cookie kaldet `NAME` i en forespørgsel til `example.org`, sker flg.:

- Dens udløbsdato sættes til aktuelt tidspunkt plus `3600` sekunder
- Får cookien til at bruge [Same-Site](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie/SameSite) "lax"-strategien.

**Escape af specialtegn**

Bruges det regulære udtryk `name` til matchning, skal to tegn escapes: Komma `,` og dollartegn `$`. Brug en omvendt skråstreg, `\`, til at escape hver af dem. F.eks. ser et escaped komma således ud: `\,`.

**Eksempler**

- `||example.org^$cookie` blokerer **alle** cookies sat af `example.org`; svarer til indstillingen `maxAge=0`
- `$cookie=__cfduid` blokerer CloudFlare-cookies overalt
- `$cookie=/__utm[a-z]/` blokerer Google Analytics-cookies overalt
- `||facebook.com^$third-party,cookie=c_user` forhindrer Facebook i at spore brugeren, selv hvis indlogget

Der er to metoder til deaktivering af `$cookie`-regler: Den primære metode involverer brug af en undtagelse markeret med `@@` — `@@||example.org^$cookie`. Den alternative metode anvender en `$urlblock`-undtagelse (også inkluderet under `$document`-undtagelsesaliaset — `$elemhide,jsinject,content,urlblock,extension`). Sådan fungerer det:

- `@@||example.org^$cookie` afblokerer alle cookies sat af `example.org`
- `@@||example.org^$urlblock` afblokerer alle cookies sat af `example.org` og deaktiverer blokering af alle forespørgsler sendt fra `example.org`
- `@@||example.org^$cookie=concept` afblokerer én enkelt cookie ved navn `concept`
- `@@||example.org^$cookie=/^_ga_/` afblokerer hver cookie matchende det regulære udtryk

##### `$cookie`-modifikatorbegrænsninger {#cookie-modifier-limitations}

:::caution Begrænsninger

In [AdGuard for Chromium MV3][ext-mv3], we delete cookies in 2 ways: from `content-script` side (to which we have access) and from `onBeforeSendHeaders` listener. Since `onBeforeSendHeaders` and other listeners are no longer blocking, we are not able to delete them in all cases. You can check if a rule works with [this test](https://testcases.agrd.dev/Filters/cookie-rules/test-cookie-rules).

:::

:::caution Restriktioner

`$cookie` rules support these types of modifiers: `$domain`, `$~domain`, `$important`, `$third-party`, `$~third-party`, `strict-third-party`, and `strict-first-party`.

:::

:::info Kompatibilitet

Regler med modifikatoren `$cookie` understøttes ikke af AdGuard til iOS og AdGuard Mini til Mac/Android.

:::

#### **`$csp`** {#csp-modifier}

This modifier completely changes the rule behavior. If it is applied to a rule, the rule will not block the matching request. Response headers will be modified instead.

:::info

In order to use this type of rules, it is required to have the basic understanding of the [Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy) security layer.

:::

For forespørgsler matchende en `$csp`-regel vil svarsikkerhedspolitikken blive styrket ved at forbedre indholdssikkerhedspolitikken, svarende til indholdssikkerhedspolitikken for `$csp`-modifikatorindhold. `$csp`-regler anvendes uafhængigt af alle øvrige regeltyper. **Kun undtagelser på dokumentniveau** kan påvirke den (se eksempelafsnittet), men ingen øvrige basisregler.

**Flere regler matchende én enkelt forespørgsel**

Matcher flere `$csp`-regler én enkelt forespørgsel, anvendes de én efter én.

**Syntaks**

`$csp`-værdisyntaks svarer til Indholdssikkerhedspolitik-header-syntaksen.

`$csp`-værdien kan være tom i tilfælde af undtagelsesregler. Se eksempelafsnittet nedenfor.

**Eksempler**

- `||example.org^$csp=frame-src 'none'` blokerer alle frames på example.org inkl. underdomæner.
- `@@||example.org/page/*$csp=frame-src 'none'` deaktiverer alle regler med modifikatoren `$csp` matchende nøjagtigt `frame-src 'none'` på alle sider matchende regelmønsteret. F.eks. reglen ovenfor.
- `@@||example.org/page/*$csp` deaktiverer alle `$csp`-regler på alle sider matchende regelmønsteret.
- `||example.org^$csp=script-src 'self' 'unsafe-eval' http: https:` deaktiverer inline-scripts på alle sider matchende regelmønsteret.
- `@@||example.org^$document` eller `@@||example.org^$urlblock` deaktiverer alle `$csp`-regler på alle sider matchende regelmønstret.

:::caution Restriktioner

- Flg. tegn er ugyldige i `$csp`-værdien: `,`, `$`.
- `$csp`-regler understøtter de tre modifikatortyper `$domain`, `$important` og `$subdocument`.
- Regler med `report-*`-direktiver anses for ugyldige.

:::

:::info Kompatibilitet

Regler med modifikatoren `$csp` understøttes ikke af AdGuard til iOS og AdGuard Mini til Mac/Android.

:::

#### **`$hls`** {#hls-modifier}

`$hls`-regler ændrer svaret på en matchende forespørgsel. De er tænkt som en bekvem måde til fjernelse af segmenter fra [HLS-afspilningslister (RFC 8216)](https://datatracker.ietf.org/doc/html/rfc8216).

:::note

Ordet "segment" i dette dokument refererer til enten et "Mediesegment" eller en "afspilningsliste" som en del af en "Hovedafspilningsliste": `$hls`-regler skelner ikke mellem "Hovedafspilningsliste" og "Medieafspilningsliste".

:::

**Syntaks**

- `||example.org^$hls=urlpattern` fjerner segmenter, hvis URL matcher URL-mønstret `urlpattern`. Mønstret fungerer på samme måde som i basis-URL-reglerne, men tegnene `/`, `$` og `,` skal dog escapes med `\` i `urlpattern`.
- `||example.org^$hls=/regexp/options` fjerner segmenter, hvor URL'en eller et tag (for visse indstillinger, hvis de findes) matches af det regulære udtryk `regexp`. Tilgængelige `valgmuligheder` er:
    - `t` — i stedet for at teste segmentets URL, test hvert af segmentets tags ift. det regulære udtryk. Et segment med et matchende tag fjernes;
    - `i` — får det regulære udtryk til at skelne mellem minuskeler/majuskler.

Tegnene `/`, `$` og `,` skal escapes med `\` i selve `regexp`.

**Undtagelser**

Basis-URL-undtagelser skal ikke deaktivere regler med modifikatoren `$hls`. Disse kan deaktiveres som angivet nedenfor:

- `@@||example.org^$hls` deaktiverer alle `$hls`-regler til svar fra URL'er matchende `||example.org^`.
- `@@||example.org^$hls=text` deaktiverer alle `$hls`-regler, hvor værdien af modifikatoren `$hls` er lig med `text` for svar fra URL'er matchende `||example.org^`.

:::tip

`$hls`-regler kan også deaktiveres af `$document`-, `$content`- og `$urlblock`-undtagelsesregler.

:::

:::note

Matcher flere `$hls`-regler samme forespørgsel, er deres effekt kumulativ.

:::

**Eksempler**

- `||example.org^$hls=\/videoplayback^?*&source=dclk_video_ads` fjerner alle segmenter med den matchende URL.
- `||example.org^$hls=/\/videoplayback\/?\?.*\&source=dclk_video_ads/i` opnår sort set det samme med et regulært udtryk fremfor et URL-mønster.
- `||example.org^$hls=/#UPLYNK-SEGMENT:.*\,ad/t` fjerner alle segmenter med det matchende tag.

**HLS-afspilningslisteanatomi**

En hurtig oversigt over [specifikationen](https://datatracker.ietf.org/doc/html/rfc8216):

1. En HLS-afspilningsliste er en samling af tekstlinjer
1. En linje kan være tom, en kommentar (starter med `#`), et tag (starter også med `#`, kan kun genkendes på navn) eller en URL
1. En URL-linje kaldes et "segment"
1. Tags kan gælde for et enkelt segment, dvs. den første URL-linje efter tagget, for alle segmenter efter tagget og indtil tagget med samme navn eller for hele afspilningslisten

Nogle specifikke punkter for operationen af `$hls`-regler:

1. Når et segment fjernes, fjernes også alle tags gældende alene dette segment
1. Når et tag gælder for flere segmenter, og alle disse segmenter fjernes, fjernes tagget ligeledes
1. Da forskellige typer tags ikke kan genkendes via syntaks, genkendes alle de tags, som er angivet af RFC'en, plus nogle ikke-standard tags, som er set i feltet. Alle linjer startende med `#`, og som ikke genkendes som et tag, sendes igennem uden ændringer og matches ikke mod reglerne
1. Tags will not be matched if they apply to the entire playlist, and `$hls` rules cannot be used to remove them, as these rule types are intended for segment removals. If you know what you are doing, you can use `$replace` rules to remove or rewrite just a single tag from the playlist

**An example of a transformation done by the rules:**

<details>
<summary>Original response</summary>

```text
#EXTM3U
#EXT-X-TARGETDURATION:10
#EXTINF,5
preroll.ts
#UPLYNK-SEGMENT:abc123,ad
#UPLYNK-KEY:aabb1122
#EXT-X-DISCONTINUITY
#EXTINF,10
01.ts
#EXTINF,10
02.ts
#UPLYNK-SEGMENT:abc123,segment
#UPLYNK-KEY:ccdd2233
#EXT-X-DISCONTINUITY
#EXTINF,10
01.ts
#EXTINF,10
02.ts
#EXT-X-ENDLIST
```

</details>

<details>
<summary>Applied rules</summary>

```adblock
||example.org^$hls=preroll
||example.org^$hls=/#UPLYNK-SEGMENT:.*\,ad/t
```

</details>

<details>
<summary>Modified response</summary>

```text
#EXTM3U
#EXT-X-TARGETDURATION:10
#UPLYNK-SEGMENT:abc123,segment
#UPLYNK-KEY:ccdd2233
#EXT-X-DISCONTINUITY
#EXTINF,10
01.ts
#EXTINF,10
02.ts
#EXT-X-ENDLIST
```

</details>

:::caution Restriktioner

- Rules with the `$hls` modifier can only be used [**in trusted filters**](#trusted-filters).
- `$hls` rules are compatible with the modifiers `$domain`, `$third-party`, `$strict-third-party`, `$strict-first-party`, `$app`, `$important`, `$match-case`, and `$xmlhttprequest` only.
- `$hls` rules only apply to HLS playlists, which are UTF-8 encoded text starting with the line `#EXTM3U`. Any other response will not be modified by these rules.
- `$hls` rules do not apply if the size of the original response is more than 10 MB.

:::

:::info Kompatibilitet

Regler med modifikatoren `$hls` understøttes af AdGuard til Windows/Mac/Android/Linus med [CoreLibs][] fra v1.10.

:::

#### **`$inline-script`** {#inline-script-modifier}

The `$inline-script` modifier is designed to block inline JavaScript embedded into the web page, using Content Security Policy (CSP). It improves security and privacy by preventing application of inline ads or potentially malicious scripts. The rule `||example.org^$inline-script` is converting into the CSP-syntax rule:

```adblock
||example.org^$csp=script-src 'self' 'unsafe-eval' http: https: data: blob: mediastream: filesystem:
```

#### **`$inline-font`** {#inline-font-modifier}

The `$inline-font` modifier is designed to block inline fonts embedded into the web page, using Content Security Policy (CSP). It improves security and privacy by preventing application of inline fonts that could be used for data collection and fingerprinting. The rule `||example.org^$inline-font` is converting into the CSP-syntax rule:

```adblock
||example.org^$csp=font-src 'self' 'unsafe-eval' http: https: data: blob: mediastream: filesystem:
```

#### **`$jsonprune`** {#jsonprune-modifier}

`$jsonprune` rules modify the response to a matching request by removing JSON items that match a modified [JSONPath](https://goessner.net/articles/JsonPath/) expression. They do not modify responses which are not valid JSON documents.

I AdGuard til Windows/Mac/Android med [CoreLibs][] fra v1.11 understøtter `$jsonprune` også ændring af JSONP (padded JSON) dokumenter.

**Syntaks**

- `||example.org^$jsonprune=expression` removes items that match the modified JSONPath expression `expression` from the response.

Due to the way rule parsing works, the characters `$` and `,` must be escaped with `\` inside `expression`.

The modified JSONPath syntax has the following differences from the original:

1. Script expressions are not supported
1. The supported filter expressions are:
    - `?(has <key>)` — true if the current object has the specified key
    - `?(key-eq <key> <value>)` — true if the current object has the specified key, and its value is equal to the specified value
    - `?(key-substr <key> <value>)` — true if the specified value is a substring of the value of the specified key of the current object
1. Whitespace outside of double- or single-quoted strings has no meaning
1. Both double- and single-quoted strings can be used
1. Expressions ending with `..` are not supported
1. Multiple array slices can be specified in square brackets

There are various online tools that make working with JSONPath expressions more convenient:

https://www.site24x7.com/tools/jsonpath-finder-validator.html https://jsonpathfinder.com/ https://jsonpath.com/

Keep in mind, though, that all JSONPath implementations have unique features/quirks and are subtly incompatible with each other.

**Undtagelser**

Basic URL exceptions shall not disable rules with the `$jsonprune` modifier. Disse kan deaktiveres som angivet nedenfor:

- `@@||example.org^$jsonprune` disables all `$jsonprune` rules for responses from URLs matching `||example.org^`.
- `@@||example.org^$jsonprune=text` disables all `$jsonprune` rules with the value of the `$jsonprune` modifier equal to `text` for responses from URLs matching `||example.org^`.

`$jsonprune` rules can also be disabled by `$document`, `$content` and `$urlblock` exception rules.

:::note

When multiple `$jsonprune` rules match the same request, they are sorted in lexicographical order, the first rule is applied to the original response, and each of the remaining rules is applied to the result of applying the previous one.

:::

**Eksempler**

- `||example.org^$jsonprune=\$..[one\, "two three"]` removes all occurrences of the keys "one" and "two three" anywhere in the JSON document.

<details>
<summary>Input</summary>

```json
{
    "one": 1,
    "two": {
        "two three": 23,
        "four five": 45
    }
}
```

</details>

<details>
<summary>Output</summary>

```json
{
    "two": {
        "four five": 45
    }
}
```

</details>

- `||example.org^$jsonprune=\$.a[?(has ad_origin)]` fjerner alle underordnede til `a`, som har en `ad_origin`-nøgle.

<details>
<summary>Input</summary>

```json
{
    "a": [
        {
            "ad_origin": "https://example.org",
            "b": 42
        },
        {
            "b": 1234
        }
    ]
}
```

</details>

<details>
<summary>Output</summary>

```json
{
    "a": [
        {
            "b": 1234
        }
    ]
}
```

</details>

- `||example.org^$jsonprune=\$.*.*[?(key-eq 'En eller anden nøgle' 'En eller anden værdi')]` fjerner alle elementer, som er på indlejringsniveau 3 og har egenskaben "En eller anden nøgle" lig med "En eller anden værdi".

<details>
<summary>Input</summary>

```json
{
    "a": {"b": {"c": {"En eller anden nøgle": "En eller anden værdi"}, "d": {"En eller anden nøgle": "Anden værdi"}}},
    "e": {"f": [{"En eller anden nøgle": "En eller anden værdi"}, {"En eller anden nøgle": "Anden værdi"}]}
}
```

</details>

<details>
<summary>Output</summary>

```json
{
    "a": {"b": {"d": {"En eller anden nøgle": "Anden værdi"}}},
    "e": {"f": [{"En eller anden nøgle": "Anden værdi"}]}
}
```

</details>

**Indlejrede JSONPath-udtryk**

I AdGuard til Windows, Mac og Android med [CoreLibs][] fra v1.11 kan JSONPath-udtryk bruges som nøgler i filterudtryk.

- `||example.org^$jsonprune=\$.elems[?(har "\$.a.b.c")]` fjerner alle underordnede til `elems` med en egenskab valgbar af JSONPath-udtrykket `$.a.b.c`.

<details>
<summary>Input</summary>

```json
{
    "elems": [
        {
            "a": {"b": {"c": 123}},
            "k": "v"
        },
        {
            "d": {"e": {"f": 123}},
            "k1": "v1"
        }
    ]
}
```

</details>

<details>
<summary>Output</summary>

```json
{
    "elems": [
        {
            "d": {"e": {"f": 123}},
            "k1": "v1"
        }
    ]
}
```

</details>

- `||example.org^$jsonprune=\$.elems[?(key-eq "\$.a.b.c" "abc")]` fjerner alle underordnede til `elems` med en egenskab valgbar af JSONPath-udtrykket `$.a.b.c` med en værdi lig med `"abc"`.

<details>
<summary>Input</summary>

```json
{
    "elems": [
        {
            "a": {"b": {"c": 123}}
        },
        {
            "a": {"b": {"c": "abc"}}
        }
    ]
}
```

</details>

<details>
<summary>Output</summary>

```json
{
    "elems": [
        {
            "a": {"b": {"c": 123}}
        }
    ]
}
```

</details>

:::caution Restriktioner

- `$jsonprune`-regler er kun kompatible med modifikatorerne `$domain`, `$third-party`, `$strict-third-party`, `$strict-first-party`, `$app`, `$important`, `$match-case` og `$xmlhttprequest`.
- `$jsonprune`-regler anvendes ikke, hvis det oprindelige svar er større end 10 MB.

:::

:::info Kompatibilitet

Regler med modifikatoren `$jsonprune` understøttes af AdGuard til Windows/Mac/Android/Linus med [CoreLibs][] fra v1.10.

:::

#### **`$xmlprune`** {#xmlprune-modifier}

`$xmlprune`-regler ændrer svaret på en matchende forespørgsel ved at fjerne XML-elementer matchende et [XPath 1.0](https://www.w3.org/TR/1999/REC-xpath-19991116/)-udtryk. Udtrykket skal returnere et [node-set](https://www.w3.org/TR/1999/REC-xpath-19991116/#node-sets). `$xmlprune`-regler ændrer ikke svar, som ikke er korrekt formaterede XML-dokumenter.

**Syntaks**

- `||example.org^$xmlprune=expression` fjerner elementer matchende XPath-udtrykket `-expression` fra svaret.

Due to the way rule parsing works, the characters `$` and `,` must be escaped with `\` inside `expression`.

**Undtagelser**

Basic URL exceptions shall not disable rules with the `$xmlprune` modifier. Disse kan deaktiveres som angivet nedenfor:

- `@@||example.org^$xmlprune` disables all `$xmlprune` rules for responses from URLs matching `||example.org^`.
- `@@||example.org^$xmlprune=text` disables all `$xmlprune` rules with the value of the `$xmlprune` modifier equal to `text` for responses from URLs matching `||example.org^`.

`$xmlprune` rules can also be disabled by `$document`, `$content` and `$urlblock` exception rules.

:::note

When multiple `$xmlprune` rules match the same request, they are applied in lexicographical order.

:::

**Eksempler**

- `||example.org^$xmlprune=/bookstore/book[position() mod 2 = 1]` removes odd-numbered books from the bookstore.

<details>
<summary>Input</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>

<bookstore>

  <book category="cooking">
    <title lang="en">Everyday Italian</title>
    <author>Giada De Laurentiis</author>
    <year>2005</year>
    <price>30.00</price>
  </book>

  <book category="children">
    <title lang="en">Harry Potter</title>
    <author>J K. Rowling</author>
    <year>2005</year>
    <price>29.99</price>
  </book>

  <book category="web">
    <title lang="en">XQuery Kick Start</title>
    <author>James McGovern</author>
    <author>Per Bothner</author>
    <author>Kurt Cagle</author>
    <author>James Linn</author>
    <author>Vaidyanathan Nagarajan</author>
    <year>2003</year>
    <price>49.99</price>
  </book>

  <book category="web">
    <title lang="en">Learning XML</title>
    <author>Erik T. Ray</author>
    <year>2003</year>
    <price>39.95</price>
  </book>

</bookstore>
```

</details>

<details>
<summary>Output</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>

<bookstore>



<book category="children">
  <title lang="en">Harry Potter</title>
  <author>J K. Rowling</author>
  <year>2005</year>
  <price>29.99</price>
</book>



<book category="web">
  <title lang="en">Learning XML</title>
  <author>Erik T. Ray</author>
  <year>2003</year>
  <price>39.95</price>
</book>

</bookstore>
```

</details>

- `||example.org^$xmlprune=/bookstore/book[year = 2003]` removes books from the year 2003 from the bookstore.

<details>
<summary>Input</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>

<bookstore>

  <book category="cooking">
    <title lang="en">Everyday Italian</title>
    <author>Giada De Laurentiis</author>
    <year>2005</year>
    <price>30.00</price>
  </book>

  <book category="children">
    <title lang="en">Harry Potter</title>
    <author>J K. Rowling</author>
    <year>2005</year>
    <price>29.99</price>
  </book>

  <book category="web">
    <title lang="en">XQuery Kick Start</title>
    <author>James McGovern</author>
    <author>Per Bothner</author>
    <author>Kurt Cagle</author>
    <author>James Linn</author>
    <author>Vaidyanathan Nagarajan</author>
    <year>2003</year>
    <price>49.99</price>
  </book>

  <book category="web">
    <title lang="en">Learning XML</title>
    <author>Erik T. Ray</author>
    <year>2003</year>
    <price>39.95</price>
  </book>

</bookstore>
```

</details>

<details>
<summary>Output</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>

<bookstore>

<book category="cooking">
  <title lang="en">Everyday Italian</title>
  <author>Giada De Laurentiis</author>
  <year>2005</year>
  <price>30.00</price>
</book>

<book category="children">
  <title lang="en">Harry Potter</title>
  <author>J K. Rowling</author>
  <year>2005</year>
  <price>29.99</price>
</book>





</bookstore>
```

</details>

- `||example.org^$xmlprune=//*/@*` removes all attributes from all elements.

<details>
<summary>Input</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>

<bookstore location="cy">

  <book category="cooking">
    <title lang="en">Everyday Italian</title>
    <author>Giada De Laurentiis</author>
    <year>2005</year>
    <price>30.00</price>
  </book>

</bookstore>
```

</details>

<details>
<summary>Output</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>

<bookstore>

  <book>
    <title>Everyday Italian</title>
    <author>Giada De Laurentiis</author>
    <year>2005</year>
    <price>30.00</price>
  </book>

</bookstore>
```

</details>

:::caution Restriktioner

- `$xmlprune` rules are only compatible with these modifiers: `$domain`, `$third-party`, `$strict-third-party`, `$strict-first-party`, `$app`, `$important`, `$match-case`, and `$xmlhttprequest`.
- `$xmlprune` rules do not apply if the size of the original response is greater than 10 MB.

:::

:::info Kompatibilitet

Regler med modifikatoren `$xmlprune` understøttes af AdGuard til Windows/Mac/Android/Linux med [CoreLibs][] fra v1.15.

:::

#### **`$network`** {#network-modifier}

This is basically a Firewall-like rule allowing to fully block or unblock access to a specified remote address.

1. `$network` rules match **IP addresses only**! You cannot use them to block or unblock access to a domain.
2. To match an IPv6 address, you have to use the collapsed syntax, e.g. use `[2001:4860:4860::8888]$network` instead of `[2001:4860:4860:0:0:0:0:8888]$network`.
3. An allowlist `$network` rule makes AdGuard bypass data to the matching endpoint, hence there will be no further filtering at all.
4. If the IP part starts and ends with `/` character, it is treated as a regular expression.

We recommend to get acquainted with this [article](#regexp-support) for better understanding of regular expressions.

:::caution Restriktioner

The `$network` modifier can only be used in rules together with the `$app` and `$important` modifiers, and not with any other modifiers.

:::

**Eksempler**

- `174.129.166.49:3478^$network` blocks access to `174.129.166.49:3478` (but not to `174.129.166.49:34788`).
- `[2001:4860:4860::8888]:443^$network` blocks access to `[2001:4860:4860::8888]:443`.
- `174.129.166.49$network` blocks access to `174.129.166.49:*`.
- `@@174.129.166.49$network` makes AdGuard bypass data to the endpoint. No other rules will be applied.
- `/.+:3[0-9]{4}/$network` blocks access to any port from 30000 to 39999.
- `/8.8.8.(:?8|4)/$network` blocks access to both `8.8.8.8` and `8.8.8.4`.

:::info Kompatibilitet

Kun AdGuard til Windows/Mac/Android er teknisk i stand til at anvende regler med modifikatoren `$network`.

:::

#### **`$permissions`** {#permissions-modifier}

This modifier completely changes the rule behavior. If it is applied to a rule, the rule will not block the matching request. Response headers will be modified instead.

:::info

In order to use this type of rules, it is required to have a basic understanding of the [Permissions Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Permissions_Policy) security layer.

:::

For the requests matching a `$permissions` rule, AdGuard strengthens response's permissions policy by adding an additional permission policy equal to the `$permissions` modifier contents. `$permissions` rules are applied independently from any other rule type. **Kun undtagelser på dokumentniveau** kan påvirke den (se eksempelafsnittet), men ingen øvrige basisregler.

**Syntaks**

`$permissions` value syntax is identical to that of the `Permissions-Policy` header [syntax](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Permissions-Policy) with the following exceptions:

1. A comma that separates multiple features **MUST** be escaped — see examples below.
2. A pipe character (`|`) can be used instead of a comma to separate features.

Available directives are listed in the [Permissions Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Permissions-Policy#directives) article.

`$permissions` value can be empty in the case of exception rules — see examples below.

**Eksempler**

- `||example.org^$permissions=autoplay=()` disallows autoplay media requested through the `HTMLMediaElement` interface across `example.org`.
- `@@||example.org/page/*$permissions=autoplay=()` disables all rules with the `$permissions` modifier exactly matching `autoplay=()` on all the pages matching the rule pattern. F.eks. reglen ovenfor. It is important to note that the exception rule only takes effect in the case of an **exact value match**. For example, if you want to disable the rule  `$permissions=a=()\,b=()`, you need exception rule `@@$permissions=a=()\,b=()`, and **not** `@@$permissions=b=()\,a=()`, **nor** `@@$permissions=b=()` because `b=()\,a=()` or `b=()` does not match with `a=()\,b=()`.
- `@@||example.org/page/*$permissions` disables all the `$permissions` rules on all the pages matching the rule pattern.
- `$domain=example.org|example.com,permissions=storage-access=()\, camera=()` disallows using the Storage Access API to request access to unpartitioned cookies and using video input devices across `example.org` and `example.com`.
- `$domain=example.org|example.com,permissions=storage-access=()|camera=()` does the same — a `|` can be used to separate the features instead of an escaped comma.
- `@@||example.org^$document` or `@@||example.org^$urlblock` disables all the `$permission` rules on all the pages matching the rule pattern.

:::note

`$permissions` rules only take effect for main frame and sub frame requests. This means they are applied when a page is loaded or when an iframe is loaded.

:::

:::note

If there are multiple `$permissions` rules that match the same request, multiple `Permissions-Policy` headers will be added to the response for each rule with their `$permissions` value. So if you have two rules: `||example.org^$permissions=autoplay=()` and `||example.org^$permissions=geolocation=()\,camera=()` that match the same request, the response will contain two `Permissions-Policy` headers: `autoplay=()` and `geolocation=()\,camera=()`.

:::

##### `$permissions` modifier limitations {#permissions-modifier-limitations}

:::caution Begrænsninger

Firefox ignores the `Permissions-Policy` header. For more information, see [this issue](https://bugzilla.mozilla.org/show_bug.cgi?id=1694922).

:::

:::caution Restriktioner

1. Characters forbidden in the `$permissions` value: `$`.
2. `$permissions` is compatible with a limited set of modifiers: `$domain`, `$important`, `$subdocument`, and [content-type modifiers](#content-type-modifiers).
3. `$permissions` rules that do not have any [content-type modifiers](#content-type-modifiers) will match only requests where content type is `document`.

:::

:::info Kompatibilitet

- Regler med modifikatoren `$permissions` understøttes af AdGuard til Windows/Mac/Android/Linux med [CoreLins][] fra v1.11 samt AdGuard Browser Extension med [TSUrlFilter][] fra v3.0.0.
- Pipe-separator, `|`, i stedet for escapet komma, understøttes af AdGuard til Windows/Mac/Android/Linux med [CoreLibs][] fra v1.14 og AdGuard Browser Extension med [TSUrlFilter][] fra v3.0.0.

:::

#### **`$redirect`** {#redirect-modifier}

AdGuard is able to redirect web requests to a local "resource".

**Syntaks**

AdGuard uses the same filtering rule syntax as uBlock Origin. Also, it is compatible with ABP `$rewrite=abp-resource` modifier.

`$redirect` is a modifier for the [basic filtering rules](#basic-rules) so rules with this modifier support all other basic modifiers like `$domain`, `$third-party`, `$script`, etc.

The value of the `$redirect` modifier must be the name of the resource that will be used for redirection.

##### Disabling `$redirect` rules

- `||example.org/script.js$script,redirect=noopjs` — this rule redirects all requests to `example.org/script.js` to the resource named `noopjs`.
- `||example.org/test.mp4$media,redirect=noopmp4-1s` — this rule redirects all requests to `example.org/test.mp4` to the resource named `noopmp4-1s`.
- `@@||example.org^$redirect` will disable all `$redirect` rules for URLs that match `||example.org^`.
- `@@||example.org^$redirect=nooptext` will disable all rules with `$redirect=nooptext` for any request that matches `||example.org^`.

More information on redirects and their usage is available [on GitHub](https://github.com/AdguardTeam/Scriptlets#redirect-resources).

##### Priorities of `$redirect` rules {#redirect-rule-priorities}

`$redirect` rules have higher priority than regular basic blocking rules. This means that if there is a basic blocking rule, the `$redirect` rule will override it. Allowlist rules with `@@` mark have higher priority than `$redirect` rules. If a basic rule with the `$important` modifier and the `$redirect` rule matches the same URL, the latter is overridden unless it's also marked as `$important`.

<!-- Please do not replace `>` by `→` -->

**In short: `$important` > `@@` > `$redirect` > `basic rules`.**

Gå til [regelprioriteter](#rule-priorities) for flere detaljer.

##### `$redirect` modifier limitations {#redirect-modifier-limitations}

:::caution Begrænsninger

In [AdGuard for Chromium MV3][ext-mv3], allowlist rules with `$redirect` are not supported.

:::

:::info Kompatibilitet

- Regler modifikatoren `$redirect` understøttes ikke af [AdGuard Mini til Android][mini-android], [AdGuard til iOS][ios-app] og [AdGuard Mini til Mac][mini-mac] .
- `$redirect` in uBlock Origin supports specifying priority, e.g. `$redirect=noopjs:42`. AdGuard does not support it and instead just discards the priority postfix.

:::

#### **`$redirect-rule`** {#redirect-rule-modifier}

This is basically an alias to [`$redirect`](#redirect-modifier) since it has the same "redirection" values and the logic is almost similar. The difference is that `$redirect-rule` is applied only in the case when the target request is blocked by a different basic rule.

Gå til [regelprioriteter](#rule-priorities) for flere detaljer.

Negating `$redirect-rule` works exactly the same way as for regular `$redirect` rules. Even more than that, `@@||example.org^$redirect` will negate both `$redirect` and `$redirect-rule` rules.

**Eksempler**

```adblock
||example.org/script.js
||example.org^$redirect-rule=noopjs
```

In this case, only requests to `example.org/script.js` will be "redirected" to `noopjs`. All other requests to `example.org` will be kept intact.

:::info Kompatibilitet

Regler med modifikatoren `$redirect-rule` understøttes ikke af [AdGuard Mini til Android][mini-android], [AdGuard til iOS][ios-app], [AdGuard Mini til Mac][mini-mac] og [AdGuard til Chromium MV3][ext-mv3]. [The discussion about adding support for `$redirect-rule` rules in MV3 extensions](https://github.com/w3c/webextensions/issues/493) is currently open.

:::

#### **`$referrerpolicy`** {#referrerpolicy-modifier}

These rules allow overriding of a page's [referrer policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Referrer-Policy). Responses to matching requests will have all of their `Referrer-Policy` headers replaced with a single header with the value equal to the matching rule's modifier value. If the response carries an HTML document with a `<meta name="referrer"...` tag, the `content` attribute of the tag will also be replaced with the modifier value.

An exception rule with a modifier value disables the blocking rule with the same modifier value. An exception rule without a modifier value disables all matched referrer-policy rules.

If a request matches multiple `$referrerpolicy` rules not disabled by exceptions, only one of them (it is not specified which one) is applied. `$referrerpolicy` rules without specified [content-type modifiers](#content-type-modifiers) apply to `$document` and `$subdocument` content types.

**Eksempler**

- `||example.com^$referrerpolicy=unsafe-url` overrides the referrer policy for `example.com` with `unsafe-url`.
- `@@||example.com^$referrerpolicy=unsafe-url` disables the previous rule.
- `@@||example.com/abcd.html^$referrerpolicy` disables all `$referrerpolicy` rules on `example.com/abcd.html`.

:::info Kompatibilitet

Regler med modifikatoren `$referrerpolicy` understøttes af AdGuard til Windows/Mac/Android/Linux med [CoreLibs][] fra v1.12.

:::

#### **`$removeheader`** {#removeheader-modifier}

Rules with `$removeheader` modifier are intended to remove headers from HTTP requests and responses. The initial motivation for this rule type is to be able to get rid of the `Refresh` header which is often used to redirect users to an undesirable location. However, this is not the only case where this modifier can be useful.

Just like `$csp`, `$redirect`, `$removeparam`, and `$cookie`, this modifier exists independently, rules with it do not depend on the regular basic rules, i.e. regular exception or blocking rules will not affect it. By default, it only affects response headers. However, you can also change it to remove headers from HTTP requests as well.

**Syntaks**

**Basic syntax**

- `||example.org^$removeheader=header-name` removes a **response** header called `header-name`
- `||example.org^$removeheader=request:header-name` removes a **request** header called `header-name`

`$removeheader` is case-insensitive, but we suggest always using lower case.

**Negating `$removeheader`**

This type of rules works pretty much the same way it works with `$csp` and `$redirect` modifiers.

Use `@@` to negate `$removeheader`:

- `@@||example.org^$removeheader` negates **all** `$removeheader` rules for URLs that match `||example.org^`.
- `@@||example.org^$removeheader=header` negates the rule with `$removeheader=header` for any request matching `||example.org^`.

`$removeheader` rules can also be disabled by `$document` and `$urlblock` exception rules. But basic exception rules without modifiers will not do that. For example, `@@||example.com^` will not disable `$removeheader=p` for requests to `example.com`, but `@@||example.com^$urlblock` will. En `$removeheader`-regel med `$important`, der rangerer højere end undtagelsen, gælder stadig; en undtagelse, der også har `$important`, rangerer til gengæld højere end den, f.eks. `@@||example.com^$document,important`.

:::note

In case of multiple `$removeheader` rules matching a single request, we will apply each of them one by one.

:::

**Eksempler**

- `||example.org^$removeheader=refresh` removes `Refresh` header from all HTTP responses returned by `example.org` and its subdomains.
- `||example.org^$removeheader=request:x-client-data` removes `X-Client-Data` header from all HTTP requests.
- Next block of rules removes `Refresh` and `Location` headers from all HTTP responses returned by `example.org` save for requests to `example.org/path/*`, for which no headers will be removed:

    ```adblock
    ||example.org^$removeheader=refresh
    ||example.org^$removeheader=location
    @@||example.org/path/$removeheader
    ```

##### `$removeheader` modifier limitations {#removeheader-modifier-limitations}

:::caution Begrænsninger

[AdGuard for Chromium MV3][ext-mv3] has some limitations:

- Negation and allowlist rules are not supported.
- Group of similar `$removeheader` rules will be combined into one declarative rule. F.eks.:

    ```bash
    ||testcases.adguard.com$xmlhttprequest,removeheader=p1case1
    ||testcases.adguard.com$xmlhttprequest,removeheader=P2Case1
    $xmlhttprequest,removeheader=p1case2
    $xmlhttprequest,removeheader=P2case2
    ```

    konverteres til

    ```bash
    [
      {
        "id": 1,
        "action": {
          "type": "modifyHeaders",
          "responseHeaders": [
            {
                "header": "p1case1",
                "operation": "remove"
            },
            {
                "header": "P2Case1",
                "operation": "remove"
            },
          ]
        },
        "condition": {
          "urlFilter": "||testcases.adguard.com",
          "resourceTypes": [
            "xmlhttprequest"
          ]
        }
      },
      {
        "id": 2,
        "action": {
          "type": "modifyHeaders",
          "responseHeaders": [
            {
                "header": "p1case2",
                "operation": "remove"
            },
            {
                "header": "P2case2",
                "operation": "remove"
            }
          ]
        },
        "condition": {
          "resourceTypes": [
            "xmlhttprequest"
          ]
        }
      }
    ]
    ```

:::

:::caution Restriktioner

This type of rules can only be used [**in trusted filters**](#trusted-filters).

1. In order to avoid compromising the security `$removeheader` cannot remove headers from the list below:
    - `access-control-allow-origin`
    - `access-control-allow-credentials`
    - `access-control-allow-headers`
    - `access-control-allow-methods`
    - `access-control-expose-headers`
    - `access-control-max-age`
    - `access-control-request-headers`
    - `access-control-request-method`
    - `origin`
    - `timing-allow-origin`
    - `allow`
    - `cross-origin-embedder-policy`
    - `cross-origin-opener-policy`
    - `cross-origin-resource-policy`
    - `content-security-policy`
    - `content-security-policy-report-only`
    - `expect-ct`
    - `feature-policy`
    - `origin-isolation`
    - `strict-transport-security`
    - `upgrade-insecure-requests`
    - `x-content-type-options`
    - `x-download-options`
    - `x-frame-options`
    - `x-permitted-cross-domain-policies`
    - `x-powered-by`
    - `x-xss-protection`
    - `public-key-pins`
    - `public-key-pins-report-only`
    - `sec-websocket-key`
    - `sec-websocket-extensions`
    - `sec-websocket-accept`
    - `sec-websocket-protocol`
    - `sec-websocket-version`
    - `p3p`
    - `sec-fetch-mode`
    - `sec-fetch-dest`
    - `sec-fetch-site`
    - `sec-fetch-user`
    - `referrer-policy`
    - `content-type`
    - `content-length`
    - `accept`
    - `accept-encoding`
    - `host`
    - `connection`
    - `transfer-encoding`
    - `upgrade`

1. `$removeheader` rules are only compatible with `$domain`, `$third-party`, `$strict-third-party`, `$strict-first-party`, `$app`, `$important`, `$match-case`, and [content-type modifiers](#content-type-modifiers) such as `$script` and `$stylesheet`. The rules which have any other modifiers are considered invalid and will be discarded.

:::

:::info Kompatibilitet

Regler med modifikatoren `$removeheader` understøttes af AdGuard til Windows/Mac/Android/Linux samt AdGuard Browser Extension til Chrome, Firefox og Edge.

:::

#### **`$removeparam`** {#removeparam-modifier}

:::note

`$queryprune` is an alias of `$removeparam`. Since `$queryprune` is deprecated, avoid using it and use `$removeparam` instead.

:::

Rules with `$removeparam` modifier are intended to strip query parameters from requests' URLs. Please note that such rules are only applied to `GET`, `HEAD`, `OPTIONS`, and sometimes `POST` requests.

**Syntaks**

**Basic syntax**

- `$removeparam=param` removes query parameter with the name `param` from URLs of any request, e.g. a request to `https://example.com/page?param=1&another=2` will be transformed into `https://example.com/page?another=2`.

**Regular expressions**

You can also use regular expressions to match query parameters and/or their values:

- `$removeparam=/regexp/[options]` — removes query parameters that matches the `regexp` regular expression from URLs of any request. Unlike basic syntax, it means *"remove query parameters normalized to a `name=value` string which match the `regexp` regular expression"*. `[options]` here is the list of regular expression options. At the moment, the only supported option is `i` which makes matching case-insensitive.

**Escape af specialtegn**

Special characters should be URL-encoded in a rule to correctly match the URL text.

For example, to remove `?$param=true`, you should use the `$removeparam=%24param` rule.

:::note

Spaces and commas should also be URL-encoded, otherwise the rule won't match the URL. However, `.`, `-`, `_`, and `~` should be used as they are, since they are not marked as reserved characters in URL encoding.

:::

Remember to escape special characters like `.` in the regular expressions. Use the `\` character to do this. For example, an escaped dot should look like this: `\.`.

:::note

Regexp-type rules apply to both the name and value of the parameter. To minimize errors, it is safer to start each regexp with `/^`, unless you are specifically targeting parameter values.

:::

**Remove all query parameters**

Specify naked `$removeparam` to remove all query parameters:

- `||example.org^$removeparam` — removes all query parameters from URLs matching `||example.org^`.

**Inversion**

Use `~` to apply inversion:

- `$removeparam=~param` — removes all query parameters with the name different from `param`.
- `$removeparam=~/regexp/` — removes all query parameters that do not match the `regexp` regular expression.

:::note

If `~` does not appear at the beginning of the rule, it is treated as a symbol in the text.

:::

**Negating `$removeparam`**

This sort of rules work pretty much the same way it works with [`$csp`](#csp-modifier) and [`$redirect`](#redirect-modifier) modifiers.

Use `@@` to negate `$removeparam`:

- `@@||example.org^$removeparam` negates all `$removeparam` rules for URLs that match `||example.org^`.
- `@@||example.org^$removeparam=param` negates the rule with `$removeparam=param` for any request matching `||example.org^`.
- `@@||example.org^$removeparam=/regexp/` negates the rule with `$removeparam=/regexp/` for any request matching `||example.org^`.

**Flere regler matchende én enkelt forespørgsel**

In the case when multiple `$removeparam` rules match a single request, each of them will be applied one by one.

**Eksempler**

```adblock
$removeparam=/^(utm_source|utm_medium|utm_term)=/
$removeparam=/^(utm_content|utm_campaign|utm_referrer)=/
@@||example.com^$removeparam
```

With these rules some [UTM parameters](https://en.wikipedia.org/wiki/UTM_parameters) will be stripped out from any request, except that requests to `example.com` will not be stripped at all, e.g. `https://google.com/page?utm_source=s&utm_referrer=fb.com&utm_content=img` will be transformed to `https://google.com/page`, but `https://example.com/page?utm_source=s&utm_referrer=fb.com&utm_content=img` will not be affected by the blocking rule.

- `$removeparam=utm_source` removes `utm_source` query parameter from all requests.

- `$removeparam=/utm_.*/` removes all `utm_* query` parameters from URL queries of any request, e.g. a request to `https://example.com/page?utm_source=test` will be transformed to `https://example.com/page`.

- `$removeparam=/^utm_source=campaign$/` removes `utm_source` query parameter with the value equal to `campaign`. It does not touch other `utm_source` parameters.

**Negating one `$removeparam` rule and replacing it with a different rule**

```adblock
$removeparam=/^(gclid|yclid|fbclid)=/
@@||example.com^$removeparam=/^(gclid|yclid|fbclid)=/
||example.com^$removeparam=/^(yclid|fbclid)=/
```

With these rules, Google, Yandex, and Facebook Click IDs will be removed from all requests. There is one exception: Google Click ID (gclid) will not be removed from requests to example.com.

**Negating `$removeparam` for all parameters**

```adblock
$removeparam=/^(utm_source|utm_medium|utm_term)=/
$removeparam=/^(utm_content|utm_campaign|utm_referrer)=/
@@||example.com^$removeparam
```

With these rules, specified UTM parameters will be removed from any request save for requests to `example.org`.

`$removeparam` rules can also be disabled by `$document` and `$urlblock` exception rules. But basic exception rules without modifiers do not do that. For example, `@@||example.com^` will not disable `$removeparam=p` for requests to **example.com**, but `@@||example.com^$urlblock` will. En `$removeparam`-regel med `$important`, der rangerer højere end undtagelsen, gælder stadig; en undtagelse, der også har `$important`, rangerer til gengæld højere end den, f.eks. `@@||example.com^$document,important`.

##### `$removeparam` modifier limitations {#removeparam-modifier-limitations}

:::caution Begrænsninger

[AdGuard for Chromium MV3][ext-mv3] has some limitations:

- Regular expressions, inversion (`$removeparam=~param`), and exception rules with `$removeparam`, such as `@@||example.com^$removeparam`, are not supported.
- Each `$removeparam` rule with a named parameter gets its own declarative rule with a param-aware `urlFilter` (e.g. `^utm_source=`). Chrome DNR applies a redirect only once per navigation, so without this, only the highest-priority rule would fire and the rest would be skipped. The param-aware `urlFilter` makes each rule fire only when its target parameter is present, forming a redirect chain — one parameter stripped per hop — until all are removed. Chrome allows up to 20 hops per navigation, which is enough for real-world tracking URLs. These hops are invisible to users. Eksempel:

    ```bash
    ||testcases.adguard.com$xmlhttprequest,removeparam=p1case1
    ||testcases.adguard.com$xmlhttprequest,removeparam=p2case1
    ||testcases.adguard.com$xmlhttprequest,removeparam=P3Case1
    $xmlhttprequest,removeparam=p1case2
    ```

    konverteres til

    ```bash
    [
    {
      "id": 1,
      "action": {
      "type": "redirect",
      "redirect": {
        "transform": {
        "queryTransform": {
          "removeParams": [
          "p1case1"
          ]
        }
        }
      }
      },
      "condition": {
      "urlFilter": "||testcases.adguard.com*^p1case1=",
      "resourceTypes": [
        "xmlhttprequest"
      ]
      }
    },
    {
      "id": 2,
      "action": {
      "type": "redirect",
      "redirect": {
        "transform": {
        "queryTransform": {
          "removeParams": [
          "p2case1"
          ]
        }
        }
      }
      },
      "condition": {
      "urlFilter": "||testcases.adguard.com*^p2case1=",
      "resourceTypes": [
        "xmlhttprequest"
      ]
      }
    },
    {
      "id": 3,
      "action": {
      "type": "redirect",
      "redirect": {
        "transform": {
        "queryTransform": {
          "removeParams": [
          "P3Case1"
          ]
        }
        }
      }
      },
      "condition": {
      "urlFilter": "||testcases.adguard.com*^P3Case1=",
      "resourceTypes": [
        "xmlhttprequest"
      ]
      }
    },
    {
      "id": 4,
      "action": {
      "type": "redirect",
      "redirect": {
        "transform": {
        "queryTransform": {
          "removeParams": [
          "p1case2"
          ]
        }
        }
      }
      },
      "condition": {
      "urlFilter": "^p1case2=",
      "resourceTypes": [
        "xmlhttprequest"
      ]
      }
    }
    ]
    ```

:::

:::caution Restriktioner

1. Rules with the `$removeparam` modifier can only be used [**in trusted filters**](#trusted-filters).
1. `$removeparam` rules are compatible with [basic modifiers](#basic-rules-basic-modifiers), [content-type modifiers](#content-type-modifiers), and with the `$important` and `$app` modifiers. Rules with any other modifiers are considered invalid and will be discarded.
1. Although `$domain` is classified as a basic modifier, it's not compatible with `$removeparam` rules in the Manifest V3 extension.
1. `$removeparam` rules without [content type modifiers](#content-type-modifiers) will only match requests where the content type is `document`.

:::

:::info Kompatibilitet

- Regler med modifikatoren `$removeparam` understøttes af AdGuard til Windows, Mac og Android med [CoreLibs][] fra v1.7 og AdGuard BrowserExtension fra v3.6.
- `$removeparam` syntax for regular expressions is supported AdGuard for Windows, AdGuard for Mac, and AdGuard for Android with [CoreLibs][] v1.8 or later, and AdGuard Browser Extension v4.0 or later.
- `POST` request types are supported only by AdGuard for Windows, Mac, and Android with [CoreLibs][] v1.10 or later, and AdGuard Browser Extension with [TSWebExtension][] v0.4.6 or later.

:::

#### **`$replace`** {#replace-modifier}

This modifier completely changes the rule behavior. If it is applied, the rule will not block the request. The response is going to be modified instead.

You will need some knowledge of regular expressions to use `$replace` modifier.

**Funktioner**

- `$replace` rules apply to any text response, but will not apply to binary (`media`, `image`, `object`, etc.).
- `$replace` rules do not apply if the size of the original response is more than 10 MB.
- `$replace` rules have a higher priority than other basic rules, **including** exception rules. So if a request matches two different rules, one of which has the `$replace` modifier, this rule will be applied.
- Document-level exception rules with `$content` or `$document` modifiers do disable `$replace` rules for requests matching them.
- Other document-level exception rules (`$generichide`, `$elemhide` or `$jsinject` modifiers) are applied alongside `$replace` rules. It means that you can modify the page content with a `$replace` rule and disable cosmetic rules there at the same time.

`$replace` value can be empty in the case of exception rules. See examples section for further information.

**Flere regler matchende én enkelt forespørgsel**

In case if multiple `$replace` rules match a single request, we will apply each of them. **The order is defined alphabetically.**

**Syntaks**

In general, `$replace` syntax is similar to replacement with regular expressions [in Perl](https://perldoc.perl.org/perlrequick.html#Search-and-replace).

```text
replace = "/" regexp "/" replacement "/" modifiers
```

- **`regexp`** — a regular expression.
- **`replacement`** — a string that will be used to replace the string corresponding to `regexp`.
- **`modifiers`** — a regular expression flags. For example, `i` — insensitive search, or `s` — single-line mode.

In the `$replace` value, two characters must be escaped: comma `,` and dollar sign `$`. Use backslash `\` for it. For example, an escaped comma looks like this: `\,`.

**Eksempler**

```adblock
||example.org^$replace=/(<VAST[\s\S]*?>)[\s\S]*<\/VAST>/\$1<\/VAST>/i
```

There are three parts in this rule:

- `regexp` — `(<VAST(.|\s)*?>)(.|\s)*<\/VAST>`;
- `replacement` — `\$1<\/VAST>` where `$` is escaped;
- `modifiers` — `i` for insensitive search.

You can see how this rule works here: https://regexr.com/3cesk

**Multiple `$replace` rules**

1. `||example.org^$replace=/X/Y/`
2. `||example.org^$replace=/Z/Y/`
3. `@@||example.org/page/*$replace=/Z/Y/`

- Both rule 1 and 2 will be applied to all requests sent to `example.org`.
- Rule 2 is disabled for requests matching `||example.org/page/`, **but rule 1 still works!**

**Disabling `$replace` rules**

- `@@||example.org^$replace` will disable all `$replace` rules matching `||example.org^`.
- `@@||example.org^$document` or `@@||example.org^$content` will disable all `$replace` rules **originated from** pages of `example.org` **including the page itself**.

:::caution Restriktioner

- Rules with the `$replace` modifier can only be used [**in trusted filters**](#trusted-filters).
- `$replace` rules do not apply if the size of the original response is more than 10 MB. For AdGuard Browser Extension, this limit applies starting from v5.2 or later.

:::

:::info Kompatibilitet

Rules with `$replace` modifier are supported by AdGuard for Windows, AdGuard for Mac, AdGuard for Android, and AdGuard Browser Extension for Firefox. Such rules do not work in extensions for other browsers because they are unable to modify content on the network level.

:::

#### **`$urltransform`** {#urltransform-modifier}

The `$urltransform` rules allow you to modify the request URL by applying a series of transformations.

**Funktioner**

- `$urltransform` rules normally only apply to the path and query parts of the URL, see below for one exception.
- `$urltransform` will not be applied if the original URL is blocked by other rules.
- `$urltransform` will be applied before `$removeparam` rules.

The `$urltransform` value can be empty for exception rules.

**Flere regler matchende én enkelt forespørgsel**

If multiple `$urltransform` rules match a single request, they are applied one-by-one in lexicographical order, each rule being applied to the result of the previous one.

**Syntaks**

`$urltransform` value is a series of one or more transformations separated by `|`. The first transformation is applied to the input URL. Each of the following transformations is applied to the output of the previous one. The output of a failed transformation (for example, if Base64 decoding failed or if substitution found no matches) is its input, unchanged. Formally:

```text
urltransform = transforms
transforms = transform | transform "|" transforms
transform = substitute | decode
substitute = "/" regexp "/" replacement "/" modifiers
decode = "b64" | "pct"
```

- **`substitute`** is similar to replacement with regular expressions [in Perl](https://perldoc.perl.org/perlrequick.html#Search-and-replace).
    - **`regexp`** — a regular expression.
    - **`replacement`** — a string that replaces whatever is matched by `regexp`. `$1`, `$2`, etc. in the replacement string are replaced with the contents of the corresponding capture group.
    - **`modifiers`** — regular expression flags, e.g., `i` for case-insensitive search.
- **`b64`** — decodes a [Base64-encoded](https://datatracker.ietf.org/doc/html/rfc4648) string, both the default and the URL-safe alphabets are supported.
- **`pct`** — decodes a [percent-encoded](https://datatracker.ietf.org/doc/html/rfc3986#section-2.1) string.

In the `$urltransform` value, two characters must be escaped: the comma `,` and the dollar sign `$`. Use the backslash character `\` for this. For example, an escaped comma looks like this: `\,`.

:::info Kompatibilitet

AdGuard products that use a [CoreLibs][] version older than 1.20 only support a single `substitute` transformation for the value of the `$urltransform` modifier.

:::

**Changing the origin**

:::info Kompatibilitet

This section only applies to AdGuard for Windows, AdGuard for Mac, AdGuard for Android, and AdGuard for Linux with [CoreLibs][] v1.17 or later, and to [AdGuard Browser Extension][ext-chr] v5.5 or later.

:::

As stated above, normally `$urltransform` rules are only allowed to change the path and query parts of the URL. However, if the value of the `$urltransform` modifier begins with the string `/^http`, then the full URL becomes the input for, and can be modified by, the rule. Such a rule will not be applied if the URL transformation can not be achieved via an HTTP redirect (for example, if the request's method is `POST`).

**Eksempler**

```adblock
||example.org^$urltransform=/(pref\/).*\/(suf)/\$1\$2/i
```

There are three parts in this rule:

- `regexp` — `(pref\/).*\/(suf)`;
- `replacement` — `\$1\$2` where `$` is escaped;
- `modifiers` — `i` for insensitive search.

**Multiple `$urltransform` rules**

1. `||example.org^$urltransform=/X/Y/`
2. `||example.org^$urltransform=/Z/Y/`
3. `@@||example.org/page/*$urltransform=/Z/Y/`

- Both rule 1 and 2 will be applied to all requests sent to `example.org`.
- Rule 2 is disabled for requests matching `||example.org/page/`, **but rule 1 still works!**

**Re-matching rules after transforming the URL**

After applying all matching `$urltransform` rules, the transformed request will be matched against all other rules:

E.g., with the following rules:

```adblock
||example.com^$urltransform=/firstpath/secondpath/
||example.com/secondpath^
```

the request to `https://example.com/firstpath` will be blocked.

**Disabling `$urltransform` rules**

- `@@||example.org^$urltransform` will disable all `$urltransform` rules matching `||example.org^`.
- `@@||example.org^$urltransform=/Z/Y/` will disable the rule with `$urltransform=/Z/Y/` for any request matching `||example.org^`.

`$urltransform` rules can also be disabled by `$document` and `$urlblock` exception rules. But basic exception rules without modifiers do not do that. For example, `@@||example.com^` will not disable `$urltransform=/X/Y/` for requests to **example.com**, but `@@||example.com^$urlblock` will.

**The rule example for cleaning affiliate links**

Many websites use tracking URLs to monitor clicks before redirecting to the actual destination. These URLs contain marketing parameters and analytics tokens that can be removed to improve privacy.

Below is an example of how to obtain the clean destination link to bypass tracking websites and go directly to the destination.

In our first example, the destination URL is percent-encoded:

 1. The initial URL (with click tracking): `https://www.aff.example.com/visit?url=https%3A%2F%2Fwww.somestore.com%2F&ref=ref-123`
 1. Webstedet, der skal besøges: `https://www.somestore.com/`

To clean the URL, extract the encoded destination from the `url` parameter and decode it with the `pct` transformation:

```adblock
/^https?:\/\/(?:[a-z0-9-]+\.)*?aff\.example\.com\/visit\?url=/$urltransform=/^https?:\/\/(?:[a-z0-9-]+\.)*?aff\.example\.com\/visit\?url=([^&]*).*/\$1/|pct
```

The first transformation extracts `https%3A%2F%2Fwww.somestore.com%2F`, and `pct` decodes it to `https://www.somestore.com/`.

If the full target URL with a tracking parameter is Base64-encoded, the same approach can be used with the `b64` transformation, followed by another substitution that removes the tracking parameter:

 1. Den oprindelige URL (med kliksporing): `https://www.aff.example.com/visit?url=aHR0cHM6Ly93d3cuc29tZXN0b3JlLmNvbS8/cmVmPXJlZi0xMjM=`
 1. Webstedet, der ønskes besøgt: `https://www.somestore.com/`

```adblock
/^https?:\/\/(?:[a-z0-9-]+\.)*?aff\.example\.com\/visit\?url=/$urltransform=/^https?:\/\/(?:[a-z0-9-]+\.)*?aff\.example\.com\/visit\?url=([^&]*).*/\$1/|b64|/[?&]ref=[^&]*//
```

The first transformation extracts `aHR0cHM6Ly93d3cuc29tZXN0b3JlLmNvbS8/cmVmPXJlZi0xMjM=`, and `b64` decodes it to `https://www.somestore.com/?ref=ref-123`. The final substitution removes the `ref` tracking parameter.

:::caution Changing the origin

Note that in both rules, the `$urltransform` value starts with `/^http`, so the full request URL is transformed. Without this prefix, only the path and query parts of the URL can be transformed.

:::

Tracking links will now be automatically cleaned up, allowing direct navigation to the destination website without tracking.

:::caution Restriktioner

Rules with the `$urltransform` modifier can only be used [**in trusted filters**](#trusted-filters).

`$urltransform` is only compatible with `$domain`, `$third-party`, `$important`, `$match-case`, `$badfilter`, `$to`, `$method`, `$popup`, `$denyallow`, and [content-type modifiers](#content-type-modifiers). Rules using any other modifiers are invalid and discarded.

`$urltransform` rules without [content-type modifiers](#content-type-modifiers) will only match requests where the content type is `document`.

:::

:::info Kompatibilitet

Rules with the `$urltransform` modifier are supported by AdGuard for Windows, AdGuard for Mac, AdGuard for Android, and AdGuard for Linux with [CoreLibs][] v1.15 or later.

`$urltransform` rules with [content-type modifiers](#content-type-modifiers) are supported starting from [CoreLibs][] v1.19 or later. In earlier versions, content-type modifiers were not allowed with `$urltransform`.

Rules with the `$urltransform` modifier and [content-type modifiers](#content-type-modifiers) are also supported by [AdGuard Browser Extension][ext-chr] v5.5 or later, and by [AdGuard for Chromium MV3][ext-mv3] v5.5 or later with [limitations](#urltransform-modifier-limitations).

:::

##### `$urltransform` modifier limitations {#urltransform-modifier-limitations}

:::caution Begrænsninger

In [AdGuard for Chromium MV3][ext-mv3], the `$urltransform` modifier has the following limitations:

1. **Ingen afkodningstrin** — pipeline-transformationer indeholdende trinnene `b64` (Base64-afkodning) eller `pct` (procentafkodning) understøttes ikke og kasseres derfor.
2. **Ingen global erstatning** — kun det **første match** erstattes. Flaget `/g` (globalt) ignoreres. Dette er normalt ikke et problem for fuld-URL-transformationer forankret med `^`, men sti-kun-mønstre, som er afhængige af at erstatte alle forekomster, vil kun erstatte den første.
3. **Enkelt omdirigering pr. forespørgsel** — når flere `$urltransform`-regler matcher den samme forespørgsel, træder kun den højestprioriterede i kraft. I CoreLibs anvendes alle matchende regler sekventielt.
:::

#### **`$reason`** {#reason-modifier}

The `$reason` modifier allows you to add a custom explanation message that will be displayed on the blocking page when a request is blocked by this rule. This modifier only works with the `$document` content-type modifier or `$all`.

**Character limitations and escaping requirements:**

- There is no maximum length limit for the reason text
- All characters are allowed in the reason text
- Special characters (such as quotes, commas, and backslashes) must be properly escaped using the backslash (`\`)

**Predefined localizable tokens:**

Instead of custom text, you can use predefined tokens that will be automatically localized:

- `malicious` — for malicious content
- `tracker` — for tracking content
- `disreputable` — for disreputable content

**Eksempler**

```adblock
||example.com^$document,reason="Tracker"
||example.com^$document,reason="Malicious site blocked by security filter"
||ads.example.com^$document,reason="This site contains tracking scripts"
||malware.example.com^$document,reason="Site blocked: \"Known malware distributor\""
||tracking.example.com^$document,reason=disreputable
||analytics.example.com^$document,reason=tracker
```

:::info Kompatibilitet

- Rules with the `$reason` modifier are supported by AdGuard for Windows, AdGuard for Mac, AdGuard for Android, and AdGuard for Linux with [CoreLibs][] v1.20 or later.
- Rules with the `$reason` modifier are supported by [AdGuard Browser Extension][ext-chr], [AdGuard for Chromium MV3][ext-mv3], and [AdGuard for Firefox][ext-ff] v5.7 or later.
- AdGuard for iOS and AdGuard Mini for Mac do not support this modifier: Safari cannot show a custom blocking page. SafariConverterLib will discard the modifier during conversion (see [SafariConverterLib#83](https://github.com/AdguardTeam/SafariConverterLib/issues/83)).
- AdGuard Mini for Android does not support these rules.

:::

#### **`noop`** {#noop-modifier}

`noop` modifier does nothing and can be used solely to increase rules' readability. It consists of a sequence of underscore characters (`_`) of arbitrary length and can appear in a rule as often as needed.

**Eksempler**

```adblock
||example.com$_,removeparam=/^ss\\$/,_,image
||example.com$replace=/bad/good/,___,~third-party
```

:::info Kompatibilitet

Rules with `noop` modifier are not supported by AdGuard Mini for Android.

:::

#### **`$empty` (deprecated)** {#empty-modifier}

:::caution Deprecation notice

This modifier is deprecated in favor of the [`$redirect` modifier](#redirect-modifier). Rules with `$empty` are still supported and being converted into `$redirect=nooptext` now but the support shall be removed in the future.

:::

Usually, blocked requests look like a server error to browser. If you use `$empty` modifier, AdGuard will emulate a blank response from the server with`200 OK` status.

**Eksempler**

- `||example.org^$empty` returns an empty response to all requests to `example.org` and all subdomains.

:::info Kompatibilitet

Rules with `$empty` modifier are not supported by AdGuard Mini for Android, AdGuard for iOS, and AdGuard Mini for Mac.

:::

#### **`$mp4` (deprecated)** {#mp4-modifier}

:::caution Deprecation notice

This modifier is deprecated in favor of the [`$redirect` modifier](#redirect-modifier). Rules with `$mp4` are still supported and being converted into `$redirect=noopmp4-1s,media` now but the support shall be removed in the future.

:::

As a response to blocked request AdGuard returns a short video placeholder.

**Eksempler**

- `||example.com/videos/$mp4` blocks all video downloads from `||example.com/videos/*` and changes the response to a video placeholder.

:::info Kompatibilitet

Rules with `$mp4` modifier are not supported by AdGuard Mini for Android, AdGuard for iOS, and AdGuard Mini for Mac.

:::

### Rule priorities {#rule-priorities}

Each rule has its own priority, which is necessary when several rules match the request and the filtering engine needs to select one of them. Priority is measured by a positive integer.

:::note Collisions

When two rules with the same priority match the same request, the filter engine implementation determines which one is chosen.

:::

:::info

The concept of rule priorities becomes increasingly important in light of Manifest V3, as the existing rules need to be converted to declarativeNetRequest rules.

:::

#### Priority calculation

To calculate priority, we've categorized modifiers into different groups. These groups are ranked based on their priority, from lowest to highest. A modifier that significantly narrows the scope of a rule adds more weight to its total priority. Conversely, if a rule applies to a broader range of requests, its priority decreases.

It's worth noting that there are cases where a single-parameter modifier has a higher priority than multi-parameter ones. For instance, in the case of `$domain=example.com|example.org`, a rule that includes two domains has a slightly broader effective area than a rule with one specified domain, therefore its priority is lower.

The base priority of any rule is 1. If the calculated priority is a floating-point number, it will be **rounded up** to the smallest integer greater than or equal to the calculated priority.

:::info Kompatibilitet

- The concept of priority has been introduced in [TSUrlFilter][] v2.1.0 and [CoreLibs][] v1.13. Before that AdGuard didn’t have any special priority computation algorithm and collisions handling could be different depending on AdGuard product and version.
- AdGuard for iOS, Safari, and AdGuard Mini for Android rely on the browsers implementation and they cannot follow the rules specified here.

:::

:::note

Modifier aliases (`1p`, `3p`, etc.) are not included in these categories, however, they are utilized within the engine to compute the rule priority.

:::

#### Basic modifiers, the presence of each adds 1 to the priority {#priority-category-1}

<!-- Please keep them sorted -->

- [`$app`](#app-modifier) with negated applications using `~`,
- [`$denyallow`](#denyallow-modifier),
- [`$domain`](#domain-modifier) with negated domains using `~`,
- [`$match-case`](#match-case-modifier),
- [`$method`](#method-modifier) with negated methods using `~`,
- [`$strict-first-party`](#strict-first-party-modifier),
- [`$strict-third-party`](#strict-third-party-modifier),
- [`$third-party`](#third-party-modifier),
- [`$to`](#to-modifier),
- restricted [content-types](#content-type-modifiers) with `~`.

When dealing with a negated domain, app, method, or content-type, we add **1 point** for the existence of the modifier itself, regardless of the quantity of negated domains or content-types. This is because the rule's scope is already infinitely broad. Put simply, by prohibiting multiple domains, content-types, methods or apps, the scope of the rule becomes only minimally smaller.

#### Defined content-type modifiers, defined methods, defined headers, $all, $popup, specific exceptions {#priority-category-2}

All valid content types:

<!-- Please keep them sorted -->

- [`$document`](#document-modifier),
- [`$font`](#font-modifier),
- [`$image`](#image-modifier),
- [`$media`](#media-modifier),
- [`$object`](#object-modifier),
- [`$other`](#other-modifier),
- [`$ping`](#ping-modifier),
- [`$script`](#script-modifier),
- [`$stylesheet`](#stylesheet-modifier),
- [`$subdocument`](#subdocument-modifier),
- [`$websocket`](#websocket-modifier),
- [`$xmlhttprequest`](#xmlhttprequest-modifier);

This also includes rules that implicitly add all content types:

- [`$all`](#all-modifier);

Or rules that implicitly add the modifier `$document`:

- [`$popup`](#popup-modifier);

Or some specific exceptions that implicitly add `$document,subdocument`:

<!-- Please keep them sorted -->

- [`$content`](#content-modifier),
- [`$elemhide`](#elemhide-modifier),
- [`$extension`](#extension-modifier),
- [`$genericblock`](#genericblock-modifier),
- [`$generichide`](#generichide-modifier),
- [`$jsinject`](#jsinject-modifier),
- [`$specifichide`](#specifichide-modifier),
- [`$urlblock`](#urlblock-modifier);

Or allowed methods via [`$method`](#method-modifier).

Or rules with [`$header`](#header-modifier).

The presence of any content-type modifiers adds `(50 + 50 / N)`, where `N` is the number of modifiers present, for example: `||example.com^$image,script` will add `50 + 50 / 2 = 50 + 25 = 75` to the total weight of the rule.

The `$all` also belongs to this category, because it implicitly adds all content-type modifiers, e.g., `$document,subdocument,image,script,media,<etc>` + `$popup`.

The `$popup` also belongs to this category, because it implicitly adds the modifier `$document`. Similarly, specific exceptions add `$document,subdocument`.

If there is a `$method` modifier in the rule with allowed methods it adds `(50 + 50 / N)`, where `N` is the number of methods allowed, for example: `||example.com^$method=GET|POST|PUT` will add `50 + 50 / 3 = 50 + 16.6 = 67` to the total weight of the rule.

If there is a `$header` modifier in the rule, it adds `50`.

#### `$domain` or `$app` with allowed domains or applications {#priority-category-3}

Specified domains through `$domain` or specified applications through `$app` add `100 + 100 / N`, where `N` is the number of modifier values for example: `||example.com^$domain=example.com|example.org|example.net` will add `100 + 100 / 3 = 134.3 = 135` or `||example.com^$app=org.example.app1|org.example.app2` will add `100 + 100 / 2 = 151` or `||example.com^$domain=example.com,app=org.example.app1|org.example.app2` will add `100 + 100/1` ($domain part) and `100 + 100/2` ($app part), totaling `350`.

Modifier values that are regexps or tld will be interpreted as normal entries of the form `example.com` and counted one by one, for example: `||example.com^$domain=example.*` will add `100 + 100 / 1 = 200` or `||example.com^$domain=example.*|adguard.*` will add `100 + 100 / 2 = 150`.

#### `$redirect` rules {#priority-category-6}

<!-- Please keep them sorted -->

- [`$redirect`](#redirect-modifier),
- [`$redirect-rule`](#redirect-rule-modifier).

Each of which adds `10^3` to rule priority.

#### Specific exceptions {#priority-category-4}

<!-- Please keep them sorted -->

- [`$content`](#content-modifier),
- [`$elemhide`](#elemhide-modifier),
- [`$extension`](#extension-modifier),
- [`$genericblock`](#genericblock-modifier),
- [`$generichide`](#generichide-modifier),
- [`$jsinject`](#jsinject-modifier),
- [`$specifichide`](#specifichide-modifier),
- [`$urlblock`](#urlblock-modifier);

Each of which adds `10^4` to the priority.

As well as exception with [`$document modifier`](#document-modifier): because it's an alias for `$elemhide,content,jsinject,urlblock,extension`. It will add `10^4` for each modifier from [the top list](#priority-category-4), `10^4 * 5` in total.

In addition, each of these exceptions implicitly adds the two allowed content-type modifiers `$document,subdocument`.

#### Allowlist rules {#priority-category-5}

Modifier `@@` adds `10^5` to rule priority.

#### `$important` rules {#priority-category-7}

Modifier [`$important`](#important-modifier) adds `10^6` to rule priority.

#### Rules for which there is no priority weight {#priority-category-extra}

[Other modifiers](#advanced-capabilities), which are supposed to perform additional post- or pre-processing of requests, do not add anything to the rule priority.

:::note

The [`$replace`](#replace-modifier) modifier takes precedence over all blocking rules of categories 1–3, as well as exception rules from categories 3–5, **except** [`$content`](#content-modifier), because an exception with the `$content` modifier overrides all `$replace` rules.

:::

#### Eksempler

1. `||example.com^`

    Weight of the rule without modifiers: `1`.

1. `||example.com^$match-case`

    Rule weight: base weight + weight of the modifier from [category 1](#priority-category-1): `1 + 1 = 2`.

1. `||example.org^$removeparam=p`

    Rule weight: base weight + 0, since $removeparam [is not involved](#priority-category-extra) in the priority calculation: `1 + 0 = 1`.

1. `||example.org^$document,redirect=nooptext`

    Rule weight: base weight + allowed content type, [category 3](#priority-category-3) + $redirect from [category 6](#priority-category-6): `1 + (100 + 100 / 1) + 1000 = 1201`.

1. `@@||example.org^$removeparam=p,document`

    Rule weight: base weight + allowlist rule, [category 5](#priority-category-5) + 0 because $removeparam [is not involved](#priority-category-extra) in the priority calculation + allowed content type, [category 2](#priority-category-2): `1 + 10000 + 0 + (50 + 50 / 1) = 10101`.

1. `@@||example.com/ad/*$domain=example.org|example.net,important`

    Rule weight: base weight + allowlist rule, [category 5](#priority-category-5) + important rule, [category 7](#priority-category-7) + allowed domains, [category 3](#priority-category-3): `1 + 10000 + 1000000 + (100 + 100 / 2) = 1010152`.

1. `@@||example.org^$document` without additional modifiers is an alias for `@@||example.com^$elemhide,content,jsinject,urlblock,extension`

    Rule weight: base weight + specific exceptions, [category 4](#priority-category-4) + two allowed content types (document and subdocument), [category 2](#priority-category-2): `1 + 10000 * 4 + (50 + 50 / 2) = 40076`.

1. `*$script,domain=a.com,denyallow=x.com|y.com`

    Rule weight: base weight + allowed content type, [category 2](#priority-category-2) + allowed domain, [category 3](#priority-category-3) + denyallow, [category 1](#priority-category-1): `1 + (50 + 50/1) + (100 + 100 / 1) + 1 = 303`.

1. `||example.com^$all` — alias to `||example.com^$document,subdocument,image,script,media,etc. + $popup`

    Rule weight: base weight + popup ([category 1](#priority-category-1)) + allowed content types ([category 2](#priority-category-2)): `1 + 1 + (50 + 50/12) = 55`.

## Non-basic rules {#non-basic-rules}

However, basic rules may not be enough to block ads. Sometimes you need to hide an element or change part of the HTML code of a web page without breaking anything. The rules described in this section are created specifically for this purpose.

| Categories \ Products                     | [CoreLibs-apps][cl-apps] | [AdGuard til Chromium][ext-chr] | [AdGuard til Chrome MV3][ext-mv3] | [AdGuard til Firefox][ext-ff] | [AdGuard til iOS][ios-app] | [AdGuard Mini til Mac][mini-mac] | [AdGuard Mini til Android][mini-android] |
| ------------------------------------------ |:------------------------:|:-------------------------------:|:---------------------------------:|:-----------------------------:|:--------------------------:|:--------------------------------:|:----------------------------------------:|
| [Element hiding](#cosmetic-elemhide-rules) |            ✅             |                ✅                |                 ✅                 |               ✅               |             ✅              |                ✅                 |                    ✅                     |
| [CSS rules](#cosmetic-css-rules)           |            ✅             |                ✅                |                 ✅                 |               ✅               |             ✅              |                ✅                 |                    ❌                     |
| [Extended CSS](#extended-css-selectors)    |            ✅             |                ✅                |                 ✅                 |               ✅               |             ✅              |                ✅                 |                    ❌                     |
| [HTML filtering](#html-filtering-rules)    |            ✅             |                ❌                |                 ❌                 |               ✅               |             ❌              |                ❌                 |                    ❌                     |
| [JavaScript](#javascript-rules)            |            ✅             |                ✅                |                 ✅                 |               ✅               |             ✅              |                ✅                 |                    ❌                     |
| [Scriptlets](#scriptlets)                  |            ✅             |                ✅                |                 ✅                 |               ✅               |             ✅              |                ✅                 |                    ❌                     |

:::note

- ✅ — fuldt understøttet
- ❌ — uunderstøttet

:::

## Kosmetiske regler {#cosmetic-rules}

:::info

Work with non-basic rules requires the basic knowledge of HTML and CSS. So, if you want to learn how to make such rules, we recommend to get acquainted with [this documentation](https://developer.mozilla.org/en-US/docs/Web/Guide/CSS/Getting_started/What_is_CSS).

:::

### Element hiding rules {#cosmetic-elemhide-rules}

Element hiding rules are used to hide the elements of web pages. It is similar to applying `{ display: none; }` style to selected element.

Element hiding rules may operate differently [depending on the platform](#cosmetic-rules-priority).

#### Syntaks

```text
   rule = [domains] "##" selector
domains = [domain0, domain1[, ...[, domainN]]]
```

- **`selector`** — [CSS selector](https://developer.mozilla.org/en-US/docs/Web/Guide/CSS/Getting_Started/Selectors), defines the elements to be hidden.
- **`domains`** — domain restriction for the rule.

If you want to limit the rule application area to certain domains, just enter them separated with commas. For example: `example.org,example.com##selector`.

This rule will be also applied to all subdomains of `example.org` and `example.com`.

Ønskes reglen ikke anvendt på visse domæner, start domænenavnet med tegnet `~`. For example: `~example.org##selector`.

You can use both approaches in a single rule. For example, `example.org,~subdomain.example.org##domain` will work for `example.org` and all subdomains, **except `subdomain.example.org`**.

:::note

Element hiding rules are not dependent on each other. If there is a rule `example.org##selector` in the filter and you add `~example.org##selector` both rules will be applied independently.

:::

**Eksempler**

- `example.com##div.textad` — hides a `div` with the class `textad` at `example.com` and all subdomains.
- `example.com,example.org###adblock` — hides an element with attribute `id` equals `adblock` at `example.com`, `example.org` and all subdomains.
- `~example.com##.textad` — hides an element with the class `textad` at all domains, except `example.com` and its subdomains.

**Begrænsninger**

Safari does not support both allowed and disallowed domains. So the rules like `example.org,~foo.example.org##.textad` are invalid in AdGuard Mini for Mac.

**Undtagelser**

Exceptions can disable some rules on particular domains. They are very similar to usual exception rules, but instead of `##` you have to use `#@#`.

For example, there is a rule in filter:

```adblock
##.textad
```

If you want to disable it for `example.com`, you can create an exception rule:

```adblock
example.com#@#.textad
```

Sometimes, it may be necessary to disable all restriction rules. For example, to conduct tests. To do this, use the exclusion rule without specifying a domain. It will completely disable matching CSS elemhide rule on ALL domains:

```adblock
#@#.textad
```

The same can be achieved by adding this rule:

```adblock
*#@#.textad
```

We recommend to use this kind of exceptions only if it is not possible to change the hiding rule itself. In other cases it is better to change the original rule, using domain restrictions.

### CSS rules {#cosmetic-css-rules}

Sometimes, simple hiding of an element is not enough to deal with advertising. For example, blocking an advertising element can just break the page layout. In this case AdGuard can use rules that are much more flexible than hiding rules. With these rules you can basically add any CSS styles to the page.

**Syntaks**

```text
   rule = [domains] "#$#" selector "{" style "}"
domains = [domain0, domain1[, ...[, domainN]]]
```

- **`selector`** — [CSS selector](https://developer.mozilla.org/en-US/docs/Web/Guide/CSS/Getting_Started/Selectors), that defines the elements we want to apply the style to.
- **`domains`** — domain restriction for the rule. Same principles as in [element hiding rules](#cosmetic-elemhide-rules).
- **`style`** — CSS style, that we want to apply to selected elements.

**Eksempler**

```adblock
example.com#$#body { background-color: #333!important; }
```

This rule will apply a style `background-color: #333!important;` to the `body` element at `example.com` and all subdomains.

**Undtagelser**

Just like with element hiding, there is a type of rules that disable the selected CSS style rule for particular domains. Exception rule syntax is almost the same, you just have to change `#$#` to `#@$#`.

For example, there is a rule in filter:

```adblock
#$#.textad { visibility: hidden; }
```

If you want to disable it for `example.com`, you can create an exception rule:

```adblock
example.com#@$#.textad { visibility: hidden; }
```

We recommend to use this kind of exceptions only if it is not possible to change the CSS rule itself. In other cases it is better to change the original rule, using domain restrictions.

:::caution Restriktioner

Styles that lead to loading any resource are forbidden. Basically, it means that you cannot use any `<url>` type of value in the style.

:::

:::info Kompatibilitet

CSS rules are not supported by AdGuard Mini for Android.

CSS rules may operate differently [depending on the platform](#cosmetic-rules-priority).

:::

:::info Adblock Plus compatibility

In AdGuard products that use **CoreLibs version 1.18 or later**, you can also use element hiding rules to inject a `remove: true` declaration:

```adblock
example.org##body { remove: true; }
```

This usage is discouraged in favor of using [CSS rules](#cosmetic-css-rules) and is only supported for compatibility with filter lists written for Adblock Plus.

Element hiding exceptions (`#@#`) are matched by the selector part only, ignoring the declarations block part. For example, the above rule can be disabled by any of the following exception rules:

```adblock
example.org#@#body
example.org#@#body { remove: true; }
example.org#@#body{remove:true;}
```

:::

### Extended CSS selectors {#extended-css-selectors}

- [Begrænsninger](#extended-css-limitations)
- [Pseudo-class `:has()`](#extended-css-has)
- [Pseudo-class `:contains()`](#extended-css-contains)
- [Pseudo-class `:matches-css()`](#extended-css-matches-css)
- [Pseudo-class `:matches-attr()`](#extended-css-matches-attr)
- [Pseudo-class `:matches-property()`](#extended-css-property)
- [Pseudo-class `:xpath()`](#extended-css-xpath)
- [Pseudo-class `:nth-ancestor()`](#extended-css-nth-ancestor)
- [Pseudo-class `:upward()`](#extended-css-upward)
- [Pseudo-class `:remove()` and pseudo-property `remove`](#remove-pseudos)
- [Pseudo-class `:remove-attr()`](#extended-css-remove-attr)
- [Pseudo-class `:remove-class()`](#extended-css-remove-class)
- [Pseudo-class `:is()`](#extended-css-is)
- [Pseudo-class `:not()`](#extended-css-not)
- [Pseudo-class `:empty-trimmed`](#extended-css-empty-trimmed)
- [Pseudo-class `:if-not()` (removed)](#extended-css-if-not)

CSS 3.0 is not always enough to block ads. To solve this problem AdGuard extends CSS capabilities by adding support for the new pseudo-elements. We have developed a separate [open-source library](https://github.com/AdguardTeam/ExtendedCss) for non-standard element selecting and applying CSS styles with extended properties.

The idea of extended capabilities is an opportunity to match DOM elements with selectors based on their own representation (style, text content, etc.) or relations with other elements. There is also an opportunity to apply styles with non-standard CSS properties.

**Application area**

Extended selectors can be used in any cosmetic rule, whether they are [element hiding rules](#cosmetic-elemhide-rules) or [CSS rules](#cosmetic-css-rules).

:::info Kompatibilitet

Rules with extended CSS selectors are not supported by AdGuard Mini for Android.

:::

**Syntaks**

Regardless of the CSS pseudo-classes you are using in the rule, you can use special markers to force applying these rules by ExtendedCss. It is recommended to use these markers for all extended CSS cosmetic rules so that it was easier to find them.

The syntax for extended CSS rules:

- `#?#` — for element hiding, `#@?#` — for exceptions
- `#$?#` — for CSS rules, `#@$?#` — for exceptions

We **strongly recommend** using these markers any time when you use an extended CSS selector.

**Eksempler**

- `example.org#?#div:has(> a[target="_blank"][rel="nofollow"])` — this rule blocks all `div` elements containing a child node that has a link with the attributes `[target="_blank"][rel="nofollow"]`. The rule applies only to `example.org` and its subdomains.
- `example.com#$?#h3:contains(cookies) { display: none!important; }` — this rule sets the style `display: none!important` to all `h3` elements that contain the word `cookies`. The rule applies only to `example.com` and all its subdomains.
- `example.net#?#.banner:matches-css(width: 360px)` — this rule blocks all `.banner` elements with the style property `width: 360px`. The rule applies only to `example.net` and its subdomains.
- `example.net#@?#.banner:matches-css(width: 360px)` — this rule will disable the previous rule.

You can apply standard CSS selectors using the ExtendedCss library by using the rule marker `#?#`, e.g. `#?#div.banner`.

Learn more about [how to debug extended selectors](#selectors-debugging-mode).

:::note

Some pseudo-classes do not require selector before it. Still adding the [universal selector](https://www.w3.org/TR/selectors-4/#the-universal-selector) `*` makes an extended selector easier to read, even though it has no effect on the matching behavior. So selector `#block :has(> .inner)` works exactly like `#block *:has(> .inner)`, but the second one is more obvious.

Pseudo-class names are case-insensitive, e.g. `:HAS()` works as `:has()`. Still the lower-case names are used commonly.

:::

#### ExtendedCss Limitations {#extended-css-limitations}

1. CSS [comments](https://developer.mozilla.org/en-US/docs/Web/CSS/Comments) and [at-rules](https://developer.mozilla.org/en-US/docs/Web/CSS/At-rule) are not supported.

2. Specific pseudo-class may have its own limitations: [`:has()`](#extended-css-has-limitations), [`:xpath()`](#extended-css-xpath-limitations), [`:nth-ancestor()`](#extended-css-nth-ancestor-limitations), [`:upward()`](#extended-css-upward-limitations), [`:is()`](#extended-css-is-limitations), [`:not()`](#extended-css-not-limitations), [`:remove()`](#extended-css-remove-limitations), [`:remove-attr()`](#extended-css-remove-attr-limitations), and [`:remove-class()`](#extended-css-remove-class-limitations).

#### Pseudo-class `:has()` {#extended-css-has}

:::note

Rules with the `:has()` pseudo-class must use the [native implementation of `:has()`][native-has] if they use the `##` rule marker and if it is possible, i.e., there are no other extended CSS selectors inside. If it is not supported by the product (or by the browser in case of AdGuard Browser Extension), ExtendedCss implementation will be used automatically as a fallback, even for rules with the `##` marker.

AdGuard products support the native implementation of `:has()`:

- AdGuard for Windows, AdGuard for Mac, AdGuard for Android, and AdGuard for Linux **support** it with [CoreLibs][] v1.12 or later.
- AdGuard for iOS and AdGuard Mini for Mac **support** it with [SafariConverterLib](#safari-converter-lib) v2.0.39 or later and [Safari browser v16.4][safari-16.4] or later. Safari supports native `:has()` since 15.4, but content blockers apply `:has()` rules only since 16.4 ([WebKit bug 250609][webkit-250609]).
- AdGuard Browser Extension **supports** it in v5.3 or later:
    - **Manifest V3** (Chromium-based): always uses native `:has()` by default.
    - **Manifest V2**: Detects native `:has()` support using `CSS.supports()` and falls back to ExtendedCss if the browser doesn’t support it natively.
- AdGuard Mini for Android passes native `:has()` to the browser. They work only if the engine supports `:has()`: Samsung Internet 20+ and Yandex Browser 23+. Content Blocker does not support ExtendedCss, so it cannot fall back.

To force the ExtendedCss implementation of `:has()` to be used (regardless of native support), use the `#?#` or `#$?#` rule markers explicitly, e.g., `example.com#?#p:has(> a)` or `example.com#$?#div:has(> span) { display: none !important; }`.

And since the `:has()` pseudo-class cannot be nested within another `:has()` in native implementation, e.g. `div:has(p:has(a))`, such rules are always treated as extended CSS in products that support ExtendedCss. AdGuard Mini for Android drops them.

:::

**Compatibility with other pseudo-classes**

Synonyms `:-abp-has()` is supported by ExtendedCss for better compatibility.

:::danger – Meddelelse om fjernelse

`:if()` is no longer supported as a synonym for `:has()`.

:::

**Syntaks**

```text
[target]:has(selector)
```

- `target` — optional, standard or extended CSS selector, can be skipped for checking *any* element
- `selector` — required, standard or extended CSS selector

The pseudo-class `:has()` selects the `target` elements that fit to the `selector`. Also the `selector` can start with a combinator.

A selector list can be set in `selector` as well. In this case **all** selectors in the list are being matched for now. In the future it will be fixed for [`<forgiving-relative-selector-list>`](https://www.w3.org/TR/selectors-4/#typedef-forgiving-relative-selector-list) as argument.

##### `:has()` limitations {#extended-css-has-limitations}

Usage of the `:has()` pseudo-class is [restricted for some cases (2, 3)](https://bugs.chromium.org/p/chromium/issues/detail?id=669058#c54):

- disallow `:has()` inside the pseudos accepting only compound selectors;
- disallow `:has()` after regular pseudo-elements.

Native `:has()` pseudo-class does not allow `:has()`, `:is()`, `:where()` inside `:has()` argument to avoid increasing the `:has()` invalidation complexity ([case 1](https://bugs.chromium.org/p/chromium/issues/detail?id=669058#c54)). But ExtendedCss did not have such limitation earlier and filter lists already contain such rules, so we have not added this limitation to ExtendedCss and allow to use `:has()` inside `:has()` as it was possible before. To use it, just force ExtendedCss usage by setting `#?#`/`#$?#` rule marker.

Native implementation does not allow any usage of `:scope` inside the `:has()` argument ([[1]](https://github.com/w3c/csswg-drafts/issues/7211), [[2]](https://github.com/w3c/csswg-drafts/issues/6399)). Still, there are some such rules in filter lists: `div:has(:scope a)` which we continue to support by simply converting them to `div:has(> a)`, as it used to be done previously.

**Eksempler**

`div:has(.banner)` selects all `div` elements which **include** an element with the `banner` class:

```html
<!-- HTML code -->
<div>Not selected</div>
<div>Selected
  <span class="banner">inner element</span>
</div>
```

`div:has(> .banner)` selects all `div` elements which **include** an `banner` class element as a *direct child* of `div`:

```html
<!-- HTML code -->
<div>Not selected</div>
<div>Selected
  <p class="banner">child element</p>
</div>
```

`div:has(+ .banner)` selects all `div` elements **preceding** `banner` class element which *immediately follows* the `div` and both are children of the same parent:

```html
<!-- HTML code -->
<div>Not selected</div>
<div>Selected</div>
<p class="banner">adjacent sibling</p>
<span>Not selected</span>
```

`div:has(~ .banner)` selects all `div` elements **preceding** `banner` class element which *follows* the `div` but *not necessarily immediately* and both are children of the same parent:

```html
<!-- HTML code -->
<div>Not selected</div>
<div>Selected</div>
<span>Not selected</span>
<p class="banner">general sibling</p>
```

`div:has(span, .banner)` selects all `div` elements which **include both** `span` element and `banner` class element:

```html
<!-- HTML code -->
<div>Not selected</div>
<div>Selected
  <span>child span</span>
  <p class="banner">child .banner</p>
</div>
```

:::danger Old syntax

[Backward compatible syntax for `:has()`](https://github.com/AdguardTeam/ExtendedCss#old-syntax-has) is supported but **not recommended**.

:::

#### Pseudo-class `:contains()` {#extended-css-contains}

The `:contains()` pseudo-class principle is very simple: it allows to select the elements that contain specified text or which content matches a specified regular expression. Regexp flags are supported.

:::note

The `:contains()` pseudo-class uses the `textContent` element property for matching, not the `innerHTML`.

:::

**Compatibility with other pseudo-classes**

Synonyms `:-abp-contains()` and `:has-text()` are supported for better compatibility.

**Syntaks**

```text
[target]:contains(match)
```

- `target` — optional, standard or extended CSS selector, can be skipped for checking *any* element
- `match` — required, string or regular expression for matching element `textContent`. Regular expression flags are supported.

**Eksempler**

For such DOM:

```html
<!-- HTML code -->
<div>Not selected</div>
<div id="match">Selected as IT contains "banner"</div>
<div>Not selected <div class="banner"></div></div>
```

the element `div#match` can be selected by any of these extended selectors:

```adblock
! plain text
div:contains(banner)

! regular expression
div:contains(/as .*banner/)

! regular expression with flags
div:contains(/it .*banner/gi)
```

:::note

Only the `div` with `id=match` is selected because the next element does not contain any text, and `banner` is a part of code, not a text.

:::

:::danger Old syntax

[Backward compatible syntax for `:contains()`](https://github.com/AdguardTeam/ExtendedCss#old-syntax-contains) is supported but **not recommended**.

:::

#### Pseudo-class `:matches-css()` {#extended-css-matches-css}

The `:matches-css()` pseudo-class allows to match the element by its current style properties. The work of the pseudo-class is based on using the [`Window.getComputedStyle()`](https://developer.mozilla.org/en-US/docs/Web/API/Window/getComputedStyle) method.

**Syntaks**

```text
[target]:matches-css([pseudo-element, ] property: pattern)
```

- `target` — optional, standard or extended CSS selector, can be skipped for checking *any* element
- `pseudo-element` — optional, valid standard pseudo-element, e.g. `before`, `after`, `first-line`, etc.
- `property` — required, a name of CSS property to check the element for
- `pattern` — required, a value pattern that is using the same simple wildcard matching as in the basic URL filtering rules or a regular expression. For this type of matching, AdGuard always does matching in a case-insensitive manner. In the case of a regular expression, the pattern looks like `/regexp/`.

**Special characters escaping and unescaping**

For **non-regexp** patterns `(`,`)`,`[`,`]` must be **unescaped**, e.g. `:matches-css(background-image:url(data:*))`.

For **regexp** patterns `\` should be **escaped**, e.g. `:matches-css(background-image: /^url\\("data:image\\/gif;base64.+/)`.

**Eksempler**

For such DOM:

```html
<!-- HTML code -->
<style type="text/css">
    #matched::before {
        content: "Block me"
    }
</style>
<div id="matched"></div>
<div id="not-matched"></div>
```

the `div` elements with pseudo-element `::before` and with specified `content` property can be selected by any of these extended selectors:

```adblock
! string pattern
div:matches-css(before, content: block me)

! string pattern with wildcard
div:matches-css(before, content: block*)

! regular expression pattern
div:matches-css(before, content: /block me/)
```

:::caution Restriktioner

Regexp patterns **do not support** flags.

:::

:::info Kompatibilitet

Obsolete pseudo-classes `:matches-css-before()` and `:matches-css-after()` are no longer recommended but still are supported for better compatibility.

:::

:::danger Old syntax

[Backward compatible syntax for `:matches-css()`](https://github.com/AdguardTeam/ExtendedCss#old-syntax-matches-css) is supported but **not recommended**.

:::

#### Pseudo-class `:matches-attr()` {#extended-css-matches-attr}

The `:matches-attr()` pseudo-class allows selecting an element by its attributes, especially if they are randomized.

**Syntaks**

```text
[target]:matches-attr("name"[="value"])
```

- `target` — optional, standard or extended CSS selector, can be skipped for checking *any* element
- `name` — required, simple string *or* string with wildcard *or* regular expression for attribute name matching
- `value` — optional, simple string *or* string with wildcard *or* regular expression for attribute value matching

**Escape af specialtegn**

For **regexp** patterns `"` and `\` should be **escaped**, e.g. `div:matches-attr(class=/[\\w]{5}/)`.

**Eksempler**

`div:matches-attr("ad-link")` selects the element `div#target1`:

```html
<!-- HTML code -->
<div id="target1" ad-link="1random23-banner_240x400"></div>
```

`div:matches-attr("data-*"="adBanner")` selects the element `div#target2`:

```html
<!-- HTML code -->
<div id="target2" data-1random23="adBanner"></div>
```

`div:matches-attr(*unit*=/^click$/)` selects the element `div#target3`:

```html
<!-- HTML code -->
<div id="target3" random123-unit094="click"></div>
```

`*:matches-attr("/.{5,}delay$/"="/^[0-9]*$/")` selects the element `#target4`:

```html
<!-- HTML code -->
<div>
  <inner-random23 id="target4" nt4f5be90delay="1000"></inner-random23>
</div>
```

:::caution Restriktioner

Regexp patterns **do not support** flags.

:::

#### Pseudo-class `:matches-property()` {#extended-css-property}

The `:matches-property()` pseudo-class allows selecting an element by matching its properties.

**Syntaks**

```text
[target]:matches-property("name"[="value"])
```

- `target` — optional, standard or extended CSS selector, can be skipped for checking *any* element
- `name` — required, simple string *or* string with wildcard *or* regular expression for element property name matching
- `value` — optional, simple string *or* string with wildcard *or* regular expression for element property value matching

**Escape af specialtegn**

For **regexp** patterns `"` and `\` must be escaped, e.g. `div:matches-property(prop=/[\\w]{4}/)`.

:::note

Regexp patterns are supported in `name` for any property in chain, e.g. `prop./^unit[\\d]{4}$/.type`.

:::

**Eksempler**

An element with such properties:

```javascript
divProperties = {
  id: 1,
  check: {
    track: true,
    unit_2random1: true,
  },
  memoizedProps: {
    key: null,
    tag: 12,
    _owner: {
      effectTag: 1,
      src: 'ad.com',
    },
  },
};
```

can be selected by any of these extended selectors:

```adblock
div:matches-property(check.track)

div:matches-property("check./^unit_.{4,8}$/")

div:matches-property("check.unit_*"=true)

div:matches-property(memoizedProps.key="null")

div:matches-property(memoizedProps._owner.src=/ad/)
```

:::tip For filter maintainers

To check properties of a specific element, do the following:

1. Inspect the page element or select it in `Elements` tab of browser DevTools
1. Run `console.dir($0)` in `Console` tab

:::

:::caution Restriktioner

Regexp patterns **do not support** flags.

:::

#### Pseudo-class `:xpath()` {#extended-css-xpath}

The `:xpath()` pseudo-class allows selecting an element by evaluating an XPath expression.

**Syntaks**

```text
[target]:xpath(expression)
```

- `target`- optional, standard or extended CSS selector
- `expression` — required, valid XPath expression

##### `:xpath()` limitations {#extended-css-xpath-limitations}

`target` can be omitted so it is optional. For any other pseudo-class that would mean "apply to *all* DOM nodes", but in case of `:xpath()` it just means "apply to the *whole* document", and such applying slows elements selecting significantly. That's why rules like `#?#:xpath(expression)` are limited to looking inside the `body` tag. For example, rule `#?#:xpath(//div[@data-st-area=\'Advert\'])` is parsed as `#?#body:xpath(//div[@data-st-area=\'Advert\'])`.

Extended selectors with defined `target` as *any* selector — `*:xpath(expression)` — can still be used but it is not recommended, so `target` should be specified instead.

Works properly only at the end of selector, except for [pseudo-class :remove()](#remove-pseudos).

**Eksempler**

`:xpath(//*[@class="banner"])` selects the element `div#target1`:

```html
<!-- HTML code -->
<div id="target1" class="banner"></div>
```

`:xpath(//*[@class="inner"]/..)` selects the element `div#target2`:

```html
<!-- HTML code -->
<div id="target2">
  <div class="inner"></div>
</div>
```

#### Pseudo-class `:nth-ancestor()` {#extended-css-nth-ancestor}

The `:nth-ancestor()` pseudo-class allows to lookup the *nth* ancestor relative to the previously selected element.

```text
subject:nth-ancestor(n)
```

- `subject` — required, standard or extended CSS selector
- `n` — obligatorisk, nummer >= 1 og < 256, afstand til den nødvendige overordnede fra elementet valgt af `subject`

**Syntaks**

```text
subject:nth-ancestor(n)
```

- `subject` — required, standard or extended CSS selector
- `n` — obligatorisk, nummer >= 1 og < 256, afstand til den nødvendige overordnede fra elementet valgt af `subject`

##### `:nth-ancestor()` limitations {#extended-css-nth-ancestor-limitations}

The `:nth-ancestor()` pseudo-class is not supported inside the argument of the [`:not()` pseudo-class](#extended-css-not).

**Eksempler**

For such DOM:

```html
<!-- HTML code -->
<div id="target1">
  <div class="child"></div>

  <div id="target2">
    <div>
      <div>
        <div class="inner"></div>
      </div>
    </div>
  </div>
</div>
```

`.child:nth-ancestor(1)` selects the element `div#target1`, `div[class="inner"]:nth-ancestor(3)` selects the element `div#target2`.

#### Pseudo-class `:upward()` {#extended-css-upward}

The `:upward()` pseudo-class allows to lookup the ancestor relative to the previously selected element.

**Syntaks**

```text
subject:upward(ancestor)
```

- `subject` — required, standard or extended CSS selector
- `ancestor` — required, specification for the ancestor of the element selected by `subject`, can be set as:
    - *number* >= 1 and < 256 for distance to the needed ancestor, same as [`:nth-ancestor()`](#extended-css-nth-ancestor)
    - *standard CSS selector* for matching closest ancestor

##### `:upward()` limitations {#extended-css-upward-limitations}

The `:upward()` pseudo-class is not supported inside the argument of the [`:not()` pseudo-class](#extended-css-not).

**Eksempler**

For such DOM:

```html
<!-- HTML code -->
<div id="target1" data="true">
  <div class="child"></div>

  <div id="target2">
    <div>
      <div>
        <div class="inner"></div>
      </div>
    </div>
  </div>
</div>
```

`.inner:upward(div[data])` selects the element `div#target1`, `.inner:upward(div[id])` selects the element `div#target2`, `.child:upward(1)` selects the element `div#target1`, `.inner:upward(3)` selects the element `div#target2`.

#### Pseudo-class `:remove()` and pseudo-property `remove` {#remove-pseudos}

Sometimes, it is necessary to remove a matching element instead of hiding it or applying custom styles. In order to do it, you can use the `:remove()` pseudo-class as well as the `remove` pseudo-property.

**Pseudo-class `:remove()` can be placed only at the end of a selector.**

**Syntaks**

```text
! pseudo-class
selector:remove()

! pseudo-property
selector { remove: true; }
```

- `selector` — required, standard or extended CSS selector

##### `:remove()` and `remove` limitations {#extended-css-remove-limitations}

The `:remove()` pseudo-class is limited to work properly only at the end of selector.

For applying the `:remove()` pseudo-class to any element, the [universal selector](https://www.w3.org/TR/selectors-4/#the-universal-selector) `*` should be used. Otherwise such extended selector may be considered as invalid, e.g. `.banner > :remove()` is not valid for removing any child element of `banner` class element, so it should look like `.banner > *:remove()`.

If the `:remove()` pseudo-class or the `remove` pseudo-property is used, all style properties are ignored except for the [`debug` pseudo-property](#selectors-debug-mode).

**Eksempler**

```adblock
div.banner:remove()
div:has(> div[ad-attr]):remove()

div:contains(advertisement) { remove: true; }
div[class]:has(> a > img) { remove: true; }
```

:::note

Rules with the `remove` pseudo-property must use `#$?#` marker: `$` for CSS-style rule syntax, `?` for ExtendedCss syntax.

:::

#### Pseudo-class `:remove-attr()` {#extended-css-remove-attr}

The `:remove-attr()` pseudo-class removes attributes from matching elements instead of hiding them. It is compatible with the [`:remove-attr()`](https://github.com/gorhill/uBlock/wiki/Static-filter-syntax#subjectremove-attrarg-subjectremove-classarg) action operator of uBlock Origin.

**The pseudo-class can be placed only at the end of a selector.**

**Syntaks**

```text
target:remove-attr(attr)
```

- `target` — required, standard or extended CSS selector; use the universal selector `*` to apply the action to any element
- `attr` — required, an attribute name for exact match (optionally quoted, e.g. `"onclick"`), or a regexp literal `/.../` with optional `i`, `m`, `u` flags

:::info Kompatibilitet

Added in ExtendedCSS v2.3.0.

Rules with the `:remove-attr()` pseudo-class are supported by AdGuard Browser Extension v5.6 or later. Such rules do not work in AdGuard Mini for Android.

:::

**Eksempler**

```adblock
a:remove-attr(href)
*:remove-attr(onclick)
div:remove-attr(/^on[a-z]+/)
div:remove-attr(/^data-(foo|bar)$/i)
```

##### `:remove-attr()`-begrænsninger {#extended-css-remove-attr-limitations}

The `:remove-attr()` pseudo-class works only at the end of a selector. All style properties declared in the same rule are ignored except for the [`debug` pseudo-property](#selectors-debug-mode). Unlike the [`remove-attr` scriptlet](#scriptlets), the pseudo-class does not require a [trusted filter](#trusted-filters).

#### Pseudo-class `:remove-class()` {#extended-css-remove-class}

The `:remove-class()` pseudo-class removes classes from matching elements instead of hiding them. It is compatible with the [`:remove-class()`](https://github.com/gorhill/uBlock/wiki/Static-filter-syntax#subjectremove-attrarg-subjectremove-classarg) action operator of uBlock Origin.

**The pseudo-class can be placed only at the end of a selector.**

**Syntaks**

```text
target:remove-class(class)
```

- `target` — required, standard or extended CSS selector; use the universal selector `*` to apply the action to any element
- `class` — required, a class name for exact match (optionally quoted, e.g. `"ads"`), or a regexp literal `/.../` with optional `i`, `m`, `u` flags

:::info Kompatibilitet

Added in ExtendedCSS v2.3.0.

Rules with the `:remove-class()` pseudo-class are supported by AdGuard Browser Extension v5.6 or later. Such rules do not work in AdGuard Mini for Android.

:::

**Eksempler**

```adblock
div:remove-class(ads)
*:remove-class(ads)
div:remove-class(/^ad-/)
```

##### `:remove-class()` begrænsninger {#extended-css-remove-class-limitations}

The `:remove-class()` pseudo-class works only at the end of a selector. All style properties declared in the same rule are ignored except for the [`debug` pseudo-property](#selectors-debug-mode). Unlike the [`remove-class` scriptlet](#scriptlets), the pseudo-class does not require a [trusted filter](#trusted-filters).

#### Pseudo-class `:is()` {#extended-css-is}

The `:is()` pseudo-class allows to match any element that can be selected by any of selectors passed to it. Invalid selectors are skipped and the pseudo-class deals with valid ones with no error thrown. Our implementation of the [native `:is()` pseudo-class](https://developer.mozilla.org/en-US/docs/Web/CSS/:is).

**Syntaks**

```text
[target]:is(selectors)
```

- `target` — optional, standard or extended CSS selector, can be skipped for checking *any* element
- `selectors` — [*forgiving selector list*](https://drafts.csswg.org/selectors-4/#typedef-forgiving-selector-list) of standard or extended selectors. For extended selectors, only compound selectors are supported, not complex.

##### `:is()` limitations {#extended-css-is-limitations}

Rules with the `:is()` pseudo-class must use the [native implementation of `:is()`](https://developer.mozilla.org/en-US/docs/Web/CSS/:is) if rules use `##` marker and it is possible, i.e. with no other extended selectors inside. To force applying ExtendedCss rules with `:is()`, use `#?#`/`#$?#` marker explicitly.

If the `:is()` pseudo-class argument `selectors` is an extended selector, due to the way how the `:is()` pseudo-class is implemented in ExtendedCss v2.0, it is impossible to apply it to the top DOM node which is `html`, i.e. `#?#html:is(<extended-selectors>)` does not work. So if `target` is not defined or defined as the [universal selector](https://www.w3.org/TR/selectors-4/#the-universal-selector) `*`, the extended pseudo-class applying is limited to **`html`'s children**, e.g. rules `#?#:is(...)` and `#?#*:is(...)` are parsed as `#?#html *:is(...)`. Please note that there is no such limitation for a standard selector argument, i.e. `#?#html:is(.locked)` works fine.

[Complex selectors](https://www.w3.org/TR/selectors-4/#complex) with extended pseudo-classes are not supported as `selectors` argument for `:is()` pseudo-class, only [compound ones](https://www.w3.org/TR/selectors-4/#compound) are allowed. Check examples below for more details.

**Eksempler**

`#container *:is(.inner, .footer)` selects only the element `div#target1`:

```html
<!-- HTML code -->
<div id="container">
  <div data="true">
    <div>
      <div id="target1" class="inner"></div>
    </div>
  </div>
</div>
```

Due to limitations `:is(*:not([class]) > .banner)'` does not work but `:is(*:not([class]):has(> .banner))` can be used instead of it to select the element `div#target2`:

```html
<!-- HTML code -->
<span class="span">text</span>
<div id="target2">
  <p class="banner">inner paragraph</p>
</div>
```

#### Pseudo-class `:not()` {#extended-css-not}

The `:not()` pseudo-class allows to select elements which are *not matched* by selectors passed as argument. Invalid argument selectors are not allowed and error is to be thrown. Our implementation of the [`:not()` pseudo-class](https://developer.mozilla.org/en-US/docs/Web/CSS/:not).

**Syntaks**

```text
[target]:not(selectors)
```

- `target` — optional, standard or extended CSS selector, can be skipped for checking *any* element
- `selectors` — list of standard or extended selectors

##### `:not()` limitations {#extended-css-not-limitations}

Rules with the `:not()` pseudo-class must use the [native implementation of `:not()`](https://developer.mozilla.org/en-US/docs/Web/CSS/:not) if rules use `##` marker and it is possible, i.e. with no other extended selectors inside. To force applying ExtendedCss rules with `:not()`, use `#?#`/`#$?#` marker explicitly.

If the `:not()` pseudo-class argument `selectors` is an extended selector, due to the way how the `:not()` pseudo-class is implemented in ExtendedCss v2.0, it is impossible to apply it to the top DOM node which is `html`, i.e. `#?#html:not(<extended-selectors>)` does not work. So if `target` is not defined or defined as the [universal selector](https://www.w3.org/TR/selectors-4/#the-universal-selector) `*`, the extended pseudo-class applying is limited to **`html`'s children**, e.g. rules `#?#:not(...)` and `#?#*:not(...)` are parsed as `#?#html *:not(...)`. Please note that there is no such limitation for a standard selector argument, i.e. `#?#html:not(.locked)` works fine.

The `:not()` is considered as a standard CSS pseudo-class inside the argument of the [`:upward()` pseudo-class](#extended-css-upward) because `:upward()` supports only standard selectors.

"Up-looking" pseudo-classes which are [`:nth-ancestor()`](#extended-css-nth-ancestor) and [`:upward()`](#extended-css-upward) are not supported inside `selectors` argument for `:not()` pseudo-class.

**Eksempler**

`#container > *:not(h2, .text)` selects only the element `div#target1`:

```html
<!-- HTML code -->
<div id="container">
  <h2>Header</h2>
  <div id="target1"></div>
  <span class="text">text</span>
</div>
```

#### Pseudo-class `:empty-trimmed` {#extended-css-empty-trimmed}

The `:empty-trimmed` pseudo-class allows selecting elements without text content. Unlike the native CSS [`:empty`](https://developer.mozilla.org/en-US/docs/Web/CSS/:empty) pseudo-class, which matches elements that have no child nodes at all (no elements, no text nodes), `:empty-trimmed` checks `textContent` of the element **and its descendants**. It also matches elements whose text content consists only of whitespace, including non-breaking spaces such as `&nbsp;`.

**Syntaks**

```text
[target]:empty-trimmed
```

- `target` — optional, standard or extended CSS selector, can be skipped for checking *any* element

:::note

This pseudo-class has no arguments.

:::

:::info Kompatibilitet

Added in ExtendedCSS v2.0.0.

Rules with the `:empty-trimmed` pseudo-class are supported by AdGuard Browser Extension v5.5 or later. Such rules do not work in AdGuard Mini for Android.

:::

**Eksempler**

`div > p:empty-trimmed` selects `p#empty`, `p#spaces`, `p#nbsp`, `p#child-empty`, and `p#comment`:

```html
<!-- HTML code -->
<div>
  <p id="empty"></p>
  <p id="spaces">   </p>
  <p id="nbsp">&nbsp;</p>
  <p id="text">hello</p>
  <p id="child-empty"><span></span></p>
  <p id="child-text"><span>world</span></p>
  <p id="comment"><!-- hidden --></p>
  <p id="zwsp">&#x200B;</p>
</div>
```

`div > p:not(:empty-trimmed)` selects `p#text`, `p#child-text`, and `p#zwsp`.

:::note

An element like `<p><span></span></p>` matches `:empty-trimmed` (its text content is empty) but does **not** match native `:empty` (it has a child `<span>` node).

Elements containing only HTML comments (e.g. `<!-- hidden -->`) also match `:empty-trimmed`, because comment nodes are not reflected in `textContent`.

Zero-width characters such as zero-width space (`\u200B`) are **not** treated as whitespace. An element containing only zero-width characters does **not** match `:empty-trimmed`.

:::

#### Pseudo-class `:if-not()` (removed) {#extended-css-if-not}

:::danger – Meddelelse om fjernelse

The `:if-not()` pseudo-class is removed and is no longer supported. Regler, som bruger den, anses som ugyldige.

:::

This pseudo-class was basically a shortcut for `:not(:has())`. It was supported by ExtendedCss for better compatibility with some filters subscriptions.

### Cosmetic rules priority {#cosmetic-rules-priority}

The way **element hiding** and **CSS rules** are applied is platform-specific.

**In AdGuard for Windows, AdGuard for Mac, AdGuard for Android, and AdGuard for Linux**, we use a stylesheet injected into the page. The priority of cosmetic rules is the same as any other websites' CSS stylesheet. But there is a limitation: [element hiding](#cosmetic-elemhide-rules) and [CSS rules](#cosmetic-css-rules) cannot override inline styles. In such cases, it is recommended to use extended selectors or HTML filtering.

**In AdGuard Browser Extension**, the so-called "user stylesheets" are used. They have higher priority than even the inline styles.

**Extended CSS selectors** use JavaScript to work and basically add an inline style themselves, therefore they can override any style.

## HTML-filtreringsregler {#html-filtering-rules}

In most cases, the basis and cosmetic rules are enough to filter ads. But sometimes it is necessary to change the HTML-code of the page itself before it is loaded. This is when you need filtering rules for HTML content. They allow to indicate the HTML elements to be cut out before the browser loads the page.

:::info Kompatibilitet

HTML filtering rules are supported by AdGuard for Windows, AdGuard for Mac, AdGuard for Android, AdGuard for Linux, and AdGuard Browser Extension for Firefox. Such rules do not work in extensions for other browsers because they are unable to modify content on network level.

The syntax with an optional `value` in the attributes is supported by AdGuard for Windows, AdGuard for Mac, and AdGuard for Android with CoreLibs v1.18 or later. It is also supported by AdGuard Browser Extension v5.2 or later. For the other products and previous versions `value` must **always** be specified. Otherwise, the rule will be treated as incorrect and ignored.

:::

### Syntaks

Syntax supported by AdGuard for Windows, AdGuard for Mac, AdGuard for Android, AdGuard for Linux with CoreLibs, and AdGuard Browser Extension prior to v5.2:

```text
     selector = [tagName] [attributes] [pseudoClasses]
   combinator = ">"
         rule = [domains] "$$" selector *(combinator selector)
      domains = [domain0, domain1[, ...[, domainN]]]
   attributes = "[" name0[ = value0] "]" "[" name1[ = value2] "]" ... "[" nameN[ = valueN] "]"
pseudoClasses = pseudoClass *pseudoClass
  pseudoClass = ":" pseudoName [ "(" pseudoArgs ")" ]
```

- **`tagName`** — name of the element in lower case, for example, `div` or `script`.
- **`domains`** — domain restriction for the rule. Same principles as in [element hiding rule syntax](#cosmetic-elemhide-rules).
- **`attributes`** — a list of attributes that limit the selection of elements. `name` — required, attribute name; `value` — optional (may not be specified), substring that is contained in attribute value.
- **`pseudoName`** — the name of a pseudo-class.
- **`pseudoArgs`** — the arguments of a function-style pseudo-class.
- **`combinator`** — an operator that works similarly to the [CSS child combinator](https://developer.mozilla.org/en-US/docs/Web/CSS/Child_combinator): that is, the `selector` on the right of the `combinator` will only match an element whose direct parent matches the `selector` on the left of the `combinator`.

Syntax supported by AdGuard Browser Extension v5.3 or later:

```text
         rule = [domains] "$$" selector
      domains = [domain0, domain1[, ...[, domainN]]]
```

- **`selector`** — [CSS selector](https://developer.mozilla.org/en-US/docs/Web/Guide/CSS/Getting_Started/Selectors), defines the element(s) to be removed from the HTML code before the page is loaded.
- **`domains`** — domain restriction for the rule. Same principles as in [element hiding rule syntax](#cosmetic-elemhide-rules).

:::caution Begrænsninger

The following limitations apply to AdGuard Browser Extension v5.3 and later:

- Pseudo-elements (e.g., `::before`, `::after`) are not supported, as they are not applicable in the context of HTML filtering.

:::

### Eksempler

**HTML code:**

```html
<script data-src="/banner.js"></script>
```

**Rule:**

```adblock
example.org$$script[data-src="banner"]
```

This rule removes all `script` elements with the attribute `data-src` containing the substring `banner`. The rule applies only to `example.org` and all its subdomains.

If the value of the attribute is omitted in the rule, then the element will be removed if it contains the specified attribute, regardless of its value. This is also the way to remove the elements whose attributes don't have any value at all.

```html
<div some_attribute="some_value"></div>
<div some_attribute></div>
```

```adblock
example.org$$div[some_attribute]
```

This rule removes all `div` elements with the attribute `some_attribute` on `example.org` and all its subdomains. So, the both `div` elements from the example above will be removed.

### Special attributes {#html-filtering-rules--special-attributes}

In addition to checking standard HTML attributes, you can filter elements based on their inner text or script content.

#### `:contains()`

The recommended way to filter elements by their content is using the `:contains()` pseudo-class. It allows you to target elements based on the actual text or script variables they contain, supporting both plain text strings and regular expressions.

**Examples:**

```adblock
example.com$$script:contains(Adverts)
example.com$$div:contains(Sponsored by)
example.com$$script:contains(/ad_system_\d+/)
```

The first rule removes any `<script>` tag containing the word `Adverts`. The second targets any `<div>` containing the phrase `Sponsored by`. The third rule utilizes a regular expression to match dynamic script patterns.

:::note

The argument of `:contains()` is the raw text between the parentheses, taken as-is: quotes (of any kind), if present, are literal characters of the text to match, not delimiters. For example, `:contains("Sponsored by")` matches text containing the characters `"Sponsored by"` (double quotes included). The argument may also contain unbalanced parentheses, e.g. `:contains((function(g,b,a,c,e,d)`.

:::

:::caution Deprecation notice

The attributes listed below are legacy features kept only for backward compatibility. They may become unsupported in future updates. Prefer using the `:contains()` pseudo-class where it is available.

:::

Each of these attributes has an equivalent `:contains()` form, and filter lists are converted to these forms where possible:

| Attributform                                    | Ækvivalent `:contains()`-form                          |
| ----------------------------------------------- | ------------------------------------------------------ |
| `$$div[tag-content="banner"]`                   | `$$div:contains(banner)`                               |
| `$$div[wildcard="*banner*"]`                    | `$$div:contains(/^.*banner.*$/s)`                      |
| `$$div[min-length="400"]`                       | `$$div:contains(/^(?=.{400,}$).*/s)`                   |
| `$$div[min-length="400"][max-length="800"]`     | `$$div:contains(/^(?=.{400,800}$).*/s)`                |
| `$$div[tag-content="banner"][max-length="400"]` | `$$div:contains(banner):contains(/^(?=.{0,400}$).*/s)` |

There is no `:contains()` equivalent for `[min-length]` and `[max-length]` values above `65535`: the generated regular expression would exceed the [quantifier limit](#html-filtering-rules--contains). Rules with such values keep the attribute form:

```adblock
$$div[tag-content="banner"][max-length="300000"]
```

#### `tag-content`

This is the most frequently used special attribute. It limits selection with those elements whose innerHTML code contains the specified substring.

You must use `""` to escape `"`, for instance: `$$script[tag-content="alert(""this is ad"")"]`

For example, take a look at this HTML code:

```html
<script type="text/javascript">
    document.write('<div>banner text</div>" />');
</script>
```

Following rule will delete all `script` elements with a `banner` substring in their code:

```adblock
$$script[tag-content="banner"]
```

:::caution Begrænsninger

The `tag-content` special attribute must not appear in a selector to the left of a `>` combinator.

This limitation does not apply to AdGuard Browser Extension v5.3 or later.

:::

#### `wildcard`

This special attribute works almost like `tag-content` and allows you to check the innerHTML code of the document. Rule will check if HTML code of the element fits the [search pattern](https://en.wikipedia.org/wiki/Glob_(programming)).

You must use `""` to escape `"`, for instance: `$$script[wildcard=""banner""]`

For example: `$$script[wildcard="*banner*text*"]`

It checks if the element code contains the two consecutive substrings `banner` and `text`.

:::caution Begrænsninger

The `wildcard` special attribute must not appear in a selector to the left of a `>` combinator.

This limitation does not apply to AdGuard Browser Extension v5.3 or later.

:::

#### `max-length`

Specifies the maximum length for content of HTML element. If this parameter is set and the content length exceeds the value, a rule does not apply to the element.

F.eks.:

```adblock
$$div[tag-content="banner"][max-length="400"]
```

This rule will remove all the `div` elements, whose code contains the substring `banner` and the length of which does not exceed `400` characters.

:::caution Begrænsninger

The `max-length` special attribute must not appear in a selector to the left of a `>` combinator.

This limitation does not apply to AdGuard Browser Extension v5.3 or later.

:::

#### `min-length`

Specifies the minimum length for content of HTML element. If this parameter is set and the content length is less than preset value, a rule does not apply to the element.

F.eks.:

```adblock
$$div[tag-content="banner"][min-length="400"]
```

This rule will remove all the `div` elements, whose code contains the substring `banner` and the length of which exceeds `400` characters.

:::caution Begrænsninger

The `min-length` special attribute must not appear in a selector to the left of a `>` combinator.

This limitation does not apply to AdGuard Browser Extension v5.3 or later.

:::

### Pseudo-classes {#html-filtering-rules--pseudo-classes}

#### `:contains()` {#html-filtering-rules--contains}

##### Syntaks

```text
:contains(value)
```

where `value` is:

- Raw text between the parentheses of the pseudo-class, taken as-is and matched as a literal substring. Quotes (of any kind) inside the text are literal characters of the matched text, not delimiters: `:contains("Sponsored by")` matches text containing the characters `"Sponsored by"` (double quotes included). The text may also contain unbalanced parentheses, e.g. `:contains((function(g,b,a,c,e,d)` — the argument runs from the opening parenthesis up to the last closing parenthesis of the selector.
- Argument in the `/regexp/flags` form is treated as a regular expression.

:::note

`:-abp-contains()` and `:has-text()` are synonyms for `:contains()`.

:::

:::info Kompatibilitet

The `:contains()` pseudo-class is supported by AdGuard for Windows, AdGuard for Mac, AdGuard for Android, AdGuard for Linux with [CoreLibs][] v1.13 or later, and AdGuard Browser Extension v5.3 or later.

Arguments with unbalanced parentheses are supported by AdGuard for Windows, AdGuard for Mac, AdGuard for Android, AdGuard for Linux with [CoreLibs][] v1.13 or later, and by AdGuard Browser Extension for Firefox starting from v5.6.

:::

Requires that the inner HTML of the element contains the specified text or matches the specified regular expression.

:::caution Begrænsninger

A `:contains()` pseudo-class must not appear in a selector to the left of a `>` combinator.

This limitation does not apply to AdGuard Browser Extension v5.3 or later.

A regular expression argument is compiled by the regular expression engine of the product. In AdGuard for Windows, AdGuard for Mac, AdGuard for Android, and AdGuard for Linux the engine is PCRE2, which limits the number in a repetition (quantifier) — `{n}`, `{n,m}`, `{n,}` — to `65535`. A pattern with a larger number is invalid, and the rule is ignored by these products.

This is why a content length condition cannot use a value above `65535` in these products: the length is matched with a quantifier, so the pattern `/^(?=.{0,300000}$).*/s` is invalid. To match elements by a larger content length, use the [`max-length`](#max-length) or [`min-length`](#min-length) attribute.

:::

### Undtagelser

Similar to hiding rules, there is a special type of rules that disable the selected HTML filtering rule for particular domains. The syntax is the same, you just have to change `$$` to `$@$`.

For example, there is a rule in filter:

```adblock
$$script[tag-content="banner"]
```

If you want to disable it for `example.com`, you can create an exception rule:

```adblock
example.com$@$script[tag-content="banner"]
```

Sometimes, it may be necessary to disable all restriction rules. For example, to conduct tests. To do this, use the exclusion rule without specifying a domain.

```adblock
$@$script[tag-content="banner"]
```

We recommend to use this kind of exceptions only if it is not possible to change the hiding rule itself. In other cases it is better to change the original rule, using domain restrictions.

## JavaScript rules {#javascript-rules}

AdGuard supports a special type of rules that allows you to inject any JavaScript code to websites pages.

We **strongly recommend** using [scriptlets](#scriptlets) instead of JavaScript rules whenever possible. JS rules are supposed to help with debugging, but as a long-time solution a scriptlet rule should be used.

**Syntaks**

```text
rule = [domains] "#%#" script
```

- **`domains`** — domain restriction for the rule. Same principles as in [element hiding rules](#cosmetic-elemhide-rules).
- **`script`** — arbitrary JavaScript code **in one string**.

**Eksempler**

- `example.org#%#window.__gaq = undefined;` executes the code `window.__gaq = undefined;` on all pages at `example.org` and all subdomains.

**Undtagelser**

Similar to hiding rules, there is a special type of rules that disable the selected JavaScript rule for particular domains. The syntax is the same, you just have to change `#%#` to `#@%#`.

For example, there is a rule in filter:

```adblock
#%#window.__gaq = undefined;
```

If you want to disable it for `example.com`, you can create an exception rule:

```adblock
example.com#@%#window.__gaq = undefined;
```

Sometimes, it may be necessary to disable all restriction rules. For example, to conduct tests. To do this, use the exclusion rule without specifying a domain.

```adblock
#@%#window.__gaq = undefined;
```

We recommend to use this kind of exceptions only if it is not possible to change the hiding rule itself. In other cases it is better to change the original rule, using domain restrictions.

:::caution Restriktioner

JavaScript rules can only be used [**in trusted filters**](#trusted-filters).

:::

:::info Kompatibilitet

JavaScript rules are not supported by AdGuard Mini for Android.

:::

## Scriptlet rules {#scriptlets}

Scriptlet is a JavaScript function that provides extended capabilities for content blocking. These functions can be used in a declarative manner in AdGuard filtering rules.

:::note

AdGuard supports a lot of different scriptlets. In order to achieve cross-blocker compatibility, we also support syntax of uBO and ABP.

:::

**Blocking rules syntax**

```text
[domains]#%#//scriptlet(name[, arguments])
```

- `domains` — optional, a list of domains where the rule should be applied;
- `name` — required, a name of the scriptlet from the AdGuard Scriptlets library;
- `arguments` — optional, a list of `string` arguments (no other types of arguments are supported).

**Eksempler**

1. Apply the `abort-on-property-read` scriptlet on all pages of `example.org` and its subdomains, and pass it an `alert` argument:

    ```adblock
    example.org#%#//scriptlet('abort-on-property-read', 'alert')
    ```

1. Remove the `branding` class from all `div[class^="inner"]` elements on all pages of `example.org` and its subdomains:

    ```adblock
    example.org#%#//scriptlet('remove-class', 'branding', 'div[class^="inner"]')
    ```

**Exception rules syntax**

Exception rules can disable some scriptlets on particular domains. The syntax for exception scriptlet rules is similar to normal scriptlet rules but uses `#@%#` instead of `#%#`:

```text
[domains]#@%#//scriptlet([name[, arguments]])
```

- `domains` — optional, a list of domains where the rule should be applied;
- `name` — optional, a name of the scriptlet to except from the applying; if not set, all scriptlets will not be applied;
- `arguments` — optional, a list of `string` arguments to match the same blocking rule and disable it.

**Eksempler**

1. Disable specific scriptlet rule so that only `abort-on-property-read` is applied only on `example.org` and its subdomains:

    ```adblock
    example.org,example.com#%#//scriptlet("abort-on-property-read", "alert")
    example.com#@%#//scriptlet("abort-on-property-read", "alert")
    ```

1. Disable all `abort-on-property-read` scriptlets for `example.com` and its subdomains:

    ```adblock
    example.org,example.com#%#//scriptlet("abort-on-property-read", "alert")
    example.com#@%#//scriptlet("abort-on-property-read")
    ```

1. Disable all scriptlets for `example.com` and its subdomains:

    ```adblock
    example.org,example.com#%#//scriptlet("abort-on-property-read", "alert")
    example.com#@%#//scriptlet()
    ```

1. Apply `set-constant` and `set-cookie` to any web page, but due to special scriptlet exception rule only the `set-constant` scriptlet will be applied on `example.org` and its subdomains:

    ```adblock
    #%#//scriptlet('set-constant', 'adList', 'emptyArr')
    #%#//scriptlet('set-cookie', 'accepted', 'true')
    example.org#@%#//scriptlet('set-cookie')
    ```

1. Apply `adjust-setInterval` to any web page and `set-local-storage-item` on `example.com` and its subdomains, but there are also multiple scriptlet exception rules, so no scriptlet rules will be applied on `example.com` and its subdomains:

    ```adblock
    #%#//scriptlet('adjust-setInterval', 'count', '*', '0.001')
    example.com#%#//scriptlet('set-local-storage-item', 'ALLOW_COOKIES', 'false')
    example.com#@%#//scriptlet()
    ```

Learn more about [how to debug scriptlets](#debug-scriptlets).

More information about scriptlets can be found [on GitHub](https://github.com/AdguardTeam/Scriptlets#scriptlets).

:::caution Restriktioner

Scriptlets rules can only be used [**in trusted filters**](#trusted-filters).

:::

:::info Kompatibilitet

Scriptlet rules are not supported by AdGuard Mini for Android.

The full syntax of scriptlet exception rules is supported by AdGuard for Windows, AdGuard for Mac, AdGuard for Android, and AdGuard for Linux with [CoreLibs][] v1.16 or later, and AdGuard Browser Extension for Chrome, Firefox, and Edge with [TSUrlFilter][] v3.0 or later. Previous versions only support exception rules that disable specific scriptlets.

:::

### Trusted scriptlets {#trusted-scriptlets}

Trusted scriptlets are [scriptlets](#scriptlets) with extended functionality. It means the same syntax and restrictions. Trusted scriptlet names are prefixed with `trusted-`, e.g. `trusted-set-cookie`, to be easily distinguished from common scriptlets.

:::note

Trusted scriptlets are not compatible with other ad blockers except AdGuard.

:::

:::caution Restriktioner

Trusted scriptlets rules can only be used [**in trusted filters**](#trusted-filters).

:::

:::info Kompatibilitet

Trusted scriptlets rules are not supported by AdGuard Mini for Android.

:::

Learn more about [how to debug scriptlets](#debug-scriptlets).

More information about trusted scriptlets can be found [on GitHub](https://github.com/AdguardTeam/Scriptlets#trusted-scriptlets).

## Modifiers for non-basic type of rules {#non-basic-rules-modifiers}

Each rule can be modified using the modifiers described in the following paragraphs.

**Syntaks**

```text
rule = "[$" modifiers "]" [rule text]
modifiers = modifier0[, modifier1[, ...[, modifierN]]]
```

- **`modifier`** — set of the modifiers described below.
- **`rule text`** — a rule to be modified.

For example, `[$domain=example.com,app=test_app]##selector`.

In the modifiers values, the following characters must be escaped: `[`, `]`, `,`, and `\` (unless it is used for the escaping). Use `\` to escape them. For example, an escaped bracket looks like this: `\]`.

| Modifikator\Produkter                | [CoreLibs-apps][cl-apps] |        [AdGuard til Chromium][ext-chr]         |        [AdGuard til Chrome MV3][ext-mv3]         |         [AdGuard til Firefox][ext-ff]          | [AdGuard til iOS][ios-app] | [AdGuard Mini til Mac][mini-mac] | [AdGuard Mini til Android][mini-android] |
| ------------------------------------- |:------------------------:|:----------------------------------------------:|:------------------------------------------------:|:----------------------------------------------:|:--------------------------:|:--------------------------------:|:----------------------------------------:|
| [$app](#non-basic-app-modifier)       |            ✅             |                       ❌                        |                        ❌                         |                       ❌                        |             ❌              |                ❌                 |                    ❌                     |
| [$domain](#non-basic-domain-modifier) |            ✅             |                       ✅                        | ✅ [*[1]](#non-basic-domain-modifier-limitations) |                       ✅                        |             ✅              |                ✅                 |                    ❌                     |
| [$path](#non-basic-path-modifier)     |            ✅             | ✅ [*[2]](#non-basic-path-modifier-limitations) |                        ❌                         | ✅ [*[2]](#non-basic-path-modifier-limitations) |             ✅              |                ✅                 |                    ❌                     |
| [$url](#non-basic-url-modifier)       |            ✅             | ✅ [*[3]](#non-basic-url-modifier-limitations)  |  ✅ [*[3]](#non-basic-url-modifier-limitations)   | ✅ [*[3]](#non-basic-url-modifier-limitations)  |             ❌              |                ❌                 |                    ❌                     |

:::note

- ✅ — fuldt understøttet
- ✅ * — understøttet, men pålideligheden kan variere, eller begrænsninger kan forekomme; tjek modifikatorbeskrivelsen for flere detaljer
- ❌ — uunderstøttet

:::

### **`$app`** {#non-basic-app-modifier}

`$app` modifier lets you narrow the rule coverage down to a specific application or a list of applications. The modifier's behavior and syntax perfectly match the corresponding [basic rules `$app` modifier](#app-modifier).

**Eksempler**

- `[$app=org.example.app]example.com##.textad` hides a `div` with the class `textad` at `example.com` and all subdomains in requests sent from the `org.example.app` Android app.
- `[$app=~org.example.app1|~org.example.app2]example.com##.textad` hides a `div` with the class `textad` at `example.com` and all subdomains in requests sent from any app except `org.example.app1` and `org.example.app2`.
- `[$app=com.apple.Safari]example.org#%#//scriptlet('prevent-setInterval', 'check', '!300')` applies scriptlet `prevent-setInterval` only in Safari browser on Mac.
- `[$app=org.example.app]#@#.textad` disables all `##.textad` rules for all domains while using `org.example.app`.

:::info Kompatibilitet

Such rules with `$app` modifier are supported by AdGuard for Windows, AdGuard for Mac, AdGuard for Android, and AdGuard for Linux.

:::

### **`$domain`** {#non-basic-domain-modifier}

`$domain` modifier limits the rule application area to a list of domains and their subdomains. The modifier's behavior and syntax perfectly match the corresponding [basic rules `$domain` modifier](#domain-modifier).

**Eksempler**

- `[$domain=example.com]##.textad` — hides a `div` with the class `textad` at `example.com` and all subdomains.
- `[$domain=example.com|example.org]###adblock` — hides an element with attribute `id` equals `adblock` at `example.com`, `example.org` and all subdomains.
- `[$domain=~example.com]##.textad` — this rule hides `div` elements of the class `textad` for all domains, except `example.com` and its subdomains.

There are 2 ways to specify domain restrictions for non-basic rules:

1. the "classic" way is to specify domains before rule mask and attributes: `example.com##.textad`;
2. the modifier approach is to specify domains via `$domain` modifier: `[$domain=example.com]##.textad`.

But rules with mixed style domains restriction are considered invalid. So, for example, the rule `[$domain=example.org]example.com##.textad` will be ignored.

### Non-basic `$domain` modifier limitations {#non-basic-domain-modifier-limitations}

:::caution Begrænsninger

Since the non-basic `$domain` works the same as the basic one, it has the same [limitations](#domain-modifier-limitations).

:::

:::info Kompatibilitet

Such rules with `$domain` modifier are supported by AdGuard for Windows, AdGuard for Mac, AdGuard for Android, AdGuard Browser Extension for Chrome, Chromium MV3, Firefox, and Edge.

:::

### **`$path`** {#non-basic-path-modifier}

`$path` modifier limits the rule application area to specific locations or pages on websites.

**Syntaks**

```text
$path ["=" pattern]
```

`pattern` — optional, a path mask to which the rule is restricted. Its syntax and behavior are pretty much the same as with the [pattern for basic rules](#basic-rules-syntax). You can also use [special characters](#basic-rules-special-characters), except for `||`, which does not make any sense in this case (see examples below).

If `pattern` is not set for `$path`, rule will apply only on the main page of website.

`$path` modifier matches the query string as well.

`$path` modifier supports regular expressions in [the same way](#regexp-support) basic rules do.

**Eksempler**

- `[$path=page.html]##.textad` hides a `div` with the class `textad` at `/page.html` or `/page.html?<query>` or `/sub/page.html` or `/another_page.html`
- `[$path=/page.html]##.textad` hides a `div` with the class `textad` at `/page.html` or `/page.html?<query>` or `/sub/page.html` of any domain but not at `/another_page.html`
- `[$path=|/page.html]##.textad` hides a `div` with the class `textad` at `/page.html` or `/page.html?<query>` of any domain but not at `/sub/page.html`
- `[$path=/page.html|]##.textad` hides a `div` with the class `textad` at `/page.html` or `/sub/page.html` of any domain but not at `/page.html?<query>`
- `[$path=/page*.html]example.com##.textad` hides a `div` with the class `textad` at `/page1.html` or `/page2.html` or any other path matching `/page<...>.html` of `example.com`
- `[$path]example.com##.textad` hides a `div` with the class `textad` at the main page of `example.com`
- `[$domain=example.com,path=/page.html]##.textad` hides a `div` with the class `textad` at `page.html` of `example.com` and all subdomains but not at `another_page.html`
- `[$path=/\\/(sub1|sub2)\\/page\\.html/]##.textad` hides a `div` with the class `textad` at both `/sub1/page.html` and `/sub2/page.html` of any domain (please note the [escaped special characters](#non-basic-rules-modifiers-syntax))

#### Path-in-domain syntax {#path-in-domain-syntax}

For cosmetic rules, you can use a simplified path-in-domain syntax by specifying the path directly in the domain part of the rule instead of using the `$path` modifier.

**Syntaks**

```text
   rule = [targets] "##" selector
targets = [target0, target1[, ...[, targetN]]]
 target = domain [path]
```

**Examples:**

- `example.org/checkout##.promo-banner` — hides `.promo-banner` elements only on checkout pages
- `news.site.com/article##.sidebar-ad` — hides sidebar ads only on article pages
- `domain1.com,example.org/path##.banner` — applies to all pages on `domain1.com` and only `/path` pages on `example.org`
- `/example\.org\/article\d+/##.ad` — hides ads on article pages with numeric IDs

Path-in-domain syntax works with all types of cosmetic rules (`##`, `#@#`, `#$#`, `$$`, `$@$`, `#%#`, `#@%#`)

:::info Kompatibilitet

Path-in-domain syntax has been introduced in [CoreLibs][] v1.20, Browser extension v5.4.

:::

#### `$path` modifier limitations {#non-basic-path-modifier-limitations}

:::caution Begrænsninger

In AdGuard Browser Extension, the non-basic `$path` modifier is compatible with other non-basic modifiers only when it is placed last, e.g., `[$domain=/example.(com|org)/,path=/foo]##.ad`. Otherwise, it may not work as expected.

:::

:::info Kompatibilitet

Rules with `$path` modifier are not supported by AdGuard Mini for Android.

:::

### **`$url`** {#non-basic-url-modifier}

`$url` modifier limits the rule application area to URLs matching the specified mask.

**Syntaks**

```text
url = pattern
```

where `pattern` is pretty much the same as [`pattern` of the basic rules](#basic-rules-syntax) assuming that [some characters](#non-basic-rules-modifiers-syntax) must be escaped. The [special characters](#basic-rules-special-characters) and [regular expressions](#regexp-support) are supported as well.

**Eksempler**

- `[$url=||example.com/content/*]##div.textad` hides a `div` with the class `textad` at addresses like `https://example.com/content/article.html` and even `https://subdomain.example.com/content/article.html`.
- `[$url=||example.org^]###adblock` hides an element with attribute `id` equal to `adblock` at `example.org` and its subdomains.
- `[$url=/\[a-z\]+\\.example\\.com^/]##.textad` hides `div` elements of the class `textad` for all domains matching the regular expression `[a-z]+\.example\.com^`.

#### `$url` modifier limitations {#non-basic-url-modifier-limitations}

:::caution Begrænsninger

In AdGuard Browser Extension, non-basic `$url` modifier is not compatible with domain-specific rules and other non-basic modifiers — [`$domain`](#non-basic-domain-modifier) and [`$path`](#non-basic-path-modifier). For example, the rule `[$url=/category/*]example.com###textad` will not be applied.

:::

:::info Kompatibilitet

Rules with the `$url` modifier are supported by AdGuard for Windows, AdGuard for Mac, AdGuard for Android, and AdGuard for Linux with [CoreLibs][] v1.11 or later, and AdGuard Browser Extension with [TSUrlFilter][] v3.0.0 or later.

:::

## Information for filter maintainers

If you maintain a third-party filter that is known to AdGuard, you might be interested in the information presented in this section. Please note that hints will be applied to registered filters only. The filter is considered to be registered and known by AdGuard, if it is present in the [known filters index](https://filters.adtidy.org/extension/chromium/filters.json). If you want your filter to be registered, please file an issue to [AdguardFilters repo](https://github.com/AdguardTeam/AdguardFilters).

### Preprocessor directives

We provide preprocessor directives that can be used by filter maintainers to improve compatibility with different ad blockers and provide:

- [including a file](#include-directive)
- [applying rules conditionally by ad blocker type](#conditions-directive)
- [content blocker specifying for rules applying in Safari](#safari-affinity-directive)

:::note

Any mistake in a preprocessor directive will lead to AdGuard failing the filter update in the same way as if the filter URL was unavailable.

Preprocessor directives can be used in the user rules or in the custom filters.

:::

#### Including a file {#include-directive}

The `!#include` directive allows to include contents of a specified file into the filter. It supports only files from the same origin to make sure that the filter maintainer is in control of the specified file. The included file can also contain pre-directives (even other `!#include` directives). Ad blockers should consider the case of recursive `!#include` and implement a protection mechanism.

**Syntaks**

```adblock
!#include file_path
```

where `file_path` is a same origin absolute URL or a path relative to the directory of the file that contains the directive. A path that starts with `/` is also relative to that directory: the leading slash is ignored.

The files must originate from the same domain, but may be located in a different folder.

A relative or root-absolute include must stay inside the directory of the file that contains the directive. If such an include points outside this directory, the ad blocker ignores the include and continues the filter update. The ad blocker does not download the file. This also applies to paths with `..`, percent-encoded dot segments, or encoded path separators.

An absolute URL from the same origin is allowed from any folder.

Et absolut `file:` URL-mål er en lokal kilde. Den følger den samme begrænsningsregel: Adblockeren opløser den i mappen for filen indeholdende direktivet og ignorerer et mål uden for denne mappe uden at downloade den. Et `file:`-mål opløses kun, når selve filteret indlæses fra en `file:`-URL. I et filter indlæst fra en anden URL ignorerer adblockeren include uden en forespørgsel.

A scheme-less target whose first path segment has the `userinfo@host` shape, for example `user:pass@example.org/path/includedfile.txt`, is invalid. The ad blocker rejects it with an error before it reads a file or makes a request. The error hides the username and the password. The query and the fragment are not part of the path, so a colon and an at sign in them are ignored. Both `/` and `\` separate path segments here. A colon in a later path segment is not userinfo, so `sub/file:name@2x.txt` stays a path. An at sign without a userinfo colon also stays a path, for example `file@2x.txt`. An absolute Windows path stays a path, for example `C:\filters\include.txt`, and the same target is ignored for a URL origin. A drive-relative path such as `C:file@2x.txt` is rejected because it has the userinfo shape.

If an included file inside this directory is not found or unavailable, the whole filter update should fail.

:::info Kompatibilitet

Ignoring an `!#include` that points outside the directory of the file that contains the directive is supported by the [FiltersDownloader][gh-filters-downloader] v3.1.0 or later. Earlier versions may download such an include or fail the filter update.

:::

:::info Kompatibilitet

An absolute `file:` URL target in `!#include` is supported by the [FiltersDownloader][gh-filters-downloader] v4.0.0 or later. Earlier versions may build a doubled path and fail the filter update, or reject such an include.

:::

:::info Kompatibilitet

A scheme-less `!#include` target whose first path segment has the `userinfo@host` shape is rejected by the [FiltersDownloader][gh-filters-downloader] v4.0.0 or later. Earlier versions may resolve it as a path, drop the include, or fail with a different error.

:::

:::info Kompatibilitet

A cyclic `!#include`, where a filter includes itself directly or through another file, is rejected with the `Cyclic include detected` error by the [FiltersDownloader][gh-filters-downloader] v4.0.0 or later. Earlier versions may repeat the download until it fails.

:::

Same-origin limitation should be disabled for local custom filters.

**Eksempler**

Filter URL: `https://example.org/path/filter.txt`

```adblock
! Valid (same origin):
!#include https://example.org/path/includedfile.txt
!
! Valid (relative or root-absolute path inside the directory):
!#include /includedfile.txt
!#include includedfile.txt
!
! Ignoreret (uden for mappen):
!#include ../path2/includedfile.txt
!
! Invalid (another origin):
!#include https://domain.com/path/includedfile.txt
!
! Invalid (scheme-less userinfo):
!#include user:pass@example.org/path/includedfile.txt
```

#### Conditions {#conditions-directive}

Filter maintainers can use conditions to supply different rules depending on the ad blocker type. A conditional directive beginning with an `!#if` directive must explicitly be terminated with an `!#endif` directive. Conditions support all basic logical operators. Both operands of `&&` and `||` must be non-empty. An empty operand makes the condition invalid, for example `!#if adguard ||`.

There are two possible scenarios:

1. When an ad blocker encounters an `!#if` directive and no `!#else` directive, it will compile the code between `!#if` and `!#endif` directives only if the specified condition is true.

1. If there is an `!#else` directive, the code between `!#if` and `!#else` will be compiled if the condition is true; otherwise, the code between `!#else` and `!#endif` will be compiled.

:::note

Whitespaces matter. `!#if` is a valid directive, while `!# if` is not.

:::

**Syntaks**

```adblock
!#if (conditions)
rules_list
!#endif
```

eller

```adblock
!#if (conditions)
true_conditions_rules_list
!#else
false_conditions_rules_list
!#endif
```

hvor:

- `!#if (conditions)` — start of the block when conditions are true
- `conditions` — just like in some popular programming languages, preprocessor conditions are based on constants declared by ad blockers. Authors of ad blockers define on their own what exact constants they declare. Possible values:
    - `adguard` always declared; shows maintainers that this is one of AdGuard products; should be enough in 95% of cases
    - product-specific constants for cases when you need a rule to work (or not work — then `!` should be used before constant) in a specific product only:
        - `adguard_app_windows` — AdGuard for Windows
        - `adguard_app_mac` — AdGuard for Mac
        - `adguard_app_cli` — AdGuard for Linux
        - `adguard_app_android` — AdGuard for Android
        - `adguard_app_ios` — AdGuard for iOS
        - `adguard_ext_safari` — AdGuard Mini for Mac
        - `adguard_ext_chromium` — AdGuard Browser Extension for Chrome (and chromium-based browsers, e.g. new Microsoft Edge)
        - `adguard_ext_chromium_mv3` — [AdGuard for Chromium MV3][ext-mv3]
        - `adguard_ext_firefox` — AdGuard Browser Extension for Firefox
        - `adguard_ext_edge` — AdGuard Browser Extension for Edge Legacy
        - `adguard_ext_edge_mv3` — AdGuard Browser Extension for Edge MV3
        - `adguard_ext_opera` — AdGuard Browser Extension for Opera
        - `adguard_ext_opera_mv3` — AdGuard Browser Extension for Opera MV3
        - `adguard_ext_android_cb` — AdGuard Mini for Android for mobile Samsung and Yandex browsers
        - `ext_ublock` — special case; this one is declared when a uBlock version of a filter is compiled by the [FiltersRegistry][]
        - `cap_html_filtering` — products that support HTML filtering rules: AdGuard for Windows, AdGuard for Mac, AdGuard for Android, AdGuard for Linux, and AdGuard Browser Extension for Firefox
- `!#else` — start of the block when conditions are false
- `rules_list`, `true_conditions_rules_list`, `false_conditions_rules_list` — lists of rules
- `!#endif` — end of the block

**Eksempler**

```adblock
! for all AdGuard products except AdGuard Mini for Mac
!#if (adguard && !adguard_ext_safari)
||example.org^$third-party
domain.com##div.ad
!#endif
```

```adblock
! directives even can be combined
!#if (adguard_app_android)
!#include /androidspecific.txt
!#endif
```

```adblock
!#if (adguard && !adguard_ext_safari)
! for all AdGuard products except AdGuard Mini for Mac
||example.org^$third-party
domain.com##div.ad
!#else
! for AdGuard Mini for Mac only
||subdomain.example.org^$third-party
!#endif
```

:::info Kompatibilitet

An `!#if` condition with an empty operand, for example `!#if adguard||` or `!#if unknown_platform&&`, is rejected by the [FiltersDownloader][gh-filters-downloader] v4.0.0 or later. Earlier versions may resolve the condition to `true` or `false`, or throw an error, depending on the other operand.

:::

:::info Kompatibilitet

The `!#else` directive is supported by the [FiltersDownloader][gh-filters-downloader] v1.1.20 or later.

It is already supported for filter lists compiled by the [FiltersRegistry][], but it still may not be supported by AdGuard products when adding a filter list with `!#else` as a custom one. The following products will support it in the mentioned versions or later:

- AdGuard for Windows, Mac, and Android with [CoreLibs][] v1.13;
- AdGuard Browser Extension v4.2.208;
- AdGuard Mini for Mac v1.11.16.

:::

:::info Kompatibilitet

Unspaced `&&` and `||` operators in `!#if` conditions are supported by the [FiltersDownloader][gh-filters-downloader] v4.0.0 or later. Earlier versions remove the last character of the left operand when the operator has no spaces, for example `!#if adguard&&adguard_ext_chromium` may drop the block.

:::

:::info Kompatibilitet

A conditional block with a nested `!#if` and an outer `!#else` is resolved correctly by the [FiltersDownloader][gh-filters-downloader] v4.0.0 or later. Earlier versions can drop the rules between `!#else` and `!#endif`, or stop the resolution with an error.

:::

#### Safari affinity {#safari-affinity-directive}

Safari’s limit for each content blocker is 150,000 active rules. But in AdGuard Mini for Mac and AdGuard for iOS, we’ve split the rules into 6 content blockers, thus increasing the rule limit to 900,000.

Here is the composition of each content blocker:

- AdGuard General — Ad Blocking, Language-specific
- AdGuard Privacy — Privacy
- AdGuard Social — Social Widgets, Annoyances
- AdGuard Security — Security
- AdGuard Other — Other
- AdGuard Custom — Custom

User rules and allowlist are added to every content blocker.

:::caution

The main disadvantage of using multiple content blockers is that rules from different blockers are applied independently. Blocking rules are not affected by this, but unblocking rules may cause problems. If a blocking rule is in one content blocker and an exception is in another, the exception will not work. Filter maintainers use `!#safari_cb_affinity` to define Safari content blocker affinity for the rules inside of the directive block.

:::

**Syntaks**

```adblock
!#safari_cb_affinity(content_blockers)
rules_list
!#safari_cb_affinity
```

hvor:

- `!#safari_cb_affinity(content_blockers)` — start of the block
- `content_blockers` — comma-separated list of content blockers. Possible values:
    - `general` — AdGuard General content blocker
    - `privacy` — AdGuard Privacy content blocker
    - `social` — AdGuard Social content blocker
    - `security` — AdGuard Security content blocker
    - `other` — AdGuard Other content blocker
    - `custom` — AdGuard Custom content blocker
    - `all` — special keyword that means that the rules must be included into **all** content blockers
- `rules_list` — list of rules
- `!#safari_cb_affinity` — end of the block

**Eksempler**

```adblock
! to unhide specific element which is hidden by AdGuard Base filter:
!#safari_cb_affinity(general)
example.org#@#.adBanner
!#safari_cb_affinity
```

```adblock
! to allowlist basic rule from AdGuard Tracking Protection filter:
!#safari_cb_affinity(privacy)
@@||example.org^
!#safari_cb_affinity
```

### Hints

"Hint" is a special comment, instruction to the filters compiler used on the server side (see [FiltersRegistry][]).

**Syntaks**

```adblock
!+ HINT_NAME1(PARAMS) HINT_NAME2(PARAMS)
```

Multiple hints can be applied.

#### `NOT_OPTIMIZED` hint

For each filter, AdGuard compiles two versions: full and optimized. Optimized version is much more lightweight and does not contain rules which are not used at all or used rarely.

Rules usage frequency comes from the collected [filter rules statistics](../tracking-filter-statistics). But filters optimization is based on more than that — some filters have specific configuration. This is how it looks like for Base filter:

```text
"filter": AdGuard Base filter,
"percent": 30,
"minPercent": 20,
"maxPercent": 40,
"strict": true
```

hvor:

- **filter** — filter identifier
- **percent** — expected optimization percent `~= (rules count in optimized filter) / (rules count in original filter) * 100`
- **minPercent** — lower bound of `percent` value
- **maxPercent** — upper bound of `percent` value
- **strict** — if `percent < minPercent` OR `percent > maxPercent` and strict mode is on then filter compilation should fail, otherwise original rules must be used

In other words, `percent` is the "compression level". For instance, for the Base filter it is configured to 40%. It means that optimization algorithm should strip 60% of rules.

Eventually, here are the two versions of the Base filter for AdGuard Browser Extension:

- full: https://filters.adtidy.org/extension/chromium/filters/2.txt
- optimized: https://filters.adtidy.org/extension/chromium/filters/2_optimized.txt

**If you want to add a rule which should not be removed at optimization use the `NOT_OPTIMIZED` hint:**

```adblock
!+ NOT_OPTIMIZED
||example.org^
```

**And this rule will not be optimized only for AdGuard for Android:**

```adblock
!+ NOT_OPTIMIZED PLATFORM(android)
||example.org^
```

#### `PLATFORM` and `NOT_PLATFORM` hints

Used to specify the platforms to apply the rules. List of existing platforms and links to Base filter, for example, for each of them:

- `windows` — AdGuard for Windows — [https://filters.adtidy.org/windows/filters/2.txt](https://filters.adtidy.org/windows/filters/2.txt)

- `mac` — AdGuard for Mac — [https://filters.adtidy.org/mac_v3/filters/2.txt](https://filters.adtidy.org/mac_v3/filters/2.txt)

- `cli` — AdGuard for Linux — [https://filters.adtidy.org/cli/filters/2.txt](https://filters.adtidy.org/cli/filters/2.txt)

- `android` — AdGuard for Android — [https://filters.adtidy.org/android/filters/2_optimized.txt](https://filters.adtidy.org/android/filters/2_optimized.txt)

- `ios` — AdGuard for iOS — [https://filters.adtidy.org/ios/filters/2_optimized.txt](https://filters.adtidy.org/ios/filters/2_optimized.txt)

- `ext_chromium` — AdGuard Browser Extension for Chrome — [https://filters.adtidy.org/extension/chromium/filters/2.txt](https://filters.adtidy.org/extension/chromium/filters/2.txt)

- `ext_chromium_mv3` — AdGuard Browser Extension for Chrome MV3 — [https://filters.adtidy.org/extension/chromium-mv3/filters/2.txt](https://filters.adtidy.org/extension/chromium-mv3/filters/2.txt)

- `ext_ff` — AdGuard Browser Extension for Firefox — [https://filters.adtidy.org/extension/firefox/filters/2.txt](https://filters.adtidy.org/extension/firefox/filters/2.txt)

- `ext_edge` — AdGuard Browser Extension for Edge — [https://filters.adtidy.org/extension/edge/filters/2.txt](https://filters.adtidy.org/extension/edge/filters/2.txt)

- `ext_edge_mv3` — AdGuard Browser Extension for Edge MV3 — [https://filters.adtidy.org/extension/edge-mv3/filters/2.txt](https://filters.adtidy.org/extension/edge-mv3/filters/2.txt)

- `ext_opera` — AdGuard Browser Extension for Opera — [https://filters.adtidy.org/extension/opera/filters/2.txt](https://filters.adtidy.org/extension/opera/filters/2.txt)

- `ext_opera_mv3` — AdGuard Browser Extension for Opera MV3 — [https://filters.adtidy.org/extension/opera-mv3/filters/2.txt](https://filters.adtidy.org/extension/opera-mv3/filters/2.txt)

- `ext_safari` — AdGuard Mini for Mac — [https://filters.adtidy.org/extension/safari/filters/2_optimized.txt](https://filters.adtidy.org/extension/safari/filters/2_optimized.txt)

- `ext_android_cb` — AdGuard Mini for Android — [https://filters.adtidy.org/extension/android-content-blocker/filters/2_optimized.txt](https://filters.adtidy.org/extension/android-content-blocker/filters/2_optimized.txt)

- `ext_ublock` — uBlock Origin — [https://filters.adtidy.org/extension/ublock/filters/2.txt](https://filters.adtidy.org/extension/ublock/filters/2.txt)

The `corelibs` alias stands for `windows,mac,cli,android`, i.e. all [CoreLibs][]-based apps. It can be used in both `PLATFORM` and `NOT_PLATFORM`:

```adblock
! det samme som !+ PLATFORM(windows,mac,cli,android)
!+ PLATFORM(corelibs)
||example.org^
```

**Eksempler**

This rule will be available only in AdGuard for Windows, Mac, Android:

```adblock
!+ PLATFORM(windows,mac,android)
||example.org^
```

Except for AdGuard Mini for Mac, AdGuard Mini for Android, and AdGuard for iOS, this rule is available on all platforms:

```adblock
!+ NOT_PLATFORM(ext_safari, ext_android_cb, ios)
||example.org^
```

#### `NOT_VALIDATE`

This hint is used to skip validation of the rule. It is useful for rules for which support has not yet been added to the filters compiler, or for rules that are incorrectly discarded.

**If you want to add a rule that should not be validated, use the `NOT_VALIDATE` hint:**

```adblock
!+ NOT_VALIDATE
||example.org^$newmodifier
```

#### `NOT_CONVERT`

This hint disables conversion of the next rule to AdGuard syntax. It applies only to the rule directly after the hint. The rule is passed to the output as-is, so it must already be written in the syntax that the target product understands.

Such a rule is not validated either: the compiler only logs a warning that it was kept as-is.

Use `NOT_CONVERT` for rules that are valid but use something the current compiler version does not know yet, e.g. a new scriptlet. Without the hint, such a rule may be converted incorrectly or discarded. If conversion is fine and only validation has to be skipped, use `NOT_VALIDATE` instead.

```adblock
!+ NOT_CONVERT
example.org#%#//scriptlet('new-scriptlet', 'arg')
```

## How to debug filtering rules

It may be possible to create simple filtering rules "in your head" but for anything even slightly more complicated you will need additional tools to debug and iterate them. There are tools to assist you with that. You can use DevTools in Chrome and its analogs in other browsers but most AdGuard products provide another one — Filtering log.

### Filtering log

Filtering log is an advanced tool that will be helpful mostly to filter developers. It lists all web requests that pass through AdGuard, gives you exhaustive information on each of them, offers multiple sorting options, and has other useful features.

Depending on which AdGuard product you are using, Filtering log can be located in different places.

- In **AdGuard for Windows**, you can find it in the *Ad Blocker* tab or via the tray menu
- In **AdGuard for Mac**, it is located in *Settings → Advanced → Filtering log*
- In **AdGuard for Android**, you can find it under *Statistics → Recent activity*. *Recent activity* can also be accessed from the *Assistant*
- In **AdGuard Browser Extension**, it is accessible from the *Miscellaneous* settings tab or by right-clicking the extension icon. Only Chromium- and Firefox-based web browsers show applied **element hiding rules** (including CSS, ExtCSS) and **JS rules and scriptlets** in their Filtering logs

:::note

In **AdGuard for iOS** and **AdGuard Mini for Mac**, Filtering log does not exist because of the way content blockers are implemented in Safari. AdGuard does not see the web requests and therefore cannot display them.

:::

### Selectors debugging mode {#selectors-debug-mode}

Sometimes, you might need to check the performance of a given selector or a stylesheet. In order to do it without interacting with JavaScript directly, you can use a special `debug` style property. When `ExtendedCss` meets this property, it enables the debugging mode either for a single selector or for all selectors, depending on the `debug` value.

Open the browser console while on a web page to see the timing statistics for selector(s) that were applied there. Debugging mode displays the following stats as object where each of the debugged selectors are keys, and value is an object with such properties:

**Always printed:**

- `selectorParsed` — text of the parsed selector, may differ from the input one
- `timings` — list of DOM nodes matched by the selector
    - `appliesCount` — total number of times that the selector has been applied on the page
    - `appliesTimings` — time that it took to apply the selector on the page, for each of the instances that it has been applied (in milliseconds)
    - `meanTiming` — mean time that it took to apply the selector on the page
    - `standardDeviation` — standard deviation
    - `timingsSum` — total time it took to apply the selector on the page across all instances

**Printed only for remove pseudos:**

- `removed` — flag to signal if elements were removed

**Printed if elements are not removed:**

- `matchedElements` — list of DOM nodes matched by the selector
- `styleApplied` — parsed rule style declaration related to the selector

**Eksempler**

**Debugging a single selector:**

When the value of the `debug` property is `true`, only information about this selector will be shown in the browser console.

```adblock
#$?#.banner { display: none; debug: true; }
```

**Enabling global debug:**

When the value of the `debug` property is `global`, the console will display information about all extended CSS selectors that have matches on the current page, for all the rules from any of the enabled filters.

```adblock
#$?#.banner { display: none; debug: global; }
```

**Testing extended selectors without AdGuard**

ExtendedCss can be executed on any page without using any AdGuard product. In order to do that you should copy and execute the following code in a browser console:

```js
!function(e,t,d){C=e.createElement(t),C.src=d,C.onload=function(){alert("ExtendedCss loaded successfully")},s=e.getElementsByTagName(t)[0],s?s.parentNode.insertBefore(C,s):(h=e.getElementsByTagName("head")[0],h.appendChild(C))}(document,"script","https://AdguardTeam.github.io/ExtendedCss/extended-css.min.js");
```

Alternatively, install the [ExtendedCssDebugger userscript](https://github.com/AdguardTeam/Userscripts/blob/master/extendedCssDebugger/extended-css.debugger.user.js).

Now you can now use the `ExtendedCss` from global scope, and run its method [`query()`](https://github.com/AdguardTeam/ExtendedCss#extended-css-query) as `Document.querySelectorAll()`.

**Eksempler**

```js
const selector = 'div.block:has(.header:matches-css(after, content: Ads))';

// række af HTMLElements matchende `vælger` skal returneres
ExtendedCss.query(selector);
```

### Debugging scriptlets {#debug-scriptlets}

If you are using AdGuard Browser Extension and want to debug a [scriptlet](#scriptlets) or a [trusted scriptlet](#trusted-scriptlets) rule, you can get additional information by opening the Filtering log. In that case, scriptlets will switch to debug mode and there will be more information in the browser console.

The following scriptlets are especially developed for debug purposes:

- [`debug-current-inline-script`](https://github.com/AdguardTeam/Scriptlets/blob/master/wiki/about-scriptlets.md#debug-current-inline-script)
- [`debug-on-property-read`](https://github.com/AdguardTeam/Scriptlets/blob/master/wiki/about-scriptlets.md#debug-on-property-read)
- [`debug-on-property-write`](https://github.com/AdguardTeam/Scriptlets/blob/master/wiki/about-scriptlets.md#abort-on-property-write)
- [`log-addEventListener`](https://github.com/AdguardTeam/Scriptlets/blob/master/wiki/about-scriptlets.md#log-addEventListener)
- [`log-on-stack-trace`](https://github.com/AdguardTeam/Scriptlets/blob/master/wiki/about-scriptlets.md#log-on-stack-trace)
- [`log-eval`](https://github.com/AdguardTeam/Scriptlets/blob/master/wiki/about-scriptlets.md#log-eval)
- [`log`](https://github.com/AdguardTeam/Scriptlets/blob/master/wiki/about-scriptlets.md#log)

The following scriptlets also may be used for debug purposes:

- [`json-prune`](https://github.com/AdguardTeam/Scriptlets/blob/master/wiki/about-scriptlets.md#json-prune)
- [`prevent-fetch`](https://github.com/AdguardTeam/Scriptlets/blob/master/wiki/about-scriptlets.md#prevent-fetch)
- [`prevent-requestAnimationFrame`](https://github.com/AdguardTeam/Scriptlets/blob/master/wiki/about-scriptlets.md#prevent-requestanimationframe)
- [`prevent-setInterval`](https://github.com/AdguardTeam/Scriptlets/blob/master/wiki/about-scriptlets.md#prevent-setinterval)
- [`prevent-setTimeout`](https://github.com/AdguardTeam/Scriptlets/blob/master/wiki/about-scriptlets.md#prevent-settimeout)
- [`prevent-window-open`](https://github.com/AdguardTeam/Scriptlets/blob/master/wiki/about-scriptlets.md#prevent-window-open) with specified `replacement` parameter
- [`prevent-xhr`](https://github.com/AdguardTeam/Scriptlets/blob/master/wiki/about-scriptlets.md#prevent-xhr)
- [`trusted-replace-fetch-response`](https://github.com/AdguardTeam/Scriptlets/blob/master/wiki/about-trusted-scriptlets.md#trusted-replace-fetch-response)
- [`trusted-replace-xhr-response`](https://github.com/AdguardTeam/Scriptlets/blob/master/wiki/about-trusted-scriptlets.md#trusted-replace-xhr-response)

## Compatibility tables legend {#compatibility-tables-legend}

### Product shortcuts {#what-product}

1. `CoreLibs apps` — [AdGuard for Windows](/adguard-for-windows/), [AdGuard for Mac](/adguard-for-mac/features/main), [AdGuard for Android](/adguard-for-android/features/protection/ad-blocking), and [AdGuard for Linux](/adguard-for-linux)
1. `AdGuard for Chromium` — [AdGuard Browser Extension](/adguard-browser-extension/availability) for Chrome and other Chromium-based browsers such as Microsoft Edge and Opera
1. `AdGuard for Chromium MV3` — MV3 versions of [AdGuard Browser Extension](/adguard-browser-extension/mv3-version) for Chrome, Microsoft Edge, and Opera
1. `AdGuard for Firefox` — [AdGuard Browser Extension](/adguard-browser-extension/availability) for Firefox
1. `AdGuard for iOS` — [AdGuard for iOS](/adguard-for-ios/features/safari-protection) and AdGuard Pro for iOS (for mobile Safari browser)
1. `AdGuard Mini for Mac` — [AdGuard for desktop Safari browser](/adguard-mini-for-mac)
1. `AdGuard Mini for Android` — [AdGuard Mini for Android](/adguard-mini-for-android/adguard-mini-for-android.md) for Android mobile browsers: Samsung Internet and Yandex Browser

### Compatibility shortcuts {#what-compatibility}

:::note

- ✅ — fuldt understøttet
- ✅ * — understøttet, men pålideligheden kan variere, eller begrænsninger kan forekomme; tjek modifikatorbeskrivelsen for flere detaljer
- 🧩 — may already be implemented in nightly or beta versions but is not yet supported in release versions
- ⏳ — funktion, der er planlagt implementeret, men som endnu ikke er tilgængelig i noget produkt
- ❌ — uunderstøttet
- 👎 — udfaset; dog stadig understøttet, men fjernes på et tidspunkt
- 🚫 — fjernet og ikke længere understøttet

:::

[popup-in-mv3]: https://github.com/AdguardTeam/tsurlfilter/tree/master/packages/dnr-converter/src/examples/README.md#basic_modifiers__$popup

[Sec-Fetch-Dest-headeren]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Sec-Fetch-Dest

[jsinject-in-mv3]: https://github.com/AdguardTeam/tsurlfilter/tree/master/packages/dnr-converter/src/examples/README.md#exception_rules_modifiers__$jsinject

[jsinject-in-mv3]: https://github.com/AdguardTeam/tsurlfilter/tree/master/packages/dnr-converter/src/examples/README.md#exception_rules_modifiers__$jsinject

[badfilter-in-mv3]: https://github.com/AdguardTeam/tsurlfilter/tree/master/packages/dnr-converter/src/examples/README.md#mv3_specific_limitations__$badfilter

[native-has]: https://developer.mozilla.org/docs/Web/CSS/:has
[safari-16.4]: https://www.webkit.org/blog/13966/webkit-features-in-safari-16-4/
[webkit-250609]: https://bugs.webkit.org/show_bug.cgi?id=250609

[cl-apps]: #what-product "AdGuard til Windows, Mac, Linux, Android"
[ext-chr]: #what-product "AdGuard Browser Extension til Chrome og andre Chromium-baserede webbrowsere"
[ext-chr]: #what-product "AdGuard Browser Extension for Chrome and other Chromium-based browsers"
[ext-mv3]: #what-product "MV3-versioner af AdGuard Browser Extension til Chrome, Microsoft Edge og Opera"
[ext-mv3]: #what-product "MV3 versions of AdGuard Browser Extension for Chrome, Microsoft Edge, and Opera"
[ext-mv3]: #what-product "MV3 versions of AdGuard Browser Extension for Chrome, Microsoft Edge, and Opera"
[ext-ff]: #what-product "AdGuard Browserudvidelse til Firefox"
[ext-ff]: #what-product "AdGuard Browser Extension for Firefox"
[ios-app]: #what-product "AdGuard til iOS og AdGuard til iOS Pro"
[ios-app]: #what-product "AdGuard for iOS and AdGuard Pro for iOS"
[mini-mac]: #what-product "AdGuard Mini til Mac"
[mini-mac]: #what-product "AdGuard Mini for Mac"
[mini-android]: #what-product "AdGuard Mini til Android"
[mini-android]: #what-product "AdGuard Mini for Android"

[gh-filters-downloader]: https://github.com/AdguardTeam/FiltersDownloader
[FiltersRegistry]: https://github.com/AdguardTeam/FiltersRegistry
[CoreLibs]: https://adguard.com/en/blog/introducing-corelibs.html
[CoreLins]: https://adguard.com/en/blog/introducing-corelibs.html
[TSUrlFilter]: https://github.com/AdguardTeam/tsurlfilter/tree/master/packages/tsurlfilter#tsurlfilter
[TSWebExtension]: https://github.com/AdguardTeam/tsurlfilter/tree/master/packages/tswebextension#tswebextension
