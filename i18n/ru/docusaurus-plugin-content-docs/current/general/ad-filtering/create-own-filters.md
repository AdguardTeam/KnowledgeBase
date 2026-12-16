---
title: Как составлять свои фильтры
sidebar_position: 5
toc_min_heading_level: 2
toc_max_heading_level: 4
---

:::info

В этой статье мы рассказываем, как писать пользовательские правила фильтрации для использования в продуктах AdGuard. Чтобы проверить правила, [скачайте приложение AdGuard](https://agrd.io/download-kb-adblock)

:::

Фильтр — это набор правил фильтрации рекламного контента (баннеров, всплывающих окон и тому подобного). В AdGuard есть список базовых фильтров, созданных нашей командой. Они постоянно дорабатываются и дополняются, и, как мы надеемся, удовлетворяют требованиям большинства пользователей.

В то же время AdGuard позволяет создавать пользовательские фильтры, используя те же типы правил, что и в наших фильтрах.

Для описания синтаксиса правил мы используем [Augmented BNF for Syntax Specifications](https://tools.ietf.org/html/rfc5234), но не всегда строго следуем этой спецификации.

:::info

Синтаксис правил AdGuard изначально основан на синтаксисе правил Adblock Plus. Позже мы расширили его новыми типами правил для лучшей фильтрации рекламы. Часть информации в этой статье об общих для ABP и AdGuard типах правил взята [из руководства Adblock Plus по написанию фильтров](https://adblockplus.org/en/filters).

:::

## Комментарии

Любая строка, начинающаяся с восклицательного знака, является комментарием. В списке правил она подсвечивается серым цветом. AdGuard будет игнорировать эту строку, так что можете спокойно писать там всё, что хотите. Комментарии обычно размещаются над правилами и описывают то, что они делают.

Например:

```adblock
! Это комментарий. Под этой строкой находится правило фильтрации.
||example.org^
```

## Примеры

### Блокировка по имени домена

![Блокировка по имени домена](https://cdn.adtidy.org/content/kb/ad_blocker/general/0_blocking_domain.svg)

**Это правило блокирует:**

- `https://example.org/ad1.gif`
- `https://subdomain.example.org/ad1.gif`
- `https://ads.example.org:8000/`

**Это правило не блокирует:**

- `https://ads.example.org.us/ad1.gif`
- `https://example.com/redirect/https://ads.example.org/`

По умолчанию такие правила не действуют для запросов документов. Это означает, что правило `||example.org^` будет блокировать запрос к `example.org`, когда вы попытаетесь перейти на этот домен с другого сайта, но если вы введёте `example.org` в адресную строку и попытаетесь перейти на него, сайт откроется. Чтобы заблокировать запрос документа, нужно использовать правило [с модификатором`$document`:](#document-modifier) `||example.org^$document`.

### Блокировка конкретного адреса

![Блокировка конкретного адреса](https://cdn.adtidy.org/content/kb/ad_blocker/general/1_exact_address.svg)

**Это правило блокирует:**

- `https://example.org/`

**Это правило не блокирует:**

- `https://example.org/banner/img`

### Модификаторы базовых правил {#basic-rule-modifiers-examples}

Правила фильтрации поддерживают множество модификаторов, которые позволяют вам точно настраивать поведение правила. Вот пример правила с некоторыми простыми модификаторами.

![Модификаторы базовых правил](https://cdn.adtidy.org/content/kb/ad_blocker/general/2_basic_rule_options.svg)

**Это правило блокирует:**

- `https://example.org/script.js` if this script is loaded from `example.com`.

**Это правило не блокирует:**

- `https://example.org/script.js` если этот скрипт загружен с `example.org`.
- `https://example.org/banner.png` потому что это не скрипт.

### Разблокировка адреса

![Разблокировка адреса](https://cdn.adtidy.org/content/kb/ad_blocker/general/3_basic_exception.svg)

**Это правило разблокирует:**

- `https://example.org/banner.png` even if there is a blocking rule for this address.

Правила блокировки с модификатором [`$important`](#important-modifier) приоритетнее, чем обычные правила разблокировки.

### Разблокировка всего сайта

![Разблокировка всего сайта](https://cdn.adtidy.org/content/kb/ad_blocker/general/4_unblock_entire_website.svg)

**Это правило разблокирует**

- Оно отключает все косметические правила на `example.com`.
- Оно блокирует все запросы, отправленные с этого сайта, даже если есть правила блокировки, соответствующие этим запросам.

### Косметические правила

![Косметические правила](https://cdn.adtidy.org/content/kb/ad_blocker/general/5_cosmetic_rules.svg)

Косметические правила применяются с использованием CSS — специального языка программирования, который понимает каждый браузер. В основном, он добавляет новый стиль CSS на сайт, цель которого — скрыть определённые элементы. Вы можете [узнать больше о CSS](https://developer.mozilla.org/en-US/docs/Learn/CSS/Introduction_to_CSS/Selectors) в целом.

AdGuard [расширяет возможности CSS](#extended-css-selectors) и позволяет разработчикам фильтров решать гораздо более сложные задачи. Но чтобы использовать эти расширенные правила, вы должны хорошо понимать, что такое CSS.

**Популярные CSS-селекторы**

| Имя                          | CSS-селектор                      | Описание                                                                                                                                                                                                            |
| ---------------------------- | --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Селектор ID                  | `#banners`                        | Выбирает все элементы, `id` которых равен `banners`.<br/>![Селектор ID](https://cdn.adtidy.org/public/Adguard/kb/en/rules_syntax/css_id_selector.png)                                                         |
| Селектор класса              | `.banners`                        | Выбирает все элементы с атрибутом `class`, содержащие `banners`.<br/>![Селектор класса](https://cdn.adtidy.org/public/Adguard/kb/en/rules_syntax/css_class_selector.png)                                      |
| Селектор атрибута            | `div[class="banners"]`            | Соответствует всем `div` элементам с атрибутом `class `, **равным** `banners`.<br/>![Селектор атрибута](https://cdn.adtidy.org/public/Adguard/kb/en/rules_syntax/css_class_attr.png)                          |
| Селектор вхождения подстроки | `div[class^="advert1"]`           | Выбирает все `div`-элементы, атрибут `class` которых **начинается** с `advert1`.<br/>![Селектор вхождения подстроки](https://cdn.adtidy.org/public/Adguard/kb/en/rules_syntax/css_class_attr_start.png)       |
| Селектор вхождения подстроки | `div[class$="banners_ads"]`       | Выбирает все `div`-элементы, атрибут `class` которых **заканчивается** на `banners_ads`.<br/>![Селектор вхождения подстроки](https://cdn.adtidy.org/public/Adguard/kb/en/rules_syntax/css_class_attr_end.png) |
| Селектор вхождения подстроки | `a[href^="https://example.com/"]` | Matches all links that are loaded from `https://example.com/` domain.<br/>![Селектор вхождения подстроки](https://cdn.adtidy.org/public/Adguard/kb/en/rules_syntax/css_attr_start.png)                        |
| Селектор атрибута            | `a[href="https://example.com/"]`  | Matches all links to **exactly** the `https://example.com/` address.<br/>![Селектор атрибута](https://cdn.adtidy.org/public/Adguard/kb/en/rules_syntax/css_attr_equal.png)                                    |

## Ограничения и запреты

### Доверенные фильтры {#trusted-filters}

Некоторые правила можно использовать только в доверенных фильтрах. В эту категорию входят:

- Списки фильтров, [созданные командой AdGuard](../adguard-filters)
- Пользовательские списки фильтров, помеченные как `trusted` (доверенные)
- Пользовательские правила
- pre-approved third-party filter lists available in the *Filters* tab.

### AdGuard Mini for Android

AdGuard Content Blocker — это расширение для браузеров Samsung и Яндекс, которое можно установить из Google Play. Его не следует путать с полнофункциональным AdGuard для Android, который можно загрузить только с [нашего сайта](https://adguard.com/adguard-android/overview.html). К сожалению, возможности AdGuard Content Blocker ограничены тем, что позволяют браузеры, а они поддерживают только старый синтаксис фильтров Adblock Plus:

- Базовые правила блокировки со следующими модификаторами: `$domain`, `$third-party` и [модификаторы типа контента](#content-type-modifiers).
- Базовые правила исключения со следующими модификаторами: `$document`, `$elemhide`.
- Базовые правила скрытия элементов [](#cosmetic-elemhide-rules) без поддержки расширенного CSS.

Из-за указанных выше ограничений AdGuard Content Blocker не будет упоминаться в примечаниях по совместимости.

### SafariConverterLib {#safari-converter-lib}

Конвертер Safari стремится поддерживать синтаксис правил фильтрации AdGuard, насколько это возможно, но всё же существуют ограничения и недостатки, которые трудно преодолеть.

#### Базовые (сетевые) правила

Конвертер Safari поддерживает значительное подмножество [базовых правил](#basic-rules) и, безусловно, самые важные их типы.

##### Поддержка с ограничениями {#safari-converter--basic--supported-with-limitations}

- [Правила регулярных выражений](#regexp-support) ограничены подмножеством регулярных выражений, которые [поддерживаются Safari](https://developer.apple.com/documentation/safariservices/creating-a-content-blocker#Capture-URLs-by-pattern).

- `$domain` - [модификатор домена](#domain-modifier) поддерживается с несколькими ограничениями:

    - Невозможно смешивать разрешённые и запрещённые домены (например, `$domain=example.org|~sub.example.org`). Пожалуйста, проголосуйте за [запрос на добавление функции](https://bugs.webkit.org/show_bug.cgi?id=226076) в WebKit, чтобы снять это ограничение.
    - «Любой TLD» (т.е. `domain.*`) поддерживается не полностью. В текущей реализации конвертер просто заменяет `.*` на 100 самых популярных TLD. Эта реализация будет улучшена [в будущем](https://github.com/AdguardTeam/SafariConverterLib/issues/20#issuecomment-2532818732).
    - Использование регулярных выражений в `$domain` не поддерживается, но это также будет улучшено [в будущем](https://github.com/AdguardTeam/SafariConverterLib/issues/20#issuecomment-2532818732).

- `$denyallow` — этот модификатор поддерживается через преобразование правила `$denyallow` в набор правил (одно блокирующее правило + несколько разблокирующих).

  Из-за этого ограничения `$denyallow` разрешено использовать только когда у правила также есть модификатор `$domain`.

    - Общее правило `*$denyallow=x.com,image,domain=a.com` будет конвертировано в:

    ```adblock
    *$image,domain=a.com
    @@||x.com$image,domain=a.com
    ```

    - Правило `/banner.png$image,denyallow=test1.com|test2.com,domain=example.org` будет конвертировано в:

    ```adblock
    /banner.png$image,domain=example.org
    @@||test1.com/banner.png$image,domain=example.org
    @@||test1.com/*/banner.png$image,domain=example.org
    @@||test2.com/banner.png$image,domain=example.org
    @@||test2.com/*/banner.png$image,domain=example.org
    ```

    - Правило без `$domain` **не поддерживается**: `$denyallow=a.com|b.com`.

- `$popup` — правила всплывающих окон поддерживаются, но они по сути такие же, как и правила блокировки `$document`, и не попытаются закрыть вкладку.

- Правила исключений (`@@`) отключают косметическую фильтрацию на соответствующих доменах.

  Правила исключений в Safari зависят от типа правила `ignore-previous-rules`, поэтому для их работы мы должны расставить правила в определённом порядке. Правила исключений без модификаторов размещаются в конце списка и, следовательно, они отключают не только блокировку URL, но и косметические правила.

  Это ограничение может быть снято, если будет реализована [#70](https://github.com/AdguardTeam/SafariConverterLib/issues/70).

- `$urlblock`, `$genericblock` по сути то же самое, что и `$document`, т.е. оно отключает все виды фильтрации на сайтах.

  Эти ограничения могут быть сняты, когда [#69](https://github.com/AdguardTeam/SafariConverterLib/issues/69) и [#71](https://github.com/AdguardTeam/SafariConverterLib/issues/71) будут реализованы.

- `$content` не имеет смысла в случае Safari, поскольку правила HTML-фильтрации не поддерживаются, поэтому оно используется только для совместимости. Правила с модификатором `$content` ограничиваются типом `document`.

- `$specifichide` реализован путём сканирования существующих правил скрытия элементов и удаления целевого домена из их `if-domain`-массива.

    - Правила `$specifichide` ДОЛЖНЫ таргетироваться на домен, т.е. быть такими: `||example.org^$specifichide`. Правила с более специфичными шаблонами будут отклонены, т.е. `||example.org/path$specifichide` не будут поддерживаться.
    - Правила `$specifichide` охватывают только правила, таргетированные на тот же домен, что и само правило, поддомены игнорируются. Т.е. правило `@@||example.org^$specifichide` отключит `example.org##.banner`, но проигнорирует `sub.example.org##.banner`. Это ограничение может быть снято, если будет реализована [#72](https://github.com/AdguardTeam/SafariConverterLib/issues/72).

- Модификаторы `urlblock`, `genericblock`, `generichide`, `elemhide`, `specifichide` и `jsinject` могут использоваться только в качестве единственного модификатора в правиле. Это ограничение может быть снято в будущем: [#73](https://github.com/AdguardTeam/SafariConverterLib/issues/73).

- `$websocket` (полностью поддерживается начиная с Safari 15).

- `$ping` (полностью поддерживается начиная с Safari 14).

##### Не поддерживается

- `$app`
- `$header`
- `$method`
- `$strict-first-party` (будет поддерживаться в будущем: [#64](https://github.com/AdguardTeam/SafariConverterLib/issues/64))
- `$strict-third-party` (будет поддерживаться в будущем: [#65](https://github.com/AdguardTeam/SafariConverterLib/issues/65))
- `$to` (будет поддерживаться в будущем: [#60](https://github.com/AdguardTeam/SafariConverterLib/issues/60))
- `$extension`
- `$stealth`
- `$cookie` (частичная поддержка в будущем: [#54](https://github.com/AdguardTeam/SafariConverterLib/issues/54))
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

#### Косметические правила {#cosmetic-rules-safari-limitations}

Конвертер Safari поддерживает большинство [косметических правил](#cosmetic-rules), хотя поддерживаются только правила сокрытия элементов с базовыми CSS-селекторами нативно через блокировку контента Safari, все остальные необходимо интерпретировать с помощью дополнительного расширения.

##### Ограничения косметических правил

- Ограничения для указания доменов такие же, как и у модификатора базовых правил `$domain`.

- [Небазовые модификаторы правил](#non-basic-rules-modifiers) поддерживаются с некоторыми ограничениями:

    - `$domain` — те же ограничения, что и везде.
    - `$path` — поддерживается, но если вы используете регулярные выражения, они будут ограничены подмножеством регулярных выражений, которые [поддерживаются Safari](https://developer.apple.com/documentation/safariservices/creating-a-content-blocker#Capture-URLs-by-pattern).
    - `$url` — будет поддерживаться в будущем: [#68](https://github.com/AdguardTeam/SafariConverterLib/issues/68)

#### Правила скриптов/скриптлетов

Safari Converter полностью поддерживает как [правила скриптов](#javascript-rules), так и [правила скриптлетов](#scriptlets). Однако эти правила могут быть интерпретированы только отдельным расширением.

:::warning

Правила скриптлетов **очень важно** запускать как можно раньше после загрузки страницы. Причина в том, что они должны быть запущены раньше, чем скрипты страницы. К сожалению, в Safari всегда будет небольшая задержка, которая может снизить качество блокировки.

:::

#### Правила фильтрации HTML {#html-filtering-rules-safari-limitations}

[Правила HTML-фильтрации](#html-filtering-rules) **не поддерживаются** и не будут поддерживаться в будущем. К сожалению, Safari не предоставляет необходимых технических возможностей для их реализации.

## Базовые правила

Самые простые правила — это так называемые *Базовые правила*. Они используются для блокировки запросов к определённым URL-адресам. Либо, при наличии специального маркера @@ в начале правила, для разблокировки запроса. Основной принцип для этого типа правил достаточно прост: необходимо указать адрес и дополнительные параметры, которые ограничивают или расширяют область действия правила.

:::note Подзапросы

Базовые правила, блокирующие запросы, применяются только к **подзапросам**. Это означает, что они не будут блокировать загрузку страницы, если это не будет явно указано с помощью модификатора `$document`.

:::

:::note Статус ответа

Браузер определяет заблокированный подзапрос как выполненный с ошибкой.

:::

:::note Длина правила

Правила короче 4 символов считаются некорректными и игнорируются.

:::

### Синтаксис базовых правил {#basic-rules-syntax}

```text
      rule = ["@@"] pattern [ "$" modifiers ]
modifiers = [modifier0, modifier1[, ...[, modifierN]]]
```

- **`pattern`** — маска адреса. URL каждого запроса сопоставляется с этой маской. В шаблоне также можно использовать специальные символы, описанные [ниже](#basic-rules-special-characters). Обратите внимание, что AdGuard обрезает URL до 4096 символов, чтобы ускорить сопоставление и избежать проблем с длинными URL.
- **`@@`** — маркер, который используется в правилах исключения. С такого маркера должны начинаться правила, отключающие фильтрацию для запроса.
- **`modifiers`** — параметры, используемые для «уточнения»‎ базового правила. Некоторые параметры ограничивают область действия правила, а некоторые могут полностью изменить принцип его работы.

### Специальные символы {#basic-rules-special-characters}

- **`*`** — wildcard-символ. Используется, чтобы обозначить любой набор символов. Это может быть как пустая строка, так и строка любой длины.
- **`||`** — указание на применение правила к указанному домену и его поддоменам. Этот специальный символ позволяет не указывать конкретный протокол и поддомен в маске адреса. It means that `||` stands for `https://*.`, `https://*.`, `ws://*.`, `wss://*.` at once.
- **`^`** — указатель для разделительного символа. Разделителем может быть любой символ кроме буквы, цифры и следующих символов: `_` `-` `.` `%`. Например, в адресе `http:`**`//`**`example.com`**`/?`**`t=1`**`&`**`t2=t3` жирным выделены разделительные символы. Конец адреса также принимается в качестве разделителя.
- **`|`** — указатель на начало или конец адреса. Значение зависит от расположения символов в маске. For example, a rule `swf|` corresponds to `https://example.com/annoyingflash.swf` , but not to `https://example.com/swf/index.html`. `|https://example.org` corresponds to `https://example.org`, but not to `https://domain.com?url=https://example.org`.

:::note

`|`, `||`, `^` можно использовать только в правилах, содержащих шаблон URL. Например, `||example.com##.advert` неверно и будет проигнорировано блокировщиком.

:::

:::note Визуальное представление

Рекомендуем также прочитать [шпаргалку по фильтрам от Adblock Plus](https://adblockplus.org/filter-cheatsheet#blocking), чтобы лучше понять, как строятся такие правила.

:::

### Поддержка регулярных выражений {#regexp-support}

Если вы хотите добиться ещё большей гибкости при составлении правил, вы можете использовать [регулярные выражения](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions) вместо упрощённой маски со специальными символами, которая используется по умолчанию.

:::caution Производительность

Такие правила работают медленнее обычных, поэтому рекомендуется избегать их или хотя бы ограничивать их область действия конкретными доменами.

:::

Чтобы блокировщик определил, что вы хотите использовать регулярное выражение, необходимо, чтобы `pattern` имел особый вид:

```text
pattern = "/" regexp "/"
```

Например, правило `/banner\d+/$third-party` применит регулярное выражение `banner\d+` ко всем сторонним запросам. Правила-исключения с использованием регулярных выражений выглядят вот так: `@@/banner\d+/`.

:::info Совместимость

AdGuard для Safari и AdGuard для iOS не полностью поддерживают регулярные выражения в силу ограничений [Content Blocking API](https://webkit.org/blog/3476/content-blockers-first-look/) (см. раздел The Regular expression format).

:::

### Поддержка wildcard для доменов верхнего уровня (TLD) {#wildcard-for-tld}

Wildcard-символы поддерживаются для TLD-доменов в шаблонах [косметических правил](#cosmetic-rules), правил [HTML-фильтрации](#html-filtering-rules) и [JavaScript](#javascript-rules).

Для косметических правил, например, `example.*##.banner`, несколько доменов будут сопоставлены благодаря части `.*`, т.е. `example.com`, `sub.example.net`, `example.co.uk` и т. д.

При составлении базовых правил вы можете использовать wildcard-символ для TLD только вместе с [модификатором `$domain`](#domain-modifier). Например, `||*/banners/*$image,domain=example.*`.

:::info Совместимость

В AdGuard для Windows, Mac и Android и в браузерном расширении AdGuard правила с подстановочным знаком `.*` соответствуют [любому публичному суффиксу (или eTLD)](https://publicsuffix.org/list/). Но для AdGuard для Safari и iOS [поддерживаемый список доменов верхнего уровня](https://github.com/AdguardTeam/SafariConverterLib/blob/v2.0.31/Sources/ContentBlockerConverter/Compiler/BlockerEntryFactory.swift#L44) ограничен из-за ограничений Safari.

:::

Правила с wildcard для доменов верхнего уровня не поддерживаются в AdGuard Content Blocker.

### Примеры базовых правил

- `||example.com/ads/*` — a simple rule, which corresponds to addresses like `https://example.com/ads/banner.jpg` and even `https://subdomain.example.com/ads/otherbanner.jpg`.

- `||example.org^$third-party` — правило, которое блокирует сторонние запросы к домену `example.org` и его поддоменам.

- `@@||example.com$document ` — наиболее общее правило-исключение. Такое правило полностью отключает фильтрацию на домене `example.com` и всех его поддоменах. Существует ряд модификаторов, которые можно использовать в правилах исключений. Более подробно о правилах-исключениях и параметрах, которые могут в таких правилах использоваться, написано [ниже](#exception-modifiers).

### Модификаторы базовых правил

- [Базовые модификаторы](#basic-rules-basic-modifiers)
- [Модификаторы типа контента](#content-type-modifiers)
- [Модификаторы правил-исключений](#exception-modifiers)

:::note

Возможности, описанные в этом разделе, предназначены для опытных пользователей. Они расширяют возможности «Общих правил», но для их применения необходимо представлять, как работает браузер.

:::

Вы можете изменить поведение «общего правила», используя дополнительные модификаторы. Список этих параметров располагается в конце правила за знаком доллара `$` и разделяется запятыми.

Пример:

```adblock
||domain.com^$popup,third-party
```

### Базовые модификаторы {#basic-rules-basic-modifiers}

Приведённые ниже модификаторы самые простые и часто применяемые. В основном, они просто ограничивают сферу применения правила.

<!-- Please keep them sorted -->

| Модификатор \ Продукты                             |    [Приложения CoreLibs][cl-apps]     |    [AdGuard для Chromium][ext-chr]     |   [AdGuard для Chrome MV3][ext-mv3]    |     [AdGuard для Firefox][ext-ff]      |       [AdGuard для iOS][ios-app]       |    [AdGuard Mini for Mac][mini-mac]    | [AdGuard Mini for Android][mini-android] |
| --------------------------------------------------- |:-------------------------------------:|:--------------------------------------:|:--------------------------------------:|:--------------------------------------:|:--------------------------------------:|:--------------------------------------:|:----------------------------------------:|
| [$app](#app-modifier)                               |                   ✅                   |                   ❌                    |                   ❌                    |                   ❌                    |                   ❌                    |                   ❌                    |                    ❌                     |
| [$denyallow](#denyallow-modifier)                   |                   ✅                   |                   ✅                    |                   ✅                    |                   ✅                    |                   ❌                    |                   ✅                    |                    ❌                     |
| [$domain](#domain-modifier)                         |                   ✅                   |                   ✅                    | ✅ [*[1]](#domain-modifier-limitations) |                   ✅                    | ✅ [*[1]](#domain-modifier-limitations) | ✅ [*[1]](#domain-modifier-limitations) |                    ✅                     |
| [$header](#header-modifier)                         |                   ✅                   | ✅ [*[2]](#header-modifier-limitations) | ✅ [*[2]](#header-modifier-limitations) | ✅ [*[2]](#header-modifier-limitations) |                   ❌                    |                   ❌                    |                    ❌                     |
| [$important](#important-modifier)                   |                   ✅                   |                   ✅                    |                   ✅                    |                   ✅                    |                   ✅                    |                   ✅                    |                    ❌                     |
| [$match-case](#match-case-modifier)                 |                   ✅                   |                   ✅                    |                   ✅                    |                   ✅                    |                   ✅                    |                   ✅                    |                    ✅                     |
| [$method](#method-modifier)                         |                   ✅                   |                   ✅                    |                   ✅                    |                   ✅                    |  [*[2]](#method-modifier-limitations)  |  [*[2]](#method-modifier-limitations)  |                    ❌                     |
| [$popup](#popup-modifier)                           | ✅ [*[3]](#popup-modifier-limitations) |                   ✅                    | ✅ [*[3]](#popup-modifier-limitations)  |                   ✅                    | ✅ [*[3]](#popup-modifier-limitations)  | ✅ [*[3]](#popup-modifier-limitations)  |                    ❌                     |
| [$strict-first-party](#strict-first-party-modifier) |                   ✅                   |                   ❌                    |                   ❌                    |                   ❌                    |                   ❌                    |                   ❌                    |                    ❌                     |
| [$strict-third-party](#strict-third-party-modifier) |                   ✅                   |                   ❌                    |                   ❌                    |                   ❌                    |                   ❌                    |                   ❌                    |                    ❌                     |
| [$third-party](#third-party-modifier)               |                   ✅                   |                   ✅                    |                   ✅                    |                   ✅                    |                   ✅                    |                   ✅                    |                    ✅                     |
| [$to](#to-modifier)                                 |                   ✅                   |                   ✅                    |                   ✅                    |                   ✅                    |                   ❌                    |                   ❌                    |                    ❌                     |

:::note

- ✅ — полностью поддерживается
- ✅ * — поддерживается, но надёжность может быть разной или могут возникнуть ограничения; ознакомьтесь с описанием модификатора для получения подробной информации
- ❌ — не поддерживается

:::

#### **`$app`** {#app-modifier}

Этот модификатор ограничивает действие правила до конкретного приложения (или списка приложений). Это может быть не слишком важно для Windows и Mac, но это очень важно для мобильных устройств, где некоторые правила фильтрации должны быть связаны с конкретным приложением.

- Android — используйте имя пакета приложения, например, `org.example.app`.
- Windows — используйте имя процесса, например, `chrome.exe`.
- Mac — используйте bundle ID или имя процесса, например, `com.google.Chrome`.

На Mac вы можете найти bundle ID или имя процесса интересующего вас приложения в деталях соответствующих запросов в Журнале фильтрации.

**Синтаксис**

Модификатор представляет собой список из одного или нескольких выражений, каждое из которых сопоставляется с приложением определённым образом в зависимости от его типа. Эти выражения разделены символом `|`.

```text
applications = ["~"] entry_0 ["|" ["~"] entry_1 ["|" ["~"]entry_2 ["|" ... ["|" ["~"]entry_N]]]]
entry_i = ( regular_app / wildcard_app / regexp )
```

- **`regular_app`** — обычное имя приложения (`example.app`). Оно соответствует указанному приложению и сопоставляется лексикографически.
- **`wildcard_app`** — имя приложения, заканчивается подстановочным символом `*`, например `org.example.*` или `com.ad*`. Оно соответствует всем приложениям, имена которых начинаются с указанного префикса. Сопоставляется лексикографически.
- **`regexp`** — регулярное выражение, начинается и заканчивается символом `/`. Работает так же, как и в основных правилах URL, но символы `/`, `$`, `,` и `|` должны быть экранированы с помощью `\`.

**Примеры**

- `||baddomain.com^$app=org.example.app` — правило для блокировки запросов, которые соответствуют указанной маске и отправлены Android-приложением `org.example.app`.
- `||baddomain.com^$app=org.example.app1|org.example.app2` — аналогичное правило, но оно работает как для приложения `org.example.app1`, так и для `org.example.app2`.

Если вы хотите, чтобы правило не применялось к определённым приложениям, начните название приложения с символа `~`.

- `||baddomain.com^$app=~org.example.app` — правило для блокировки запросов, соответствующих указанной маске и отправленных из любого приложения, кроме `org.example.app`.
- `||baddomain.com^$app=~org.example.app1|~org.example.app2` — аналогично, но в исключениях два приложения: `org.example.app1` и `org.example.app2`.

Вы можете использовать подстановочные символы в модификаторе `$app`:

- `||baddomain.com^$app=org.example.*` — применяется ко всем приложениям, чьи имена пакетов начинаются с `org.example.`

Вы можете использовать регулярные выражения в модификаторе `$app`, заключая их в косые черты `/.../`. Это обеспечивает более гибкое сопоставление — например, нацеливание на группу приложений одного издателя или сопоставление сложных шаблонов.

- `||baddomain.com^$app=/org\.example\.[a-z0-9_]+/` — применяется ко всем приложениям, имя пакета которых начинается с `org.example` (например, `org.example.app1`, `org.example.utility`и т. д.).
- `||baddomain.com^$app=/^org\.example\.app\$\|^org\.example\.[ab].*/` — применяется к `org.example.app` и к любому приложению, имя пакета которого начинается с `org.example.a` или `org.example.b`.

Модификатор `$app` поддерживает объединение всех трёх типов записей — простых имён, подстановочных знаков и регулярных выражений — в одном правиле, но не позволяет объединять отрицаемые и неотрицаемые выражения.

- `||example.com^$app=org.example.app|org.example.*|/org\.example\.[a-z]+/` — applies to `org.example.app`, all matching `org.example.*` and `org.example.[a-z]+` apps.

:::caution Ограничения

- Приложения в значении модификатора не могут содержать шаблон внутри строки, например `$app=com.*.music`. Вместо этого используйте регулярное выражение: `$app=/com\..*\.music/`.
- Нельзя сочетать выражения с отрицанием (`~`) и без отрицания в одном и том же модификаторе `$app` — это привело бы к неоднозначности.

:::

:::info Совместимость

- Только AdGuard для Windows, Mac и Android имеют технические возможности для поддержки правил с модификатором `$app`.
- На Windows имя процесса нечувствительно к регистру, начиная с версий AdGuard для Windows [c CoreLibs][] 1.12 или более поздней версии.
- Поддержка регулярных выражений и объединения различных типов записей (простых имён, подстановочных знаков и регулярных выражений) в модификаторе `$app` доступна начиная с CoreLibs версии 1.19 и выше.

:::

#### **`$denyallow`** {#denyallow-modifier}

Модификатор `$denyallow` позволяет избежать создания дополнительных правил, когда требуется отключить то или иное правило для определённых доменов. Модификатор `$denyallow` соответствует только целевым доменам, но не доменам реферера.

Добавление этого модификатора в правило равносильно исключению доменов при помощи паттерна правила либо при помощи добавления дополнительных правил-исключений. Чтобы добавить несколько доменов в одно правило, используйте символ `|` в качестве разделителя.

**Примеры**

Это правило:

```adblock
*$script,domain=a.com|b.com,denyallow=x.com|y.com
```

эквивалентно этому правилу:

```adblock
/^(?!.*(x.com|y.com)).*$/$script,domain=a.com|b.com
```

или комбинации этих трёх:

```adblock
*$script,domain=a.com|b.com
@@||x.com$script,domain=a.com|b.com
@@||y.com$script,domain=a.com|b.com
```

:::caution Ограничения

- Паттерн правила не может указывать на конкретные домены, например, не может начинаться с `||`.
- Домены в значении модификатора не могут быть отменены, например `$denyallow=~x.com`, или иметь подстановочный домен TLD, например `$denyallow=x.*`, или быть регулярным выражением, например `$denyallow=/\.(com\|org)/`.
- `$denyallow` не может использоваться вместе с [`$to`](#to-modifier). Его можно выразить инвертированным `$to`: `$denyallow=a.com|b.com` эквивалентно `$to=~a.com|~b.com`.

Правила, нарушающие эти ограничения, считаются недействительными.

:::

:::info Совместимость

Правила с модификатором `$denyallow` не поддерживаются в AdGuard для iOS, Safari и AdGuard Content Blocker.

:::

#### **`$domain`** {#domain-modifier}

`$domain` ограничивает область действия правила запросами, сделанными **с** указанных доменов и их поддоменов (как указано в HTTP-заголовке [Referer](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Referer)).

**Синтаксис**

Модификатор представляет собой список из одного или нескольких выражений, разделённых символом `|`, каждое из которых сопоставляется с доменом определённым образом в зависимости от его типа (см. ниже).

```text
domains = ["~"] entry_0 ["|" ["~"] entry_1 ["|" ["~"]entry_2 ["|" ... ["|" ["~"]entry_N]]]]
entry_i = ( regular_domain / any_tld_domain / regexp )
```

- **`Regular_domain`** — обычное доменное имя (`domain.com`). Соответствует указанному домену и его поддоменам. Сопоставляется лексикографически.
- **`any_tld_domain`** — доменное имя, оканчивающееся подстановочным знаком в качестве [публичного суффикса](https://publicsuffix.org/learn/), например, для `example.*` это `co.uk` в `example.co.uk`. Соответствует указанному домену и его поддоменам с любым публичным суффиксом. Сопоставляется лексикографически.
- **`regexp`** — регулярное выражение, начинается и заканчивается символом `/`. Паттерн работает так же, как и в основных правилах URL, но символы `/`, `$`, `,` и `|` должны быть экранированы с помощью `\`.

:::info

Правила с модификатором `$domain` в виде `regular_domain` поддерживаются всеми продуктами AdGuard.

:::

**Примеры**

**Просто `$domain`:**

- `||baddomain.com^$domain=example.org` блокирует запросы, которые соответствуют указанной маске и отправлены с домена `example.org` или его поддоменов.
- `||baddomain.com^$domain=example.org|example.com` — такое же правило, но срабатывать оно будет как для домена `example.org`, так и для `example.com`.

Если вы хотите, чтобы правило не применялось к определённым доменам, начните доменное имя со знака `~`.

**`$domain` и инверсия `~`:**

- `||baddomain.com^$domain=example.org` блокирует запросы, которые соответствуют указанной маске и отправлены с домена `example.org` или его поддоменов.
- `||baddomain.com^$domain=example.org|example.com` — такое же правило, но срабатывать оно будет как для домена `example.org`, так и для `example.com`.
- `||baddomain.com^$domain=~example.org` блокирует запросы, которые соответствуют указанной маске и отправлены с любого домена, кроме `example.org` и его поддоменов.
- `||baddomain.com^$domain=example.org|~foo.example.org` блокирует запросы, отправленные с домена `example.org` и всех его поддоменов, кроме `foo.example.org`.
- `||baddomain.com^$domain=/(^\|.+\.)example\.(com\|org)\$/` блокирует запросы, отправляемые с доменов `example.org` и `example.com` и всех их поддоменов.
- `||baddomain.com^$domain=~a.com|~b.*|~/(^\|.+\.)c\.(com\|org)\$/` блокирует запросы, отправленные с любых доменов, кроме `a.com`, `b` с любым публичным суффиксом (`b.com`, `b.co.uk`, и т.д.), `c.com`, `c.org` и их поддоменов.

**Модификатор `$domain`, соответствующий целевому домену:**

В некоторых случаях модификатор `$domain` может соответствовать не только домену источника перехода, но и целевому домену.

This happens when the rule has one of the following modifiers: [`$cookie`](#cookie-modifier), [`$csp`](#csp-modifier), [`$permissions`](#permissions-modifier), [`$removeparam`](#removeparam-modifier).

These modifiers will not be applied if the referrer matches a rule with `$domain` that explicitly excludes the referrer domain, even if the target domain also matches the rule.

**Примеры**

- `*$cookie,domain=example.org|example.com` заблокирует cookies для всех запросов от и к `example.org` и `example.com`.
- `*$document,domain=example.org|example.com` заблокирует все запросы от и к `example.org` и `example.com`.

In the following examples it is implied that requests are sent from `https://example.org/page` (the referrer) and the target URL is `https://targetdomain.com/page`.

- `page$domain=example.org` сработает, так как соответствует рефереру.
- `page$domain=targetdomain.com` will not be matched because it does not match the referrer domain.
- `||*page$domain=targetdomain.com,cookie` сработает, потому что правило содержит модификатор `$cookie`, несмотря на то, что шаблон `||*page` может соответствовать конкретным доменам.
- `page$domain=targetdomain.com|~example.org,cookie` не будет соответствовать условию, поскольку домен источника перехода явно исключён.

##### Ограничения модификатора `$domain` {#domain-modifier-limitations}

:::caution Ограничения

В [AdGuard для Chrome MV3][ext-mv3] записи `regexp` и `any_tld_domain` не поддерживаются.

AdGuard для iOS и AdGuard для Safari поддерживают модификатор `$domain`, но имеют некоторые ограничения. Подробнее об этом написано в разделе [SafariConverterLib](#safari-converter--basic--supported-with-limitations).

Правила с `regexp` в модификаторе `$domain` не поддерживаются в AdGuard для Safari и AdGuard для iOS.

:::

:::info Совместимость

Правила с регулярными выражениями в модификаторе `$domain` поддерживаются в AdGuard для Windows, AdGuard для Mac и AdGuard для Android [с CoreLibs][] версии 1.11 или выше и в Браузерном расширении AdGuard [с TSUrlFilter][] версии 3.0.0 или выше.

В AdGuard для Windows, Mac и Android с [CoreLibs][] 1.12 или более поздней версии вместо модификатора `$domain` можно также использовать `$from`.

:::

#### **`$header`** {#header-modifier}

Модификатор `$header` позволяет сопоставлять HTTP-ответ, имеющий определённый заголовок, с определённым значением (опционально).

**Синтаксис**

```text
$header "=" h_name [":" h_value]
h_value = string / regexp
```

где:

- **`h_name`** (обязательно) — имя HTTP-заголовка. Сопоставляется без учёта регистра символов.
- **`h_value`** (опционально) — выражение для сопоставления значения HTTP-заголовка, может быть одним из:
    - **`string`** — последовательность символов. Лексикографически сопоставляется со значением заголовка;
    - **`regexp`** — регулярное выражение, начинается и заканчивается символом `/`. Паттерн работает так же, как и в основных URL-правилах, но символы `/`, `$` и `,` должны быть экранированы с помощью `\`.

Часть модификатора со значением заголовка `":" h_value` может быть опущена. В этом случае модификатор сопоставляет только имя заголовка.

**Примеры**

- `||example.com^$header=set-cookie:foo` — блокирует запрос, ответ которого содержит заголовок `Set-Cookie` со значением `foo`.
- `||example.com^$header=set-cookie ` блокирует запрос, ответ которого содержит заголовок `Set-Cookie` с любым значением.
- `@@||example.com^$header=set-cookie:/foo\, bar\$/` разблокирует запросы, ответы которых содержат заголовок `Set-Cookie` со значением `foo, bar$`.
- `@@||example.com^$header=set-cookie` разблокирует запрос, ответ которого содержит заголовок `Set-Cookie` с любым значением.

##### Ограничения модификатора `$header` {#header-modifier-limitations}

:::caution Ограничения

1. Модификатор `$header` может быть сопоставлен, только когда заголовки получены. Если запрос блокируется или перенаправляется на более ранней стадии, модификатор не может быть применён.

1. В Браузерном расширении AdGuard модификатор `$header` совместим только с [`$csp`](#csp-modifier), [`$removeheader`](#removeheader-modifier) (только заголовки ответов), [`$important`](#important-modifier), [`$badfilter`](#badfilter-modifier), [`$domain`](#domain-modifier), [`$third-party`](#third-party-modifier), [`$match-case`](#match-case-modifier) и [модификаторы типа контента](#content-type-modifiers), такие как [`$script`](#script-modifier) и [`$stylesheet`](#stylesheet-modifier). Правила с другими модификаторами считаются некорректными и не будут применены.

1. В браузерном расширении AdGuard MV3 регулярные выражения в значениях модификатора `$header` не поддерживаются.

:::

:::info Совместимость

Правила с модификатором `$header` поддерживаются в AdGuard для Windows, AdGuard для Mac, AdGuard для Android и AdGuard для Linux с [CoreLibs][] версии 1.11 или выше и в Браузерном расширении AdGuard c [TSUrlFilter][] версии 3.0.0 или выше.

:::

#### **`$important`** {#important-modifier}

Модификатор `$important`, применённый к правилу, повышает его приоритет по сравнению с правилами без такого модификатора. Это относится даже к базовым правилам исключений.

Перейдите [к приоритетам правил](#rule-priorities) для более подробной информации.

**Примеры**

```adblock
! блокирующее правило заблокирует все запросы, несмотря на правило-исключение
||example.org^$important
@@||example.org^
```

```adblock
! если правило-исключение тоже содержит модификатор `$important`, его приоритет будет выше, и запросы не будут заблокированы
||example.org^$important
@@||example.org^$important
```

#### **`$match-case`** {#match-case-modifier}

Этот модификатор определяет правило, которое применяется только к адресам с совпадением регистра символов. По умолчанию регистр символов не учитывается.

**Примеры**

- `*/BannerAd.gif$match-case` — this rule will block `https://example.com/BannerAd.gif`, but not `https://example.com/bannerad.gif`.

:::info Совместимость

Правила с `$match-case` поддерживаются в AdGuard для iOS и AdGuard для Safari с SafariConverterLib версии 2.0.43 или выше.

Все остальные продукты уже поддерживают этот модификатор.

:::

#### **`$method`** {#method-modifier}

Этот модификатор ограничивает область действия правила запросами, использующими указанный набор методов HTTP. Допускается инверсия (~). Методы должны быть указаны строчными буквами, но сопоставляются они без учёта регистра. Чтобы добавить несколько методов в одно правило, используйте в качестве разделителя вертикальную черту `|`.

**Примеры**

- `||evil.com^$method=get|head` блокирует только запросы GET и HEAD к `evil.com`.
- `||evil.com^$method=~post|~put` блокирует любые запросы к `evil.com`, кроме POST или PUT.
- `@@||evil.com$method=get` разблокирует только GET-запросы к `evil.com`.
- `@@||evil.com$method=~post` разблокирует любые запросы к `evil.com`, кроме POST.

:::caution Ограничения

1. В AdGuard для iOS и AdGuard Mini для Mac модификатор `$method` не поддерживает отрицание. Следовательно, правила типа `$method=~get` не поддерживаются.

1. Правила с сочетанием значений с отрицанием и без отрицания считаются недопустимыми. Так, например, правило `||evil.com^$method=get|~head` будет проигнорировано.

:::

:::info Совместимость

Правила с модификатором `$method` поддерживаются в AdGuard для Windows, AdGuard для Mac, AdGuard для Android и AdGuard для Linux с [CoreLibs][] 1.12 или более поздней версии, а также в Браузерном расширении AdGuard для Chrome, Firefox и Edge с [TSUrlFilter][] 2.1.1 или более поздней версии.

В AdGuard для iOS (версии 4.5.15 и более поздней) и AdGuard Mini для Mac (версии 2.1 и более поздней) модификатор `$method` поддерживается с ограничениями.

:::

#### **`$popup`** {#popup-modifier}

AdGuard будет пытаться закрыть браузерную вкладку с любым адресом, подходящим под правило с этим модификатором. Обратите внимание, что не все вкладки можно закрыть.

**Примеры**

- `||domain.com^$popup` — if you try to go to `https://domain.com/` from any page in the browser, a new tab in which specified site has to be opened will be closed by this rule.

##### Ограничения модификатора `$popup` {#popup-modifier-limitations}

:::caution Ограничения

1. Модификатор `$popup` лучше всего работает в расширении AdGuard для браузеров на базе Chromium и Firefox.
1. В [AdGuard для Chrome MV3][ext-mv3] правила с модификатором [`$popup`][popup-in-mv3] не будут работать, поэтому мы отключаем их преобразование в декларативные правила. Мы попытаемся использовать их только в нашем движке [TSUrlFilter][] и закрывать новые вкладки программно.
1. В AdGuard для iOS и AdGuard для Safari `$popup`-правила просто заблокируют страницу.
1. В AdGuard для Windows, AdGuard для Mac, AdGuard для Android и AdGuard для Linux модификатор `$popup` в некоторых случаях может не обнаружить всплывающее окно, и оно не будет заблокировано. Модификатор `$popup` применяет тип контента `document` со специальным флагом, который передаётся блокирующей странице. Блокирующая страница сама может провести некоторые проверки и закрыть окно, если это действительно всплывающее окно. В противном случае страница должна быть загружена. Его можно комбинировать с другими модификаторами типа запроса, такими как `$third-party`, `$strict-third-party`, `$strict-first-party` и `$important`.

:::

:::info Совместимость

Правила с модификатором `$popup` не поддерживаются в AdGuard Content Blocker.

:::

#### **`$strict-first-party`** {#strict-first-party-modifier}

Работает так же, как модификатор [`$~third-party`](#third-party-modifier), но обрабатывает запрос как запрос первой стороны только в том случае, если реферер и источник имеют одинаковое имя хоста.

Запросы без источника перехода также считаются запросами от первого лица, и к таким запросам применяются правила с модификатором `$strict-first-party`.

**Примеры**

- domain.com$strict-first-party — это правило применяется только к `domain.com`. For example, a request from `domain.com` to `https://domain.com/icon.ico` is a first-party request. A request from `sub.domain.com` to `https://domain.com/icon.ico` is treated as a third-party one (as opposed to the `$~third-party` modifier).

:::note

Вы можете использовать более короткое название (псевдоним) вместо полного названия модификатора: `$strict1p`.

:::

:::info Совместимость

Правила с модификатором `$strict-first-party` поддерживаются в AdGuard для Windows, AdGuard для Mac, AdGuard для Android и AdGuard для Linux с [CoreLibs][] версии 1.16 или выше.

Запросы без реферера сопоставляются с правилами, содержащими `$strict-first-party`, в AdGuard для Windows, AdGuard для Mac и AdGuard для Android с [CoreLibs][] версии 1.18 и более поздней.

:::

#### **`$strict-third-party`** {#strict-third-party-modifier}

Работает так же, как модификатор [`$third-party`](#third-party-modifier), но ещё обрабатывает запросы от домена к его поддоменам и наоборот как сторонние запросы.

**Примеры**

- `||domain.com^$strict-third-party` — правило применяется на всех доменах, кроме `domain.com`. An example of a third-party request: `https://sub.domain.com/banner.jpg` (as opposed to the `$third-party` modifier).

:::note

Вы можете использовать более короткое название (псевдоним) вместо полного названия модификатора: `$strict3p`.

:::

:::info Совместимость

Правила с модификатором `$strict-third-party` поддерживаются в AdGuard для Windows, AdGuard для Mac, AdGuard для Android и AdGuard для Linux с [CoreLibs][] версии 1.16 или выше.

:::

#### **`$third-party`** {#third-party-modifier}

Ограничение на сторонние или пользовательские запросы. Сторонним является запрос, отправленный с внешнего домена. Например, запрос к домену `example.org`, отправленный с домена `domain.com`, является сторонним.

:::note

Чтобы считаться таковым, сторонний запрос должен соответствовать одному из следующих условий:

1. Его реферер — это не поддомен целевого домена, или наоборот. Например, запрос к `subdomain.example.org`, отправленный с домена `example.org`, не является сторонним
1. Значение его заголовка `Sec-Fetch-Site` — `cross-site`

:::

**Примеры**

**`$third-party`:**

- `||domain.com^$third-party` — правило применяется на всех сайтах, кроме `domain.com` и его поддоменов. Правило никогда не применяется, если источник перехода отсутствует. An example of a third-party request: `https://example.org/banner.jpg`.

Если присутствует модификатор `$~third-party`, правило применяется только к запросам, которые исходят не от третьих сторон. Это означает, что они должны отправляться с того же домена или вообще не должны содержать источник перехода.

**`$~third-party`:**

- `||domain.com$~third-party` — это правило применяется исключительно к `domain.com`. Example of a non third-party request: `https://sub.domain.com/icon.ico`.

Запросы без реферера также считаются запросами не от третьих лиц, и к таким запросам применяются правила с модификатором `$~third-party`.

:::note

Вы можете использовать более короткое название (псевдоним) вместо полного названия модификатора: `$3p`.

:::

:::info Совместимость

Запросы без реферера сопоставляются с правилами, содержащими `$~third-party`, в AdGuard для Windows, AdGuard для Mac и AdGuard для Android с [CoreLibs][] версии 1.18 и более поздней.

:::

#### **`$to`** {#to-modifier}

`$to` ограничивает область действия правила запросами, сделанными **на** указанные домены и их поддомены. Чтобы добавить несколько доменов в одно правило, используйте символ `|` в качестве разделителя.

**Примеры**

- `/ads$to=evil.com|evil.org` блокирует любые запросы к `evil.com` или `evil.org` и их поддоменам с путём, соответствующим `/ads`.
- `/ads$to=~not.evil.com|evil.com` блокирует любые запросы к `evil.com` и его поддоменам с путём, совпадающим с `/ads`, за исключением запросов к `not.evil.com` и его поддоменам.
- `/ads$to=~good.com|~good.org` блокирует любые запросы с путём, соответствующим `/ads`, за исключением запросов к `good.com` или `good.org` и их поддоменам.

:::caution Ограничения

[`$denyallow`](#denyallow-modifier) не может использоваться вместе с `$to`. Его можно выразить инвертированным `$to`: `$denyallow=a.com|b.com` эквивалентно `$to=~a.com|~b.com`.

:::

:::info Совместимость

Правила с модификатором `$to` поддерживаются в AdGuard для Windows, AdGuard для Mac, AdGuard для Android и AdGuard для Linux с [CoreLibs][] версии 1.12 или выше и в Браузерном расширении AdGuard c [TSUrlFilter][] версии 2.1.3 или выше.

:::

### Модификаторы типа контента {#content-type-modifiers}

Существует целый набор модификаторов, которые ограничивают область применения правила только определённым типом контента. Эти модификаторы можно комбинировать, чтобы, например, распространить правило одновременно и на картинки, и на скрипты.

:::info Совместимость

Существует большая разница в том, как AdGuard определяет тип контента на разных платформах. В случае Браузерного расширения AdGuard, тип контента для каждого запроса предоставляется самим браузером. В случае AdGuard для Windows, Mac и Android для определения используется следующая методика: сначала мы пытаемся определить тип запроса по заголовку запроса `Sec-Fetch-Dest` или по расширению имени файла. Если запрос не заблокирован на этом этапе, то тип запроса уточняется с использованием заголовка `Content-Type` в начале ответа, полученного от сервера.

:::

**Примеры модификаторов типа контента**

- `||example.org^$image` — соответствует всем картинкам с домена `example.org`.
- `||example.org^$script,stylesheet` — соответствует всем скриптам и стилям с домена `example.org`.
- `||example.org^$~image,~script,~stylesheet` — соответствует всем запросам к домену `example.org`, кроме картинок, скриптов и стилей.

<!-- Please keep them sorted -->

| Модификатор \ Продукты                                      |       [Приложения CoreLibs][cl-apps]        | [AdGuard для Chromium][ext-chr] | [AdGuard для Chrome MV3][ext-mv3] | [AdGuard для Firefox][ext-ff] |        [AdGuard для iOS][ios-app]         |     [AdGuard Mini for Mac][mini-mac]      | [AdGuard Mini for Android][mini-android] |
| ------------------------------------------------------------ |:-------------------------------------------:|:-------------------------------:|:---------------------------------:|:-----------------------------:|:-----------------------------------------:|:-----------------------------------------:|:----------------------------------------:|
| [$document](#document-modifier)                              |                      ✅                      |                ✅                |                 ✅                 |               ✅               |                     ✅                     |                     ✅                     |                    ❌                     |
| [$font](#font-modifier)                                      |                      ✅                      |                ✅                |                 ✅                 |               ✅               |                     ✅                     |                     ✅                     |                    ✅                     |
| [$image](#image-modifier)                                    |                      ✅                      |                ✅                |                 ✅                 |               ✅               |                     ✅                     |                     ✅                     |                    ✅                     |
| [$media](#media-modifier)                                    |                      ✅                      |                ✅                |                 ✅                 |               ✅               |                     ✅                     |                     ✅                     |                    ✅                     |
| [$object](#object-modifier)                                  |                      ✅                      |                ✅                |                 ✅                 |               ✅               |                     ❌                     |                     ❌                     |                    ✅                     |
| [$other](#other-modifier)                                    |                      ✅                      |                ✅                |                 ✅                 |               ✅               |                     ✅                     |                     ✅                     |                    ❌                     |
| [$ping](#ping-modifier)                                      |    ✅ [*[1]](#ping-modifier-limitations)     |                ✅                |                 ✅                 |               ✅               |   ✅ [*[1]](#ping-modifier-limitations)    |   ✅ [*[1]](#ping-modifier-limitations)    |                    ✅                     |
| [$script](#script-modifier)                                  |                      ✅                      |                ✅                |                 ✅                 |               ✅               |                     ✅                     |                     ✅                     |                    ✅                     |
| [$stylesheet](#stylesheet-modifier)                          |                      ✅                      |                ✅                |                 ✅                 |               ✅               |                     ✅                     |                     ✅                     |                    ✅                     |
| [$subdocument](#subdocument-modifier)                        | ✅ [*[2]](#subdocument-modifier-limitations) |                ✅                |                 ✅                 |               ✅               |                     ✅                     |                     ✅                     |                    ❌                     |
| [$websocket](#websocket-modifier)                            |                      ✅                      |                ✅                |                 ✅                 |               ✅               | ✅ [*[3]](#websocket-modifier-limitations) | ✅ [*[3]](#websocket-modifier-limitations) |                    ❌                     |
| [$xmlhttprequest](#xmlhttprequest-modifier)                  |                      ✅                      |                ✅                |                 ✅                 |               ✅               |                     ✅                     |                     ✅                     |                    ✅                     |
| [$webrtc 🚫](#webrtc-modifier "удалён")                       |                      ❌                      |                ❌                |                 ❌                 |               ❌               |                     ❌                     |                     ❌                     |                    ❌                     |
| [$object-subrequest 🚫](#object-subrequest-modifier "удалён") |                      ❌                      |                ❌                |                 ❌                 |               ❌               |                     ❌                     |                     ❌                     |                    ❌                     |

:::note

- ✅ — полностью поддерживается
- ✅ * — поддерживается, но надёжность может быть разной или могут возникнуть ограничения; ознакомьтесь с описанием модификатора для получения подробной информации
- ❌ — не поддерживается
- 🚫 — удалён и больше не поддерживается

:::

#### **`$document`** {#document-modifier}

Правило соответствует запросам документов основного фрейма, то есть HTML-документам, которые загружаются во вкладке браузера. Оно не подходит для iframe, для них существует модификатор [`$subdocument`](#subdocument-modifier).

По умолчанию AdGuard не блокирует запросы, которые загружаются во вкладке браузера (например, «обход основного фрейма»). Идея заключается в том, чтобы не препятствовать загрузке страниц, поскольку пользователь явно указал, что он хочет, чтобы эта страница была загружена. Однако, если использовать модификатор `$document`, то AdGuard не будет использовать эту логику и предотвратит загрузку страницы. А именно, ответит «страницей блокировки».

Если этот модификатор используется в правиле-исключении (`@@`), то оно полностью отключает блокировку на соответствующих страницах. Это равносильно одновременному использованию модификаторов `$elemhide`, `$content`, `$urlblock`, `$jsinject` и `$extension`.

**Примеры**

- `@@||example.com^$document ` полностью отключает фильтрацию на всех страницах сайта `example.com` и всех его поддоменах.

- `||example.com^$document` блокирует запрос HTML-документа на `example.com` с помощью блокирующей страницы.
- `||example.com^$document,redirect=noopframe` перенаправляет запрос HTML-документа сайта `example.com` на пустой HTML-документ.
- `||example.com^$document,removeparam=test` удаляет параметр `test` из запроса HTML-документа к `example.com`.
- `||example.com^$document,replace=/test1/test2/` заменяет `test1` на `test2` в запросе HTML-документа к `example.com`.

:::note

Вы можете использовать более короткое имя (псевдоним) вместо полного имени модификатора: `$doc`.

:::

#### **`$font`** {#font-modifier}

Правило соответствует запросам к шрифтам, например файлам с расширением `.woff`.

#### **`$image`** {#image-modifier}

Правило соответствует запросам к изображениям.

#### **`$media`** {#media-modifier}

Правило соответствует запросам к медиафайлам — музыке и видео, например файлам `.mp4`.

#### **`$object`** {#object-modifier}

Правило соответствует ресурсам плагинов браузера, например Java или Flash.

:::info Совместимость

Правила с модификатором `$object` не поддерживаются в AdGuard для Safari и AdGuard для iOS.

:::

#### **`$other`** {#other-modifier}

Правило применяется к запросам, тип которых не был определён или не соответствует перечисленным выше типам.

#### **`$ping`** {#ping-modifier}

Правило соответствует запросам, вызванным либо `navigator.sendBeacon()`, либо атрибутом `ping` в ссылках.

##### Ограничения модификатора `$ping` {#ping-modifier-limitations}

:::caution Ограничения

AdGuard для Windows, Mac и Android часто не может точно определить `navigator.sendBeacon()`. Не рекомендуется использовать `$ping` в фильтрах, которые должны использоваться продуктами AdGuard на базе CoreLibs.

:::

:::caution Compatibility

Rules with `$ping` (including `$~ping`), are supported by AdGuard for iOS and AdGuard Mini for Mac. Starting with iOS 14 and macOS Big Sur (version 11), SafariConverterLib maps this modifier to Safari’s native ping resource type. On older versions of Safari, such rules are considered invalid and discarded. For more details, see the [SafariConverterLib section](#safari-converter-lib).

:::

#### **`$script`** {#script-modifier}

Правило соответствует запросам скриптов, например JavaScript, VBScript.

#### **`$stylesheet`** {#stylesheet-modifier}

Правило соответствует запросам к файлам CSS.

:::note

Вы можете использовать более короткое имя (псевдоним) вместо полного имени модификатора: `$css`.

:::

#### **`$subdocument`** {#subdocument-modifier}

Правило соответствует запросам к встроенным страницам — HTML-тегам `frame` и `iframe`.

**Примеры**

- `||example.com^$subdocument` блокирует запросы встроенных страниц (`frame` и `iframe`) к `example.com` и всем его поддоменам.
- `||example.com^$subdocument,domain=domain.com` блокирует запросы встроенных страниц (`frame` и `iframe`) к `example.com` и его поддоменам с `domain.com` и всех его поддоменов.

:::note

Вы можете использовать более короткое имя (псевдоним) вместо полного имени модификатора: `$frame`.

:::

##### Ограничения модификатора `$subdocument` {#subdocument-modifier-limitations}

:::caution Ограничения

В AdGuard для Windows, Mac и Android поддокументы определяются [по заголовку Sec-Fetch-Dest][], если он присутствует. В противном случае некоторые основные страницы могут рассматриваться как поддокументы.

:::

:::info Совместимость

Правила с модификатором `$subdocument` не поддерживаются в AdGuard Content Blocker.

:::

#### **`$websocket`** {#websocket-modifier}

Правило применяется только к соединениям WebSocket.

##### Ограничения модификатора `$websocket` {#websocket-modifier-limitations}

:::caution Ограничения

Что касается AdGuard для Safari и AdGuard для iOS, то они поддерживаются на устройствах с macOS Monterey (версия 12) и iOS 16 и выше соответственно.

:::

:::info Совместимость

Модификатор `$websocket` поддерживается во всех продуктах AdGuard, кроме AdGuard Content Blocker.

:::

#### **`$xmlhttprequest`** {#xmlhttprequest-modifier}

Правило применяется только к ajax-запросам (запросам, отправленным через объект JavaScript `XMLHttpRequest`).

:::note

Вы можете использовать более короткое имя (псевдоним) вместо полного имени модификатора: `$xhr`.

:::

:::info Совместимость

AdGuard для Windows, Mac и Android часто не может точно определить этот тип модификатора и иногда определяет его как [`$other`](#other-modifier) или [`$script`](#script-modifier). Они могут точно обнаружить этот тип контента только при фильтрации современных браузеров, поддерживающих [Fetch metadata request headers](https://developer.mozilla.org/en-US/docs/Glossary/Fetch_metadata_request_header).

:::

#### **`$object-subrequest` (удалён)** {#object-subrequest-modifier}

:::danger Уведомление об удалении

Модификатор `$object-subrequest` удалён и больше не поддерживается. Правила с ним считаются недействительными. Правило соответствует запросам плагинов браузера (обычно это Flash).

:::

#### **`$webrtc` (удалён)** {#webrtc-modifier}

:::danger Уведомление об удалении

Этот модификатор удалён и больше не поддерживается. Правила с ним считаются недействительными. Если вы хотите блокировать WebRTC, рассмотрите возможность использования [скриптлета](#scriptlets) `nowebrtc`.

:::

Правило применяется только к WebRTC-соединениям.

**Примеры**

- `||example.com^$webrtc,domain=example.org` — это правило блокирует WebRTC-соединения c `example.com` от `example.org`.
- `@@*$webrtc,domain=example.org` — это правило отключает оболочку RTC для `example.org`.

### Модификаторы правил исключений {#exception-modifiers}

Правила исключений отключают действие других базовых правил для адресов, которым они соответствуют. Они начинаются с маркера `@@`. К ним можно применить все основные модификаторы, перечисленные выше, а также несколько специальных модификаторов.

:::note Визуальное представление

Рекомендуем также прочитать [шпаргалку по фильтрам от Adblock Plus](https://adblockplus.org/filter-cheatsheet#blocking), чтобы лучше понять, как строятся правила исключений.

:::

<!-- Please keep them sorted -->

| Модификатор \ Продукты                 | [Приложения CoreLibs][cl-apps] | [AdGuard для Chromium][ext-chr] |    [AdGuard для Chrome MV3][ext-mv3]     | [AdGuard для Firefox][ext-ff] |          [AdGuard для iOS][ios-app]          |       [AdGuard Mini for Mac][mini-mac]       | [AdGuard Mini for Android][mini-android] |
| --------------------------------------- |:------------------------------:|:-------------------------------:|:----------------------------------------:|:-----------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------------------------------------:|
| [$content](#content-modifier)           |               ✅                |                ❌                |                    ❌                     |               ✅               |                      ❌                       |                      ❌                       |                    ❌                     |
| [$elemhide](#elemhide-modifier)         |               ✅                |                ✅                |                    ✅                     |               ✅               |                      ✅                       |                      ✅                       |                    ✅                     |
| [$extension](#extension-modifier)       |               ✅                |                ❌                |                    ❌                     |               ❌               |                      ❌                       |                      ❌                       |                    ❌                     |
| [$jsinject](#jsinject-modifier)         |               ✅                |                ✅                | ✅ [*[1]](#jsinject-modifier-limitations) |               ✅               |                      ✅                       |                      ✅                       |                    ❌                     |
| [$stealth](#stealth-modifier)           |               ✅                |                ✅                | ✅ [*[2]](#stealth-modifier-limitations)  |               ✅               |                      ❌                       |                      ❌                       |                    ❌                     |
| [$urlblock](#urlblock-modifier)         |               ✅                |                ✅                |                    ❌                     |               ✅               |   ✅ [*[3]](#urlblock-modifier-limitations)   |   ✅ [*[3]](#urlblock-modifier-limitations)   |                    ❌                     |
| [$genericblock](#genericblock-modifier) |               ✅                |                ✅                |                    ✅                     |               ✅               | ✅ [*[4]](#genericblock-modifier-limitations) | ✅ [*[4]](#genericblock-modifier-limitations) |                    ❌                     |
| [$generichide](#generichide-modifier)   |               ✅                |                ✅                |                    ✅                     |               ✅               |                      ✅                       |                      ✅                       |                    ✅                     |
| [$specifichide](#specifichide-modifier) |               ✅                |                ✅                |                    ✅                     |               ✅               |                      ❌                       |                      ❌                       |                    ❌                     |

:::note

- ✅ — полностью поддерживается
- ✅ * — поддерживается, но надёжность может быть разной или могут возникнуть ограничения; ознакомьтесь с описанием модификатора для получения подробной информации
- ❌ — не поддерживается

:::

:::info

По умолчанию, без указания дополнительных модификаторов типа контента, модификаторы правил исключений перекрывают другие базовые правила только для запросов основного фрейма документа (подробнее об основном фрейме документа написано в разделе о модификаторе [`$document`](#document-modifier)).

Например:

- Сайт `example.com` содержит `iframe`, указывающий на `example1.com.`.
- Применено правило `#%#//console.log('test')`.

В этом случае журнал будет отображаться в консоли дважды: один раз для основного фрейма документа и один раз для `iframe`.

If you add the `@@||example.com^$jsinject` rule, the log will appear only once for `iframe`.

:::

#### **`$content`** {#content-modifier}

Отключает [HTML-фильтрацию](#html-filtering-rules), правила [`$hls`](#hls-modifier), [`$replace`](#replace-modifier)и [`$jsonprune`](#jsonprune-modifier) на страницах, соответствующих правилу.

**Примеры**

- `@@||example.com^$content` отключает все правила модификации контента на страницах `example.com` и всех его поддоменах.

#### **`$elemhide`** {#elemhide-modifier}

Отключает любые [косметические правила](#cosmetic-rules) на страницах, подходящих под правило.

**Примеры**

- `@@||example.com^$elemhide` отменяет все косметические правила для страниц на сайте `example.com` и на всех его поддоменах.

:::note

Вы можете использовать более короткое название (псевдоним) вместо полного названия модификатора: `$ehide`.

:::

#### **`$extension`** {#extension-modifier}

Отключает пользовательские скрипты — определённые или все для данного домена.

**Синтаксис**

```text
$extension[="userscript_name1"[|"userscript_name2"[|"userscript_name3"[...]]]]
```

`userscript_name(i)` обозначает имя конкретного пользовательского скрипта, который должен быть отключён модификатором. Модификатор может содержать любое количество имён пользовательских скриптов или не содержать их вовсе. В последнем случае модификатор отключает все пользовательские скрипты.

Имена пользовательских скриптов обычно содержат пробелы или другие специальные символы, поэтому необходимо заключать их в кавычки. Поддерживаются как одинарные (`'`), так и двойные (`"`) ASCII-кавычки. Несколько имён пользовательских скриптов должны быть разделены вертикальной чертой (`|`). Однако если имя пользовательского скрипта представляет собой одно слово без специальных символов, то его можно использовать без кавычек.

Вы также можете исключить пользовательский скрипт, добавив перед ним символ `~`. В этом случае пользовательский скрипт не будет отключён модификатором.

```adblock
$extension=~"userscript name"
```

:::note

Исключая пользовательский скрипт из фильтрации, обязательно выносите символ `~` за кавычки.

:::

Если имя пользовательского скрипта содержит кавычки (`"`), запятые (`,`) или вертикальную черту (`|`), они должны быть экранированы обратной косой чертой (`\`).

```adblock
$extension="userscript name\, with \"quote\""
```

**Примеры**

- `@@||example.com^$extension="AdGuard Assistant"` отключает пользовательский скрипт `Помощник AdGuard` на сайте `example.com`.
- `@@||example.com^$extension=MyUserscript` отключает пользовательский скрипт `MyUserscript` на сайте `example.com`.
- `@@||example.com^$extension='AdGuard Assistant'|'AdGuard Popup Blocker'` отключает оба пользовательских скрипта `Помощник AdGuard` и `Блокировщик всплывающей рекламы от AdGuard` на сайте `example.com`.
- `@@||example.com^$extension=~"AdGuard Assistant"` отключает все пользовательские скрипты на сайте `example.com`, кроме `Помощника AdGuard`.
- `@@||example.com^$extension=~"AdGuard Assistant"|~"AdGuard Popup Blocker"` отключает все пользовательские скрипты на сайте `example.com`, кроме `Помощника AdGuard` и `Блокировщика всплывающей рекламы от AdGuard`.
- `@@||example.com^$extension` — пользовательские скрипты не будут работать на страницах сайта `example.com`.
- `@@||example.com^$extension="AdGuard \"Assistant\""` отключает пользовательский скрипт `AdGuard "Assistant"` на сайте `example.com`.

:::info Совместимость

- Только AdGuard для Windows, Mac и Android имеют технические возможности для поддержки правил с модификатором `$extension`.
- Правила с модификатором `$extension` и определённым именем пользовательского скрипта поддерживаются в AdGuard для Windows, AdGuard для Mac, AdGuard для Android и AdGuard для Linux [с CoreLibs][] версии 1.13 или выше.

:::

#### **`$jsinject`** {#jsinject-modifier}

Запрещает добавлять JavaScript-код на страницу. О скриптлетах и javascript-правилах речь пойдёт ниже.

**Примеры**

- `@@||example.com^$jsinject` отменяет все javascript-правила для страниц на сайте `example.com` и на всех его поддоменах.

##### Ограничения модификатора `$jsinject` {#jsinject-modifier-limitations}

:::caution Ограничения

Правила с модификатором [`$jsinject`][jsinject-in-mv3] не могут быть преобразованы в DNR в [AdGuard для Chrome MV3][ext-mv3]. Мы используем их только в движке [TSUrlFilter][] для отключения некоторых косметических правил.

:::

:::info Совместимость

Модификатор `$jsinject` не поддерживается AdGuard для Chrome MV3 ([пока что][jsinject-in-mv3]) и AdGuard Content Blocker.

:::

#### **`$stealth`** {#stealth-modifier}

Отключает Защиту от трекинга (ранее Антитрекинг) для всех страниц и запросов, подходящих под это правило.

**Синтаксис**

```text
$stealth [= opt1 [| opt2 [| opt3 [...]]]]
```

Здесь `opt(i)` — опции Защиты от трекинга‎, отключённые модификатором. Модификатор может содержать любое количество опций (см. ниже) или не содержать их вовсе. В последнем случае модификатор отключает Защиту от трекинга полностью.

Список доступных опций модификатора:

- `fingerprinting` disables [**Block fingerprinting**](../../stealth-mode#fingerprinting) option
- `searchqueries` отключает опцию [**Скрывать поисковые запросы**](../../stealth-mode#searchqueries)
- `donottrack` отключает опцию [**Просить сайты не отслеживать вас**](../../stealth-mode#donottrack)
- `3p-cookie` отключает [**Самоуничтожение сторонних куки**](../../stealth-mode#3p-cookie)
- `1p-cookie` отключает [**Самоуничтожение куки сайта**](../../stealth-mode#1p-cookie)
- `3p-cache` отключает опцию [**Блокировать заголовки ETag и If-None-Match**](../../stealth-mode#3p-cache)
- `3p-auth` отключает опцию [**Блокировать сторонний заголовок авторизации**](../../stealth-mode#3p-auth)
- `webrtc` отключает опцию [**Блокировать WebRTC**](../../stealth-mode#webrtc)
- `push` отключает опцию [**Блокировать Push API**](../../stealth-mode#push)
- `location` отключает опцию [**Блокировать Location API**](../../stealth-mode#location)
- `flash` отключает опцию [**Блокировать Flash**](../../stealth-mode#flash)
- `java` отключает опцию [**Блокировать Java**](../../stealth-mode#java)
- `referrer` отключает опцию [**Скрывать Referer от третьих лиц**](../../stealth-mode#miscellaneous)
- `useragent` отключает опцию [**Скрывать User-Agent**](../../stealth-mode#useragent)
- `ip` отключает опцию [**Скрывать IP-адрес**](../../stealth-mode#ip)
- `xclientdata` отключает опцию [**Удалять заголовок X-Client-Data**](../../stealth-mode#xclientdata)
- `dpi` отключает опцию [**Защищать от DPI**](../../stealth-mode#dpi)

**Примеры**

- `@@||example.com^$stealth` полностью отключает Защиту от трекинга для запросов к `example.com` и поддоменам, кроме блокировки куки и скрытия параметров отслеживания (см. ниже).
- `@@||domain.com^$script,stealth,domain=example.com` отключает Защиту от трекинга только для script-запросов к `domain.com` и поддоменам на `example.com` и всех его поддоменах.
- `@@||example.com^$stealth=3p-cookie|dpi` отключает блокировку сторонних куки-файлов и меры защиты от DPI для запросов к `example.com`.
- `@@||example.com^$stealth=fingerprinting` disables fingerprinting protection for `example.com` (and subdomains). Other Tracking protection features keep working.

:::note

Блокировка куки и удаление параметров отслеживания достигается с помощью правил с модификаторами [`$cookie`](#cookie-modifier), [`$urltransform`](#urltransform-modifier) и [`$removeparam`](#removeparam-modifier). Правила-исключения, которые содержат только модификатор `$stealth`, не будут выполнять эти действия. If you want to completely disable all Tracking protection features for a given domain, add three separate exception rules:

- `@@||example.org^$stealth`
- `@@||example.org^$removeparam`
- `@@||example.org^$cookie`

These modifiers cannot be combined in one rule: `@@||example.org^$stealth,removeparam,cookie` will not work.

:::

##### `$stealth` modifier limitations {#stealth-modifier-limitations}

:::caution Ограничения

- In [AdGuard for Chromium MV3][ext-mv3], `$stealth` rules affect only *Block fingerprinting*: `@@||example.com^$stealth` and `@@||example.com^$stealth=fingerprinting` disable it, and other options have no effect.
- In AdGuard Browser Extension, *Block fingerprinting* is disabled by the allowlist and by rules of the form `@@||example.com^` with `$stealth`, `$stealth=fingerprinting`, or `$document`. The `fingerprinting` option may be combined with other options, and the rule may include `$important`. Rules with paths, wildcards, regular expressions, or other modifiers, such as `$domain` or `$third-party`, do not disable it.
- For *Block fingerprinting*, a `$stealth` rule is checked against the address of each page and frame. `@@||example.com^$stealth=fingerprinting` disables *Block fingerprinting* on `example.com` and its subdomains, including `example.com` frames on other websites. Frames from other websites on `example.com` stay protected. The `@@||example.com^$document` rule and the allowlist disable *Block fingerprinting* on `example.com` pages, including frames from other websites, but not in `example.com` frames on other websites. In Firefox, some frames from other websites may stay protected, see [Tracking protection in AdGuard Browser Extension](/adguard-browser-extension/features/stealth-mode#fingerprinting).

:::

:::caution Ограничения

- Параметры модификатора должны быть написаны строчными буквами, т. е. `$stealth=DPI` будет отклонено.
- Параметры модификатора не могут отрицаться, т.е. `$stealth=~3p-cookie` будет отклонён.
- AdGuard Browser Extension supports only `searchqueries`, `donottrack`, `referrer`, `xclientdata`, `1p-cookie`, `3p-cookie`, and `fingerprinting` options. AdGuard for Chromium MV3 supports only `fingerprinting`.

:::

:::info Совместимость

- Tracking protection (formerly Stealth Mode) is available in AdGuard for Windows, AdGuard for Mac, AdGuard for Android, and AdGuard Browser Extension for Firefox and Chromium-based browsers. AdGuard for Chromium MV3 v5.6 or later supports `$stealth` rules with [limitations](#stealth-modifier-limitations). Все остальные продукты будут игнорировать правила с модификатором `$stealth`.
- Правила с модификатором `$stealth` поддерживаются в AdGuard для Windows, AdGuard для Mac, AdGuard для Android и AdGuard для Linux с [CoreLibs][] версии 1.10 или выше и в Браузерном расширении AdGuard с [TSUrlFilter][] версии 3.0.0 или выше.
- The `fingerprinting` option is supported by AdGuard Browser Extension v5.6 or later. AdGuard for Windows, AdGuard for Mac, AdGuard for Android, AdGuard for Linux, and earlier versions of AdGuard Browser Extension consider rules with this option invalid and ignore the whole rule, including its other options. In filter lists for several products, put `fingerprinting` in a separate rule: use `@@||example.com^$stealth=3p-cookie` and `@@||example.com^$stealth=fingerprinting` instead of `@@||example.com^$stealth=3p-cookie|fingerprinting`.
- В браузерном расширении AdGuard настройка *Блокировать WebRTC* применяется глобально, и ею нельзя управлять отдельно для каждого сайта. Правила исключений, такие как `$stealth=webrtc`, не действуют.

:::

#### **`$urlblock`** {#urlblock-modifier}

Отключает все правила [`$cookie`](#cookie-modifier) и блокировку всех запросов со страниц, соответствующих правилу.

**Примеры**

- `@@||example.com^$urlblock` — любые запросы, отправленные со страниц сайта `example.com` и всех его поддоменов, не будут блокироваться.

##### Ограничения модификатора `$urlblock` {#urlblock-modifier-limitations}

:::caution Ограничения

В AdGuard для iOS и AdGuard для Safari правила с `$urlblock` работают как [исключение $document](#document-modifier) — они разблокируют всё.

:::

:::info Совместимость

Правила с модификатором `$urlblock` не поддерживаются в AdGuard Content Blocker и AdGuard для Chrome MV3.

:::

#### Generic-правила {#exception-modifiers-generic-rules}

Перед тем, как перейти к описанию следующих модификаторов, необходимо ввести определение *generic-правил*. Правило относится к generic-правилам, если его действие не ограничено конкретными доменами. Также поддерживается wildcard-символ `*`.

Например, это generic-правила:

```adblock
###banner
*###banner
#@#.adsblock
*#@#.adsblock
~domain.com###banner
||domain.com^
||domain.com^$domain=~example.com
```

And these are not:

```adblock
domain.com###banner
||domain.com^$domain=example.com
```

#### **`$genericblock`** {#genericblock-modifier}

Отключает все базовые generic-правила на страницах, подходящих под правило-исключение.

**Примеры**

- `@@||example.com^$genericblock` отключает базовые правила generic на любых страницах `example.com` и всех поддоменах.

##### Ограничения модификатора `$genericblock` {#genericblock-modifier-limitations}

:::caution Ограничения

В AdGuard для iOS и AdGuard для Safari правила `$genericblock` работают как [исключение $document](#document-modifier) — они разблокируют всё.

:::

:::info Совместимость

Правила с модификатором `$genericblock` не поддерживаются в AdGuard Content Blocker и AdGuard для Chrome MV3.

:::

#### **`$generichide`** {#generichide-modifier}

Отключает все [косметические правила](#cosmetic-rules) generic на страницах, соответствующих правилу-исключению.

**Примеры**

- `@@||example.com^$generichide` отключает косметические правила generic на страницах сайта `example.com` и всех его поддоменах.

:::note

Вы можете использовать более короткое имя (псевдоним) вместо полного имени модификатора: `$ghide`.

:::

#### **`specifichide`** {#specifichide-modifier}

Отключает все specific-правила скрытия элементов и CSS-правила, но не отключает general-правила. Имеет эффект, противоположный [`$generichide`](#generichide-modifier).

**Примеры**

- `@@||example.org^$specifichide` отключает `example.org##.banner`, но не `##.banner`.

:::note

Вы можете использовать более короткое имя (псевдоним) вместо полного имени модификатора: `$shide`.

:::

:::note

Все косметические правила, а не только specific, можно отключить модификатором [`$elemhide`](#elemhide-modifier).

:::

:::info Совместимость

Правила с модификатором `$specifichide` не поддерживаются в AdGuard для iOS, AdGuard для Safari и AdGuard Content Blocker.

:::

### Расширенные возможности {#advanced-modifiers}

Модификаторы, описанные в этом разделе, полностью меняют поведение базовых правил.

<!-- Please keep them sorted -->

| Модификатор \ Продукты                     |       [Приложения CoreLibs][cl-apps]        |       [AdGuard для Chromium][ext-chr]        |      [AdGuard для Chrome MV3][ext-mv3]       |        [AdGuard для Firefox][ext-ff]         | [AdGuard для iOS][ios-app] | [AdGuard Mini for Mac][mini-mac] | [AdGuard Mini for Android][mini-android] |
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
| [$removeheader](#removeheader-modifier)     |                      ✅                      | ✅ [*[6]](#removeheader-modifier-limitations) | ✅ [*[6]](#removeheader-modifier-limitations) | ✅ [*[6]](#removeheader-modifier-limitations) |             ❌              |                ❌                 |                    ❌                     |
| [$removeparam](#removeparam-modifier)       |                      ✅                      |                      ✅                       | ✅ [*[7]](#removeparam-modifier-limitations)  |                      ✅                       |             ❌              |                ❌                 |                    ❌                     |
| [$replace](#replace-modifier)               |                      ✅                      |                      ❌                       |                      ❌                       |                      ✅                       |             ❌              |                ❌                 |                    ❌                     |
| [$urltransform](#urltransform-modifier)     |                      ✅                      |                      ✅                       | ✅ [*[8]](#urltransform-modifier-limitations) |                      ✅                       |             ❌              |                ❌                 |                    ❌                     |
| [$reason](#reason-modifier)                 |                      ✅                      |                      ✅                       |                      ✅                       |                      ✅                       |             ❌              |                ❌                 |                    ❌                     |
| [noop](#noop-modifier)                      |                      ✅                      |                      ✅                       |                      ✅                       |                      ✅                       |             ✅              |                ✅                 |                    ❌                     |
| [$empty 👎](#empty-modifier "устарел")       |                      ✅                      |                      ✅                       |                      ✅                       |                      ✅                       |             ❌              |                ❌                 |                    ❌                     |
| [$mp4 👎](#mp4-modifier "устарел")           |                      ✅                      |                      ✅                       |                      ✅                       |                      ✅                       |             ❌              |                ❌                 |                    ❌                     |

:::note

- ✅ — полностью поддерживается
- ✅ * — поддерживается, но надёжность может быть разной или могут возникнуть ограничения; ознакомьтесь с описанием модификатора для получения подробной информации
- ⏳ — планируется к реализации, но пока недоступен ни в одном продукте
- ❌ — не поддерживается
- 👎 — устарел; всё ещё поддерживается, но в будущем будет удалён

:::

#### **`$all`** {#all-modifier}

Модификатор `$all` состоит из [всех модификаторов content-type](#content-type-modifiers) и [`$popup`](#popup-modifier). Например, правило `||example.org^$all` конвертируется в правило:

```adblock
||example.org^$document,subdocument,font,image,media,object,other,ping,script,stylesheet,websocket,xmlhttprequest,popup
```

:::caution Ограничения

Этот модификатор нельзя использовать как исключение с маркером `@@`.

:::

##### Ограничения модификатора `$all` {#all-modifier-limitations}

:::caution Ограничения

Так как `$popup` является частью `$all`, модификатор `$all` не поддерживается в AdGuard для Chrome MV3 из-за ограничений модификатора [`$popup`](#popup-modifier-limitations).

:::

:::info Совместимость

Правила с модификатором `$all` не поддерживаются в AdGuard Content Blocker.

:::

#### **`$badfilter`** {#badfilter-modifier}

Правила, содержащие модификатор `$badfilter`, отключают другие базовые правила, на которые они ссылаются. Это означает, что текст отключённого правила должен соответствовать тексту `$badfilter`-правила (за исключением самого модификатора `$badfilter`).

**Примеры**

- `||example.com$badfilter` отключает `||example.com`
- `||example.com$image,badfilter` отключает `||example.com$image`
- `@@||example.com$badfilter` отключает `@@||example.com`
- `||example.com$domain=domain.com,badfilter` отключает `||example.com$domain=domain.com`

Правила с модификатором `$badfilter` могут отключать другие базовые правила для определённых доменов, если они соответствуют следующим условиям:

1. В правиле есть модификатор `$domain`
1. В модификаторе `$domain` нет отрицания домена `~`

В этом случае, правило с `$badfilter` отключит соответствующее правило для доменов, указанных как в правиле с `$badfilter`, так и в базовом правиле. Обратите внимание, что [логика wildcard для доменов верхнего уровня (TLD)](#wildcard-for-tld) здесь также применима.

**Примеры**

- `/some$domain=example.com|example.org|example.io` отключено для `example.com` правилом `/some$domain=example.com,badfilter`
- `/some$domain=example.com|example.org|example.io` отключено для `example.com` и `example.org` правилом `/some$domain=example.com|example.org,badfilter`
- `/some$domain=example.com|example.org` и `/some$domain=example.io` полностью отключены правилом `/some$domain=example.com|example.org|example.io,badfilter`
- `/some$domain=example.com|example.org|example.io` полностью отключено правилом `/some$domain=example.*,badfilter`
- `/some$domain=example.*` отключено для `example.com` и `example.org` правилом `/some$domain=example.com|example.org,badfilter`
- `/some$domain=example.com|example.org|example.io` НЕ отключено для `example.com` правилом `/some$domain=example.com|~example.org,badfilter`, поскольку значение модификатора `$domain` содержит отрицание домена

##### Ограничения модификатора `$badfilter` {#badfilter-modifier-limitations}

:::caution Ограничения

В [AdGuard для Chrome MV3][ext-mv3] правило с модификатором `$badfilter` применяется в DNR только в том случае, если оно полностью отменяет исходное правило. Мы не можем рассчитать его, если оно отменено лишь частично. [Примеры][badfilter-in-mv3].

:::

:::info Совместимость

Правила с модификатором `$badfilter` не поддерживаются в AdGuard Content Blocker.

:::

#### **`$cookie`** {#cookie-modifier}

Модификатор `$cookie` полностью меняет поведение правила. Вместо того, чтобы блокировать запрос, этот модификатор позволяет AdGuard блокировать или изменять заголовки `Cookie` или `Set-Cookie`.

**Несколько правил, соответствующих одному запросу**

В случае, когда несколько правил `$cookie` соответствуют одному запросу, мы применим каждое из них по очереди.

**Синтаксис**

```adblock
$cookie [= name[; maxAge = seconds [; sameSite = strategy ]]]
```

где:

- **`name`** — опционально, строка или регулярное выражение для сопоставления с именем куки.
- **`seconds`** — количество секунд, на которое сместится истечение срока действия куки.
- **`strategy`** — строка для стратегии [Same-Site](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie/SameSite), которая будет применена к куки.

Например,

```adblock
||example.org^$cookie=NAME;maxAge=3600;sameSite=lax
```

каждый раз, когда AdGuard встречает куки с именем `NAME` в запросе к `example.org`, он будет делать следующее:

- Установит дату истечения срока хранения на текущее время плюс `3600` секунд
- Позволяет куки использовать стратегию [Same-Site](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie/SameSite).

**Экранирование специальных символов**

Если для сопоставления используется регулярное выражение `name`, необходимо экранировать два символа: запятую `,` и знак доллара `$`. Используйте обратный слеш `\` для экранирования каждого из них. Например, экранированная запятая будет выглядеть так: `\,`.

**Примеры**

- `||example.org^$cookie` блокирует **все** куки, установленные `example.org`; это эквивалентно установке `maxAge=0`
- `$cookie=__cfduid` блокирует куки CloudFlare везде
- `$cookie=/__utm[a-z]/` блокирует куки Google Analytics везде
- `||facebook.com^$third-party,cookie=c_user` не позволяет Facebook отслеживать вас, даже если вы вошли в систему

Существует два способа деактивации правил `$cookie`: основной предполагает использование исключения с `@@` — `@@||example.org^$cookie`. Альтернативный метод использует исключение `$urlblock` (также входящее в псевдоним исключения `$document` — `$elemhide,jsinject,content,urlblock,extension`). Вот как это работает:

- `@@||example.org^$cookie` разблокирует все куки-файлы, установленные `example.org`
- `@@||example.org^$urlblock` разблокирует все файлы куки, установленные `example.org`, и отключает блокировку всех запросов, отправленных с `example.org`
- `@@||example.org^$cookie=concept` разблокирует один куки-файл с именем `concept`
- `@@||example.org^$cookie=/^_ga_/` разблокирует все куки, соответствующие регулярному выражению

##### Ограничения модификатора `$cookie` {#cookie-modifier-limitations}

:::caution Ограничения

В [AdGuard for Chrome MV3][ext-mv3] мы удаляем куки двумя способами: из `content-script`, к которому у нас есть доступ, и из слушателя событий `onBeforeSendHeaders`. Поскольку `onBeforeSendHeaders` и другие слушатели больше не блокируют выполнение запроса, мы не можем удалить их во всех случаях. Вы можете проверить, работает ли правило, [с помощью этого теста](https://testcases.agrd.dev/Filters/cookie-rules/test-cookie-rules).

:::

:::caution Ограничения

Правила `$cookie` поддерживают эти типы модификаторов: `$domain`, `$~domain`, `$important`, `$third-party`, `$~third-party`, `strict-third-party` и `strict-first-party`.

:::

:::info Совместимость

Правила с модификатором `$cookie` не поддерживаются в AdGuard Content Blocker, AdGuard для iOS и AdGuard для Safari.

:::

#### **`$csp`** {#csp-modifier}

Этот модификатор полностью меняет поведение правила. Когда он применяется к правилу, оно не блокирует соответствующий запрос. Вместо этого изменяются заголовки ответа.

:::info

Чтобы использовать правила этого типа, необходимо базовое понимание слоя безопасности [Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy).

:::

Для запросов, подходящих под `$csp`-правило, мы усилим политику безопасности ответа, добавив дополнительную политику, равнозначную содержимому модификатора `$csp`. Правила `$csp` применяются независимо от правил любого другого типа. На него могут повлиять **только исключения на уровне документа** (см. раздел с примерами), но никак не другие базовые правила.

**Несколько правил, соответствующих одному запросу**

В случае, когда несколько правил `$csp` соответствуют одному запросу, мы применим каждое из них.

**Синтаксис**

Синтаксис значений `$csp` похож на синтаксис заголовков Политики Безопасности Контента.

Значение `$csp` может быть пустым в случае правил-исключений. См. примеры ниже.

**Примеры**

- `||example.org^$csp=frame-src 'none'` запрещает все фреймы на example.org и его поддоменах.
- `@@||example.org/page/*$csp=frame-src 'none'` отключает все правила с модификатором `$csp`, в точности соответствующим `frame-src 'none'` на всех страницах, подходящих под паттерн правила. For instance, the rule above.
- `@@||example.org/page/*$csp` отключает все `$csp`-правила на всех страницах, подходящих под паттерн правила.
- `||example.org^$csp=script-src 'self' 'unsafe-eval' http: https:` отключает инлайн-скрипты на всех страницах, подходящих под паттерн правила.
- `@@||example.org^$document` или `@@||example.org^$urlblock` отключает все `$csp`-правила на всех страницах, подходящих под паттерн правила.

:::caution Ограничения

- Некоторые символы запрещены в значении `$csp`: `,`, `$`.
- Правила `$csp` поддерживают три типа модификаторов: `$domain`, `$important` и `$subdocument`.
- Правила с директивами `report-*` считаются некорректными.

:::

:::info Совместимость

Правила с модификатором `$csp` не поддерживаются в AdGuard Content Blocker, AdGuard для iOS и AdGuard для Safari.

:::

#### **`$hls`** {#hls-modifier}

Правила `$hls` модифицируют ответ на соответствующий правилу запрос. Они предназначены для удаления сегментов из [HLS-плейлистов (RFC 8216)](https://datatracker.ietf.org/doc/html/rfc8216).

:::note

Слово segment в документации означает Media Segment или playlist (как часть Master Playlist): с точки зрения правил `$hls`, Master Playlist и Media Playlist неразличимы.

:::

**Синтаксис**

- `||example.org^$hls=urlpattern` удаляет сегменты, URL которых соответствует паттерну `urlpattern`. Паттерн работает так же, как в базовых URL-правилах, однако символы `/`, `$` и `,` в составе `urlpattern` необходимо экранировать с помощью `\`.
- `||example.org^$hls=/regexp/options` удаляет сегменты, в которых URL-адрес или один из тегов (для определённых параметров, если они есть) соответствуют регулярному выражению `regexp`. Доступные значения `options`:
    - `t` — вместо URL-адреса сегмента проверять каждый тег сегмента на соответствие регулярному выражению. Сегмент с соответствующим тегом будет удалён;
    - `i` — сделать регулярное выражение нечувствительным к регистру символов.

Символы `/`, `$` и `,` должны быть экранированы символом `\` внутри `regexp`.

**Исключения**

Базовые URL-исключения не должны отключать правила с модификатором `$hls`. Отключить их можно следующим образом:

- `@@||example.org^$hls` disables all `$hls` rules for responses from URLs matching `||example.org^`.
- `@@||example.org^$hls=text` disables all `$hls` rules with the value of the `$hls` modifier equal to `text` for responses from URLs matching `||example.org^`.

:::tip

`$hls` также можно отключить с помощью правил-исключений с модификаторами `$document`, `$content` и `$urlblock`.

:::

:::note

Если несколько правил `$hls` соответствуют одному и тому же запросу, их эффект суммируется.

:::

**Примеры**

- `||example.org^$hls=\/videoplayback^?*&source=dclk_video_ads` удаляет все сегменты с соответствующим URL.
- `||example.org^$hls=/\/videoplayback\/?\?.*\&source=dclk_video_ads/i` делает почти то же самое, но с помощью регулярного выражения вместо URL-паттерна.
- `||example.org^$hls=/#UPLYNK-SEGMENT:.*\,ad/t` удаляет все сегменты с соответствующим тегом.

**О формате HLS-плейлистов**

Краткое описание [спецификации](https://datatracker.ietf.org/doc/html/rfc8216):

1. HLS-плейлист — это набор текстовых строк
1. Можно использовать пустую строку, комментарий (начинается с `#`), тег (тоже начинается с `#`, распознаётся по содержанию) или URL
1. Строка с URL называется сегментом
1. Тег может относиться к одному сегменту, т.е. к первой строке с URL, следующей после данного тега, ко всем последующим сегментам (пока не встретится тег с тем же названием) или ко всему плейлисту

Замечания, касающиеся правил `$hls`:

1. Когда сегмент удаляется, все теги, относящиеся только к нему, тоже удаляются
1. Теги, относящиеся к нескольким сегментам, удаляются, если все эти сегменты были удалены
1. Поскольку различные типы тегов невозможно распознать по синтаксису, мы распознаем все теги, указанные в RFC, плюс некоторые нестандартные теги, которые встречались нам в полевых условиях. Любые строки, начинающиеся с `#` и не распознанные как тег, пропускаются без модификации и не сопоставляются с правилами
1. Теги не будут сопоставлены, если они применяются ко всему списку воспроизведения, а правила `$hls` нельзя использовать для их удаления, поскольку эти типы правил предназначены для удаления сегментов. Если вы знаете, что делаете, вы можете использовать правила `$replace` для удаления или перезаписи только одного тега из плейлиста

**Пример работы правил:**

<details>
<summary>Исходный ответ</summary>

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
<summary>Применённые правила</summary>

```adblock
||example.org^$hls=preroll
||example.org^$hls=/#UPLYNK-SEGMENT:.*\,ad/t
```

</details>

<details>
<summary>Модифицированный ответ</summary>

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

:::caution Ограничения

- Правила с модификатором `$hls` могут быть использованы [**только в доверенных фильтрах**](#trusted-filters).
- Правила `$hls` совместимы только с модификаторами `$domain`, `$third-party`, `$strict-third-party`, `$strict-first-party`, `$app`, `$important`, `$match-case` и `$xmlhttprequest`.
- Правила `$hls` применимы только к HLS-плейлистам, т. е. к тексту в кодировке UTF-8, начинающемуся со строки `#EXTM3U`. Никакие другие ответы не будут модифицированы этими правилами.
- Правила с `$hls` не применяются к ответам размером больше 10 МБ.

:::

:::info Совместимость

Правила с модификатором `$hls` поддерживаются AdGuard для Windows, AdGuard для Mac, AdGuard для Android и AdGuard для Linux с [CoreLibs][] версии 1.10 или выше.

:::

#### **`$inline-script`** {#inline-script-modifier}

Модификатор `$inline-script` предназначен для блокировки встроенного в страницу кода JavaScript с использованием политики безопасности контента (CSP). Он повышает безопасность, не позволяя загружать встроенную рекламу или потенциально вредоносные скрипты. Правило `||example.org^$inline-script` конвертируется в правило синтаксиса CSP:

```adblock
||example.org^$csp=script-src 'self' 'unsafe-eval' http: https: data: blob: mediastream: filesystem:
```

#### **`$inline-font`** {#inline-font-modifier}

Модификатор `$inline-font` предназначен для блокировки встроенных в страницу шрифтов с использованием политики безопасности контента (CSP). Он повышает безопасность, не позволяя загружать встроенные шрифты, которые могут использоваться для сбора данных и фингерпринтинга. Правило `||example.org^$inline-font` конвертируется в правило синтаксиса CSP:

```adblock
||example.org^$csp=font-src 'self' 'unsafe-eval' http: https: data: blob: mediastream: filesystem:
```

#### **`$jsonprune`** {#jsonprune-modifier}

Правила `$jsonprune` модифицируют ответ на соответствующий запрос, удаляя JSON-элементы, которые соответствуют модифицированному выражению [JSONPath](https://goessner.net/articles/JsonPath/). Эти правила не изменяют ответы, которые не являются действительными JSON-документами.

В AdGuard для Windows, Mac и Android [с CoreLibs][] версии 1.11 или выше `$jsonprune` также поддерживает модификацию документов JSONP (padded JSON).

**Синтаксис**

- `||example.org^$jsonprune=expression` удаляет из ответа элементы, соответствующие изменённому JSONPath-выражению `expression`.

Из-за особенностей работы парсинга правил символы `$` и `,` внутри `expression` должны экранироваться символом `\`.

Модифицированный синтаксис JSONPath имеет следующие отличия от оригинального:

1. Выражения на сценарном языке (script expressions) не поддерживаются
1. Поддерживаемые предикаты (filter expressions):
    - `?(has <key>)` — верно, если текущий объект содержит указанный ключ
    - `?(key-eq <key> <value>)` — верно, если текущий объект содержит указанный ключ и его значение равно указанному
    - `?(key-substr <key> <value>)` — верно, если указанное значение является подстрокой значения ключа текущего объекта
1. Пробелы вне двойных или одинарных кавычек игнорируются
1. Можно использовать строки как с двойными, так и с одинарными кавычками
1. Выражения, оканчивающиеся на `..`, не поддерживаются
1. Разрешено указывать несколько срезов массива (array slices) в квадратных скобках

Существуют различные онлайн-инструменты, которые делают работу с выражениями JSONPath удобнее:

https://www.site24x7.com/tools/jsonpath-finder-validator.html https://jsonpathfinder.com/ https://jsonpath.com/

Обратите внимание, что различные имплементации JSONPath обладают уникальными особенностями и могут быть несовместимы друг с другом.

**Исключения**

Базовые URL-исключения не должны отключать правила с модификатором `$jsonprune`. Отключить их можно следующим образом:

- `@@||example.org^$jsonprune` отключает все правила `$jsonprune` для ответов от URL-адресов, соответствующих `||example.org^`.
- `@@||example.org^$jsonprune=text` disables all `$jsonprune` rules with the value of the `$jsonprune` modifier equal to `text` for responses from URLs matching `||example.org^`.

`$jsonprune` также можно отключить с помощью правил-исключений с модификаторами `$document`, `$content` и `$urlblock`.

:::note

Когда одному и тому же запросу соответствует несколько правил с модификатором `$jsonprune`, они сортируются в лексикографическом порядке: первое правило применяется к исходному ответу, а каждое из оставшихся правил применяется к результату применения предыдущего.

:::

**Примеры**

- `||example.org^$jsonprune=\$..[one\, "two three"]` удаляет все вхождения ключей one и two three в любом месте JSON-документа.

<details>
<summary>До</summary>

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
<summary>После</summary>

```json
{
    "two": {
        "four five": 45
    }
}
```

</details>

- `||example.org^$jsonprune=\$.a[?(has ad_origin)]` удаляет всех прямых потомков `a`, которые обладают свойством `ad_origin`.

<details>
<summary>До</summary>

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
<summary>После</summary>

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

- `||example.org^$jsonprune=\$.*.*[?(key-eq 'Some key' 'Some value')]` удаляет все элементы на уровне вложенности 3, обладающие свойством Some key, равным Some value.

<details>
<summary>До</summary>

```json
{
    "a": {"b": {"c": {"Some key": "Some value"}, "d": {"Some key": "Other value"}}},
    "e": {"f": [{"Some key": "Some value"}, {"Some key": "Other value"}]}
}
```

</details>

<details>
<summary>После</summary>

```json
{
    "a": {"b": {"d": {"Some key": "Other value"}}},
    "e": {"f": [{"Some key": "Other value"}]}
}
```

</details>

**Вложенные выражения JSONPath**

В AdGuard для Windows, Mac и Android [с CoreLibs][] версии 1.11 или выше выражения JSONPath могут быть использованы как ключи в выражениях фильтра.

- `||example.org^$jsonprune=\$.elems[?(has "\$.a.b.c")]` удаляет всех прямых потомков `elems`, которые обладают свойством, выбираемым JSONPath-выражением `$.a.b.c`.

<details>
<summary>До</summary>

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
<summary>После</summary>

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

- `||example.org^$jsonprune=\$.elems[?(key-eq "\$.a.b.c" "abc")]` удаляет всех прямых потомков `elems`, которые обладают свойством, выбираемым выражением JSONPath `$.a.b.c` со значением, равным `"abc"`.

<details>
<summary>До</summary>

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
<summary>После</summary>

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

:::caution Ограничения

- Правила `$jsonprune` совместимы только с этими модификаторами: `$domain`, `$third-party`, `$strict-third-party`, `$strict-first-party`, `$app`, `$important`, `$match-case` и `$xmlhttprequest`.
- Правила с `$jsonprune` не применяются к ответам размером больше 10 МБ.

:::

:::info Совместимость

Правила с модификатором `$jsonprune` поддерживаются в AdGuard для Windows, AdGuard для Mac и AdGuard для Android с [CoreLibs][] версии 1.10 или выше.

:::

#### **`$xmlprune`** {#xmlprune-modifier}

Правила `$xmlprune` модифицируют ответ на соответствующий запрос, удаляя XML-элементы, которые соответствуют модифицированному выражению [XPath 1.0](https://www.w3.org/TR/1999/REC-xpath-19991116/). Выражение должно возвращать [набор узлов](https://www.w3.org/TR/1999/REC-xpath-19991116/#node-sets). Правила `$xmlprune` не изменяют ответы, которые не являются правильно сформированными XML-документами.

**Синтаксис**

- `||example.org^$xmlprune=expression` удаляет из ответа элементы, соответствующие XPath-выражению `expression`.

Из-за особенностей работы парсинга правил символы `$` и `,` внутри `expression` должны экранироваться символом `\`.

**Исключения**

Базовые URL-исключения не должны отключать правила с модификатором `$xmlprune`. Отключить их можно следующим образом:

- `@@||example.org^$xmlprune` отключает все правила `$xmlprune` для ответов от URL-адресов, соответствующих `||example.org^`.
- `@@||example.org^$xmlprune=text` disables all `$xmlprune` rules with the value of the `$xmlprune` modifier equal to `text` for responses from URLs matching `||example.org^`.

`$xmlprune` также можно отключить с помощью правил-исключений с модификаторами `$document`, `$content` и `$urlblock`.

:::note

Если одному и тому же запросу соответствует несколько правил `$xmlprune`, они применяются в лексикографическом порядке.

:::

**Примеры**

- `||example.org^$xmlprune=/bookstore/book[position() mod 2 = 1]` удаляет книги с нечётными номерами из книжного магазина.

<details>
<summary>До</summary>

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
<summary>После</summary>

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

- `||example.org^$xmlprune=/bookstore/book[year = 2003]` удаляет книги за 2003 год из книжного магазина.

<details>
<summary>До</summary>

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
<summary>После</summary>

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

- `||example.org^$xmlprune=//*/@*` удаляет все атрибуты из всех элементов.

<details>
<summary>До</summary>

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
<summary>После</summary>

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

:::caution Ограничения

- Правила `$xmlprune` совместимы только с этими модификаторами: `$domain`, `$third-party`, `$strict-third-party`, `$strict-first-party`, `$app`, `$important`, `$match-case` и `$xmlhttprequest`.
- Правила с `$xmlprune` не применяются к ответам размером больше 10 МБ.

:::

:::info Совместимость

Правила с модификатором `$xmlprune` поддерживаются в AdGuard для Windows, AdGuard для Mac, AdGuard для Android и AdGuard для Linux с [CoreLibs][] версии 1.15 или выше.

:::

#### **`$network`** {#network-modifier}

По сути, это правила типа Firewall, позволяющие полностью блокировать или разблокировать доступ к указанному удалённому адресу.

1. Правила `$network` соответствуют **только IP-адресам**! Вы не можете использовать их, чтобы блокировать или разблокировать доступ к домену.
2. Чтобы сопоставить адрес IPv6, вы должны использовать сжатый синтаксис, например, использовать `[2001:4860:4860::8888]$network` вместо `[2001:4860:4860:0:0:0:0:8888]$network`.
3. Правило белого списка `$network` заставляет AdGuard обходить данные до соответствующей конечной точки, поэтому никакой дальнейшей фильтрации не будет.
4. Если часть IP начинается и заканчивается символом `/`, она рассматривается как регулярное выражение.

Рекомендуем ознакомиться [с этой статьёй](#regexp-support) для лучшего понимания регулярных выражений.

:::caution Ограничения

Модификатор `$network` можно использовать в правилах только вместе с модификаторами `$app` и `$important`, но не с какими-либо другими модификаторами.

:::

**Примеры**

- `174.129.166.49:3478^$network` блокирует доступ к `174.129.166.49:3478` (но не к `174.129.166.49:34788`).
- `[2001:4860:4860::8888]:443^$network` блокирует доступ к `[2001:4860:4860::8888]:443`.
- `174.129.166.49$network` блокирует доступ к `174.129.166.49:*`.
- `@@174.129.166.49$network` заставляет AdGuard направлять трафик в конечную точку. Никакие другие правила применяться не будут.
- `/.+:3[0-9]{4}/$network` блокирует доступ к диапазанону портов 30000–39999.
- `/8.8.8.(:?8|4)/$network` блокирует доступ к `8.8.8.8` и к `8.8.8.4`.

:::info Совместимость

Только в AdGuard для Windows, Mac и Android есть технические возможности для поддержки правил с модификатором `$network`.

:::

#### **`$permissions`** {#permissions-modifier}

Этот модификатор полностью меняет поведение правила. Когда он применяется, правило не блокирует соответствующий запрос. Вместо этого изменяются заголовки ответа.

:::info

Чтобы использовать правила этого типа, необходимо базовое понимание слоя безопасности [Feature Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Permissions_Policy).

:::

Для запросов, соответствующих правилу `$permissions`, AdGuard усиливает «политику разрешений» ответа, добавляя дополнительную политику, равную содержимому модификатора `$permissions`. Правила `$permissions` применяются независимо от правил любого другого типа. На него могут повлиять **только исключения на уровне документа** (см. раздел с примерами), но никак не другие базовые правила.

**Синтаксис**

Синтаксис значений `$permissions` идентичен [синтаксису](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Permissions-Policy) заголовка `Permissions-Policy` со следующими исключениями:

1. Запятая, разделяющая несколько функций, **должна быть экранирована** — см. примеры ниже.
2. Вместо запятой для разделения функций можно использовать символ вертикальной черты (`|`).

[Список доступных директив](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Permissions-Policy#directives)

Значение `$permissions` может быть пустым в случае правил исключения — смотрите примеры ниже.

**Примеры**

- `||example.org^$permissions=autoplay=()` запрещает автовоспроизведение медиафайлов, запрашиваемых через интерфейс `HTMLMediaElement` на сайте `example.org`.
- `@@||example.org/page/*$permissions=autoplay=()` отключает все правила с модификатором `$permissions`, в точности соответствующим `autoplay=()` на всех страницах, подходящих под паттерн правила. For instance, the rule above. Важно отметить, что правило исключения действует только в случае **точного совпадения значений**. Например, если вы хотите отключить правило `$permissions=a=()\,b=()`, вам нужно правило исключения `@@$permissions=a=()\,b=()`, а **не** `@@$permissions=b=()\,a=()` **или** `@@$permissions=b=()`, потому что `b=()\,a=()` или `b=()` не совпадает с `a=()\,b=()`.
- `@@||example.org/page/*$permissions` отключает все `$permissions`-правила на всех страницах, подходящих под паттерн правила.
- `$domain=example.org|example.com,permissions=storage-access=()\, camera=()` запрещает использование Storage Access API для запроса доступа к неразмеченным куки, а также использование устройств видеоввода на сайтах `example.org` и `example.com`.
- `$domain=example.org|example.com,permissions=storage-access=()|camera=()` делает то же самое — вместо экранированной запятой для разделения функций можно использовать `|`.
- `@@||example.org^$document` или `@@||example.org^$urlblock` отключает все `$permission`-правила на всех страницах, подходящих под паттерн правила.

:::note

Правила `$permissions` действуют только для запросов основного фрейма и подфреймов. Это означает, что они применяются при загрузке страницы или при загрузке iframe.

:::

:::note

Если имеется несколько правил `$permissions`, соответствующих одному и тому же запросу, к ответу для каждого правила будут добавлены несколько заголовков `Permissions-Policy` со своими значениями `$permissions`. Итак, если у вас есть два правила: `||example.org^$permissions=autoplay=()` и `||example.org^$permissions=geolocation=()\,camera=()`, которые соответствуют одному и тому же запросу, ответ будет содержать два заголовка `Permissions-Policy`: `autoplay=()` и `geolocation=()\,camera=()`.

:::

##### Ограничения модификатора `$permissions` {#permissions-modifier-limitations}

:::caution Ограничения

Firefox игнорирует заголовок `Permissions-Policy`. Подробнее см. [на сайте Bugzilla](https://bugzilla.mozilla.org/show_bug.cgi?id=1694922).

:::

:::caution Ограничения

1. В модификаторе `$permissions` запрещён символ `$`.
2. `$permissions` совместим с ограниченным набором модификаторов: `$domain`, `$important`, `$subdocument` и [модификаторами типа контента](#content-type-modifiers).
3. Правила с модификатором `$permissions`, не содержащие [модификаторов типа контента](#content-type-modifiers), будут применяться только к тем запросам, которые имеют тип контента `document`.

:::

:::info Совместимость

- Правила с модификатором `$permissions` поддерживаются в AdGuard для Windows, AdGuard для Mac, AdGuard для Android и AdGuard для Linux [с CoreLibs][] версии 1.11 или выше и в Браузерном расширении AdGuard [с TSUrlFilter][] версии 3.0.0 или выше.
- Разделитель `|` вместо запятой поддерживается в AdGuard для Windows, AdGuard для Mac, AdGuard для Android и AdGuard для Linux [с CoreLibs][] версии 1.14 или выше и в Браузерном расширении AdGuard [с TSUrlFilter][] версии 3.0.0 или выше.

:::

#### **`$redirect`** {#redirect-modifier}

AdGuard способен перенаправлять веб-запросы на локальный «ресурс».

**Синтаксис**

AdGuard использует тот же синтаксис правил фильтрации, что и uBlock Origin. Также он совместим с модификатором ABP `$rewrite=abp-resource`.

`$redirect` — это модификатор для [базовых правил фильтрации](#basic-rules), поэтому правила с этим модификатором поддерживают остальные базовые модификаторы, такие как `$domain`, `$third-party`, `$script` и т. д.

Значение модификатора `$redirect` должно быть именем ресурса, который будет использован для переадресации.

##### Отключение правил `$redirect`

- `||example.org/script.js$script,redirect=noopjs` — это правило перенаправляет все запросы к `example.org/script.js` на ресурс с именем `noopjs`.
- `||example.org/test.mp4$media,redirect=noopmp4-1s` — this rule redirects all requests to `example.org/test.mp4` to the resource named `noopmp4-1s`.
- `@@||example.org^$redirect` отключит все правила `$redirect` для URL-адресов, соответствующих `||example.org^`.
- `@@||example.org^$redirect=nooptext` отключит все правила с `$redirect=nooptext` для любого запроса, который соответствует `||example.org^`.

Больше информации о редиректах и их использовании доступно [на GitHub](https://github.com/AdguardTeam/Scriptlets#redirect-resources).

##### Приоритеты правил `$redirect` {#redirect-rule-priorities}

У правил с `$redirect` более высокий приоритет, чем у обычных базовых правил блокировки. Это означает, что если существует базовое правило блокировки, то правило `$redirect` будет его отменять. У правил белого списка с пометкой `@@` более высокий приоритет, чем у правил `$redirect`. Если базовое правило с модификатором `$important` и правило `$redirect` соответствуют одному и тому же URL-адресу, последнее переопределяется, если оно также не помечено как `$important`.

<!-- Please do not replace `>` by `→` -->

**In short: `$important` > `@@` > `$redirect` > `basic rules`.**

Перейдите [к приоритетам правил](#rule-priorities) для более подробной информации.

##### Ограничения модификатора `$redirect` {#redirect-modifier-limitations}

:::caution Ограничения

В [AdGuard для Chrome MV3][ext-mv3] правила белого списка с `$redirect` не поддерживаются.

:::

:::info Совместимость

- Правила с модификатором `$redirect` не поддерживаются в [AdGuard Content Blocker][mini-android], [AdGuard для iOS][ios-app] и [AdGuard для Safari][mini-mac] .
- `$redirect` в uBlock Origin поддерживает указание приоритета, например, `$redirect=noopjs:42`. AdGuard не поддерживает его и вместо этого просто отбрасывает приоритетный постфикс.

:::

#### **`$redirect-rule`** {#redirect-rule-modifier}

По сути это другое имя [`$redirect`](#redirect-modifier), поскольку он имеет те же значения «перенаправления» и почти аналогичную логику. Разница в том, что `$redirect-rule` применяется только в том случае, если целевой запрос заблокирован другим базовым правилом.

Перейдите [к приоритетам правил](#rule-priorities) для более подробной информации.

Отключение `$redirect-rule` работает точно так же, как для обычных правил `$redirect`. Даже более того, `@@||example.org^$redirect` будет отключать как правило `$redirect`, так и `$redirect-rule`.

**Примеры**

```adblock
||example.org/script.js
||example.org^$redirect-rule=noopjs
```

В этом случае только запросы к `example.org/script.js` будут перенаправлены на `noopjs`. Все остальные запросы к `example.org` останутся без изменений.

:::info Совместимость

Правила с модификатором `$redirect-rule` не поддерживаются в [AdGuard Content Blocker][mini-android], [AdGuard для iOS][ios-app], [AdGuard для Safari][mini-mac] и [AdGuard для Chrome MV3][ext-mv3]. [Обсуждение о том, чтобы добавить поддержку правил `$redirect-rule` в расширения Chrome MV3](https://github.com/w3c/webextensions/issues/493), сейчас открыто.

:::

#### **`$referrerpolicy`** {#referrerpolicy-modifier}

Эти правила позволяют переопределять [политику реферера страницы](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Referrer-Policy). В ответах на соответствующие запросы все заголовки `Referrer-Policy` заменит один заголовок со значением, равным значению модификатора правила сопоставления. Если ответ содержит HTML-документ с тегом `<meta name="referrer"...`, то атрибут `content` этого тега также будет заменён на значение модификатора.

Правило исключения со значением модификатора отключает правило блокировки с тем же значением. Правило исключения без значения модификатора отключает все соответствующие правила политики реферера.

Если запрос соответствует нескольким правилам `$referrerpolicy`, не отключённым исключениями, то применяется только одно из них (какое именно — не уточняется). Правила `$referrerpolicy` без указанных [модификаторов типа контента](#content-type-modifiers) применяются к типам контента `$document` и `$subdocument`.

**Примеры**

- `||example.com^$referrerpolicy=unsafe-url` переопределяет политику referrer для `example.com` с `unsafe-url`.
- `@@||example.com^$referrerpolicy=unsafe-url` отключает предыдущее правило.
- `@@||example.com/abcd.html^$referrerpolicy` отключает все правила `$referrerpolicy` на `example.com/abcd.html`.

:::info Совместимость

Правила с модификатором `$referrerpolicy` поддерживаются в AdGuard для Windows, AdGuard для Mac и AdGuard для Android с [CoreLibs][] версии 1.12 или выше.

:::

#### **`$removeheader`** {#removeheader-modifier}

Правила с модификатором `$removeheader` предназначены для того, чтобы убирать заголовки HTTP-запросов и ответов. The initial motivation for this rule type is to be able to get rid of the `Refresh` header which is often used to redirect users to an undesirable location. Однако применение данного модификатора не ограничивается этим случаем.

Как и в случае с `$csp`, `$redirect`, `$removeparam` и `$cookie`, этот модификатор существует независимо, правила с ним не зависят от обычных базовых правил, то есть регулярные выражения или блокирующие правила никак на них не повлияют. По умолчанию они работают только применительно к заголовкам ответов. Но вы также можете изменить его, чтобы удалить заголовки из HTTP-запросов.

**Синтаксис**

**Базовый синтаксис**

- `||example.org^$removeheader=header-name` убирает заголовок **ответа** с названием `header-name`
- `||example.org^$removeheader=request:header-name` убирает заголовок **запроса** с названием `header-name`

`$removeheader` нечувствителен к регистру, но мы настоятельно рекомендуем всегда использовать нижний регистр.

**Отмена `$removeheader`**

Этот тип правил работает почти так же, как и с модификаторами `$csp` и `$redirect`.

Используйте `@@`, чтобы отменить `$removeheader`:

- `@@||example.org^$removeheader` отменяет **все** правила `$removeheader` для URL-адресов, соответствующих `||example.org^`.
- `@@||example.org^$removeheader=header` отменяет все правила с `$removeheader=header` для любого запроса, соответствующего `||example.org^`.

Правила с `$removeheader` также можно отключить, используя правила-исключения `$document` и `$urlblock`. Но базовые правила-исключения без модификаторов не смогут этого сделать. Например, `@@||example.com^` не отключит `$removeheader=p` для запросов к `example.com`, а `@@||example.com^$urlblock` отключит. A `$removeheader` rule with `$important` that outranks the exception still applies; an exception that also has `$important` outranks it in turn, for example, `@@||example.com^$document,important`.

:::note

В случае, когда несколько правил с `$removeheader` соответствуют одному запросу, мы будем применять их все по очереди.

:::

**Примеры**

- `||example.org^$removeheader=refresh` убирает заголовок `Refresh` из всех HTTP-ответов, возвращённых `example.org` и его поддоменами.
- `||example.org^$removeheader=request:x-client-data` убирает заголовок `X-Client-Data` из всех HTTP-запросов.
- Данный блок правил убирает заголовки `Refresh` и `Location` из всех HTTP-ответов, возвращённых `example.org`, кроме запросов к `example.org/path/*`, для которого заголовки не будут убраны:

    ```adblock
    ||example.org^$removeheader=refresh
    ||example.org^$removeheader=location
    @@||example.org/path/$removeheader
    ```

##### Ограничения модификатора `$removeheader` {#removeheader-modifier-limitations}

:::caution Ограничения

[AdGuard для Chrome MV3][ext-mv3] имеет некоторые ограничения:

- Инверсия и правила белого списка не поддерживаются.
- Группа похожих правил `$removeheader` будет объединена в одно декларативное правило. Например:

    ```bash
    ||testcases.adguard.com$xmlhttprequest,removeheader=p1case1
    ||testcases.adguard.com$xmlhttprequest,removeheader=P2Case1
    $xmlhttprequest,removeheader=p1case2
    $xmlhttprequest,removeheader=P2case2
    ```

    преобразуется в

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

:::caution Ограничения

Этот тип правил может использоваться [**только в доверенных фильтрах**](#trusted-filters).

1. Чтобы избежать потенциальных проблем с безопасностью, `$removeheader` не может убрать следующие заголовки:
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

1. Правила `$removeheader` совместимы только с `$domain`, `$third-party`, `$strict-third-party`, `$strict-first-party`, `$app`, `$important`, `$match-case` и [модификаторами типа контента](#content-type-modifiers), такими как `$script` и `$stylesheet`. Правила с другими модификаторами считаются некорректными и не будут применены.

:::

:::info Совместимость

Правила с модификатором `$removeheader` поддерживаются в AdGuard для Windows, AdGuard для Mac, AdGuard для Android, а также в Браузерном расширении AdGuard для Chrome, Firefox и Edge.

:::

#### **`$removeparam`** {#removeparam-modifier}

:::note

Модификатор `$removeparam` — это полный аналог модификатора `$queryprune`. Поскольку модификатор `$queryprune` считается устаревшим, рекомендуем везде использовать только модификатор `$removeparam`.

:::

Правила с модификатором `$removeparam` предназначены для того, чтобы убирать параметры запроса из URL-адресов. Обратите внимание, что такие правила применяются только к запросам `GET`, `HEAD`, `OPTIONS` и иногда к `POST`.

**Синтаксис**

**Базовый синтаксис**

- `$removeparam=param` removes query parameter with the name `param` from URLs of any request, e.g. a request to `https://example.com/page?param=1&another=2` will be transformed into `https://example.com/page?another=2`.

**Регулярные выражения**

Вы также можете использовать регулярные выражения, чтобы выбрать нужные параметры запроса или их значения:

- `$removeparam=/regexp/[options]` убирает из URL-адреса любого запроса все параметры, соответствующие заданному регулярному выражению `regexp`. Unlike basic syntax, it means *"remove query parameters normalized to a `name=value` string which match the `regexp` regular expression"*. `[options]` — это список опций регулярного выражения. На данный момент поддерживается только вариант `i`, который делает совпадение нечувствительным к регистру.

**Экранирование специальных символов**

Специальные символы должны быть закодированы в правиле URL, чтобы правильно соответствовать тексту URL.

Например, чтобы удалить `?$param=true`, вы должны использовать правило `$removeparam=%24param`.

:::note

Пробелы и запятые также должны быть закодированы в URL, в противном случае правило не будет соответствовать URL. Однако `.`, `-`, `_` и `~` следует использовать как есть, поскольку они не помечены как зарезервированные символы в кодировке URL.

:::

Не забывайте экранировать специальные символы, такие как `.` в регулярных выражениях. Используйте для этого символ `\`. Например, экранированная точка должна выглядеть так: `\.`.

:::note

Правила с регулярными выражениями применяются как к названию, так и к значению параметра. Чтобы свести к минимуму ошибки, рекомендуется начинать каждое регулярное выражение с `/^`, если только вы не хотите специально работать со значениями параметров.

:::

**Удалите все параметры запроса**

Укажите «‎голый» `$removeparam`, чтобы удалить все параметры запроса:

- `||example.org^$removeparam` удаляет все параметры запроса из URL-адресов, соответствующих правилу `||example.org^`.

**Инверсия**

Используйте `~`, чтобы применить инверсию:

- `$removeparam=~param` удаляет все параметры запроса, кроме `param`.
- `$removeparam=~/regexp/` удаляет все параметры запроса, которые не совпадают с заданным регулярным выражением `regexp`.

:::note

Если `~` не встречается в начале правила, то в тексте оно рассматривается как символ.

:::

**Исключение правил с `$removeparam`**

Этот тип правил работает практически так же, как и в случае с модификаторами [`$csp`](#csp-modifier) и [`$redirect`](#redirect-modifier).

Используйте `@@`, чтобы исключить правило с `$removeparam`:

- `@@||example.org^$removeparam` не даёт применять правила с `$removeparam` для URL, соответствующих `||example.org^`.
- `@@||example.org^$removeparam=param` не даёт применять правила с `$removeparam=param` для запросов к `||example.org^`.
- `@@||example.org^$removeparam=/regexp/` не даёт применять правила с `$removeparam=/regexp/` для запросов к `||example.org^`.

**Несколько правил, соответствующих одному запросу**

В случае, когда несколько правил с `$removeparam` соответствуют одному запросу, они все будут применены по очереди.

**Примеры**

```adblock
$removeparam=/^(utm_source|utm_medium|utm_term)=/
$removeparam=/^(utm_content|utm_campaign|utm_referrer)=/
@@||example.com^$removeparam
```

С помощью этих правил некоторые [UTM-параметры](https://en.wikipedia.org/wiki/UTM_parameters) будут удалены из любого запроса, за исключением запросов к `example.com`, которые не будут удалены вообще. Например, `http://google.com/page?utm_source=s&utm_referrer= fb.com&utm_content=img` будет преобразован в `http://google.com/page`, но на `http://example.com/page?utm_source=s&utm_referrer=fb.com&utm_content=img` правило блокировки не повлияет.

- `$removeparam=utm_source` удаляет параметр `utm_source` из всех запросов.

- `$removeparam=/utm_.*/` removes all `utm_* query` parameters from URL queries of any request, e.g. a request to `https://example.com/page?utm_source=test` will be transformed to `https://example.com/page`.

- `$removeparam=/^utm_source=campaign$/` удаляет параметр `utm_source` со значением `campaign`. Не затрагивает другие параметры `utm_source`.

**Исключение правила с `$removeparam` и замена его другим**

```adblock
$removeparam=/^(gclid|yclid|fbclid)=/
@@||example.com^$removeparam=/^(gclid|yclid|fbclid)=/
||example.com^$removeparam=/^(yclid|fbclid)=/
```

Эти правила удаляют Click ID Google, Яндекса и Facebook из всех запросов. Есть одно исключение: Google Click ID (gclid) не будет удалён из запросов к example.com.

**Исключение правила с `$removeparam` для всех параметров**

```adblock
$removeparam=/^(utm_source|utm_medium|utm_term)=/
$removeparam=/^(utm_content|utm_campaign|utm_referrer)=/
@@||example.com^$removeparam
```

Эти правила удаляют указанные UTM-параметры из всех запросов, кроме запросов к `example.org`.

Правила с `$removeparam` также можно отключить с помощью правил исключений с `$document` и `$urlblock`. Но базовые правила исключений без модификаторов не могут этого сделать. Например, `@@||example.com^` не отключит `$removeparam=p` для запросов к **example.com**, а вот `@@||example.com^$urlblock` — отключит. A `$removeparam` rule with `$important` that outranks the exception still applies; an exception that also has `$important` outranks it in turn, for example, `@@||example.com^$document,important`.

##### Ограничения модификатора `$removeparam` {#removeparam-modifier-limitations}

:::caution Ограничения

[AdGuard для Chrome MV3][ext-mv3] имеет некоторые ограничения:

- Regular expressions, inversion (`$removeparam=~param`), and exception rules with `$removeparam`, such as `@@||example.com^$removeparam`, are not supported.
- Каждое правило `$removeparam` с именованным параметром получает собственное декларативное правило с учитывающим параметры `urlFilter` (например, `^utm_source=`). Chrome DNR применяет перенаправление только один раз за навигацию, поэтому без этого сработало бы только правило с наивысшим приоритетом, а остальные были бы пропущены. Учитывающий параметры фильтр `urlFilter` обеспечивает срабатывание каждого правила только при наличии целевого параметра, формируя цепочку перенаправлений — по одному параметру удаляется на каждом переходе, — пока все не будут удалены. Chrome допускает до 20 переходов за одну навигацию, чего достаточно для реально используемых URL-адресов отслеживания. Эти переходы невидимы для пользователей. Пример:

    ```bash
    ||testcases.adguard.com$xmlhttprequest,removeparam=p1case1
    ||testcases.adguard.com$xmlhttprequest,removeparam=p2case1
    ||testcases.adguard.com$xmlhttprequest,removeparam=P3Case1
    $xmlhttprequest,removeparam=p1case2
    ```

    преобразуется в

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

:::caution Ограничения

1. Правила с модификатором `$removeparam` могут использоваться [**только в доверенных фильтрах**](#trusted-filters).
1. Правила с `$removeparam` совместимы с [базовыми модификаторами](#basic-rules-basic-modifiers), [модификаторами типа контента](#content-type-modifiers), а также с модификаторами `$important` и `$app`. Правила с любыми другими модификаторами считаются некорректными и не будут применены.
1. Хотя модификатор `$domain` классифицируется как базовый, он несовместим с правилами `$removeparam` в расширении Manifest V3.
1. Правила `$removeparam`, не содержащие [модификаторов типа контента](#content-type-modifiers), будут применяться только к тем запросам, где тип контента `document`.

:::

:::info Совместимость

- Правила с модификатором `$removeparam` поддерживаются в AdGuard для Windows, AdGuard для Mac, AdGuard для Android и AdGuard для Linux с [CoreLibs][] версии 1.7 или выше, а также в Браузерном расширении AdGuard версии 3.6 или выше.
- Синтаксис `$removeparam` для регулярных выражений поддерживается в AdGuard для Windows, AdGuard для Mac и AdGuard для Android с [CoreLibs][] версии 1.8 или выше, а также в Браузерном расширении AdGuard версии 4.0 или выше.
- Запросы `POST` поддерживаются только в AdGuard для Windows, Mac и Android с [CoreLibs][] версии 1.10 или выше, и в Браузерном расширении AdGuard с [TSWebExtension][] версии 0.4.6 или выше.

:::

#### **`$replace`** {#replace-modifier}

Этот модификатор полностью меняет поведение правила. Когда он применяется, правило не блокирует запрос. Вместо этого ответ модифицируется.

Вам потребуется знание регулярных выражений, чтобы использовать модификатор `$replace`.

**Функции**

- Правила с `$replace` применяются к любому текстовому ответу, но не применяются к binary (`media`, `image`, `object` и т. д.).
- Правила с `$replace` не применяются к ответам размером больше 10 МБ.
- Правила с `$replace` обладают более высоким приоритетом, чем другие базовые правила, **включая** правила исключения. Если запрос соответствует двум различным правилам, одно из которых имеет модификатор `$replace`, применится именно это правило.
- Правила исключений уровня document с модификаторами `$content` или `$document` отменяют срабатывание правил `$replace`, даже если запрос им соответствует.
- Прочие правила исключений уровня document (с модификаторами `$generichide`, `$elemhide` или `$jsinject`) применяются вместе с правилами `$replace`. Это означает, что вы можете изменять содержимое страницы при помощи правила `$replace` и отключить косметические правила там же.

Значение `$replace` может быть пустым в случае правил исключений. Более подробную информацию вы найдёте в разделе с примерами.

**Несколько правил, соответствующих одному запросу**

В случае, когда несколько правил `$replace` соответствуют одному запросу, мы применим каждое из них. **Правила будут применяться в алфавитном порядке.**

**Синтаксис**

В целом синтаксис `$replace` аналогичен замене регулярными выражениями [в Perl](https://perldoc.perl.org/perlrequick.html#Search-and-replace).

```text
replace = "/" regexp "/" replacement "/" modifiers
```

- **`regexp`** — регулярное выражение.
- **`replacement`** — строка, которая будет использована для замены строки в соответствии с `regexp`.
- **`modifiers`** — a regular expression flags. Например, `i` — поиск без учёта регистра, `s` — режим одной строки.

В значении `$replace` необходимо экранировать два символа: запятую `,` и знак доллара `$`. Используйте для этого обратный слеш `\`. Например, экранированная запятая будет выглядеть так: `\,`.

**Примеры**

```adblock
||example.org^$replace=/(<VAST[\s\S]*?>)[\s\S]*<\/VAST>/\$1<\/VAST>/i
```

У этого правила три части:

- `regexp` (регулярное выражение) — `(<VAST(.|\s)*?>)(.|\s)*<\/VAST>`;
- `replacement` (замена) — `\$1<\/VAST>` где `$` экранируется;
- `modifiers` (флаги регулярных выражений) — `i` для поиска без учёта регистра.

You can see how this rule works here: https://regexr.com/3cesk

**Несколько правил с `$replace`**

1. `||example.org^$replace=/X/Y/`
2. `||example.org^$replace=/Z/Y/`
3. `@@||example.org/page/*$replace=/Z/Y/`

- Правила 1 и 2 будут применены ко всем запросам, отправленным к `example.org`.
- Правило 2 отключено для запросов, соответствующих `||example.org/page/`, **но правило 1 при этом всё равно работает!**

**Отключение правил с `$replace`**

- `@@||example.org^$replace` отключит все правила `$replace`, соответствующие `||example.org^`.
- `@@||example.org^$document` или `@@||example.org^$content` отключит все правила `$replace`, **исходящие** со страниц домена `example.org`, **включая саму эту страницу**.

:::caution Ограничения

- Правила с модификатором `$replace` могут использоваться [**только в доверенных фильтрах**](#trusted-filters).
- Правила с `$replace` не применяются к ответам размером больше 10 МБ. Для Браузерного расширения AdGuard это ограничение действует начиная с версии 5.2.

:::

:::info Совместимость

Правила с модификатором `$replace` поддерживаются в AdGuard для Windows, AdGuard для Mac, AdGuard для Android, а также в Браузерном расширении AdGuard для Firefox. Другие расширения не могут модифицировать содержимое страниц на сетевом уровне, поэтому там эти правила не работают.

:::

#### **`$urltransform`** {#urltransform-modifier}

Правила `$urltransform` позволяют изменять URL-адрес запроса, заменяя текст, соответствующий регулярным выражениям.

**Функции**

- Правила `$urltransform` обычно применяются только к частям URL-адреса, относящимся к пути и запросу, одно исключение см. ниже.
- `$urltransform` не будет применяться, если исходный URL-адрес заблокирован другими правилами.
- `$urltransform` будет применяться перед правилами `$removeparam`.

Значение `$urltransform` может быть пустым для правил исключений.

**Несколько правил, соответствующих одному запросу**

Если несколько правил `$urltransform` соответствуют одному запросу, они применяются поочередно в лексикографическом порядке, при этом каждое правило применяется к результату предыдущего.

**Синтаксис**

Значение `$urltransform` представляет собой последовательность из одного или нескольких преобразований, разделённых символом `|`. Первое преобразование применяется к входному URL-адресу. Каждое из следующих преобразований применяется к результату предыдущего. Результатом неудачного преобразования (например, если не удалось декодировать Base64 или при подстановке не было найдено совпадений) будут исходные данные без изменений. Формально:

```text
urltransform = transforms
transforms = transform | transform "|" transforms
transform = substitute | decode
substitute = "/" regexp "/" replacement "/" modifiers
decode = "b64" | "pct"
```

- **`substitute`** аналогичен замене с использованием регулярных выражений [в Perl](https://perldoc.perl.org/perlrequick.html#Search-and-replace).
    - **`regexp`** — регулярное выражение.
    - **`replacement`** — строка, которая заменяет всё, что соответствует `regexp`. `$1`, `$2` и т. д. в строке замены заменяются содержимым соответствующей группы захваченного.
    - **`modifiers`** — флаги регулярного выражения, например `i` для поиска без учёта регистра.
- **`b64`** — decodes a [Base64-encoded](https://datatracker.ietf.org/doc/html/rfc4648) string, both the default and the URL-safe alphabets are supported.
- **`pct`** — декодирует строку с [процентным кодированием](https://datatracker.ietf.org/doc/html/rfc3986#section-2.1).

В значении `$urltransform` необходимо экранировать два символа: запятую `,` и знак доллара `$`. Для этого используйте обратный слеш `\`. Например, экранированная запятая будет выглядеть так: `\,`.

:::info Совместимость

Продукты AdGuard, использующие [CoreLibs][] версии ниже 1.20, поддерживают только одно преобразование `substitute` для значения модификатора `$urltransform`.

:::

**Изменение происхождения**

:::info Совместимость

This section only applies to AdGuard for Windows, AdGuard for Mac, AdGuard for Android, and AdGuard for Linux with [CoreLibs][] v1.17 or later, and to [AdGuard Browser Extension][ext-chr] v5.5 or later.

:::

Как указано выше, обычно правилам `$urltransform` разрешено изменять только части пути и запроса URL-адреса. However, if the value of the `$urltransform` modifier begins with the string `/^http`, then the full URL becomes the input for, and can be modified by, the rule. Такое правило не будет применяться, если преобразование URL не может быть выполнено с помощью HTTP-перенаправления (например, если метод запроса — `POST`).

**Примеры**

```adblock
||example.org^$urltransform=/(pref\/).*\/(suf)/\$1\$2/i
```

У этого правила три части:

- `regexp` — `(pref\/).*\/(suf)`;
- `replacement` — `\$1\$2`, где `$` экранируется;
- `modifiers` (флаги регулярных выражений) — `i` для поиска без учёта регистра.

**Несколько правил с `$urltransform`**

1. `||example.org^$urltransform=/X/Y/`
2. `||example.org^$urltransform=/Z/Y/`
3. `@@||example.org/page/*$urltransform=/Z/Y/`

- Правила 1 и 2 будут применены ко всем запросам, отправленным к `example.org`.
- Правило 2 отключено для запросов, соответствующих `||example.org/page/`, **но правило 1 при этом всё равно работает!**

**Повторное сопоставление правил после преобразования URL**

После применения всех соответствующих правил `$urltransform` преобразованный запрос будет сопоставлен со всеми остальными правилами:

Например, при следующих правилах:

```adblock
||example.com^$urltransform=/firstpath/secondpath/
||example.com/secondpath^
```

запрос к `https://example.com/firstpath` будет заблокирован.

**Отключение правил с `$urltransform`**

- `@@||example.org^$urltransform` отключит все правила с `$urltransform`, где есть `||example.org^`.
- `@@||example.org^$urltransform=/Z/Y/` отключит правило с `$urltransform=/Z/Y/` для любого запроса, соответствующего `||example.org^`.

Правила с `$urltransform` также можно отключить, используя правила исключений с `$document` и `$urlblock`. Но базовые правила исключений без модификаторов не могут этого сделать. Например, `@@||example.com^` не отключит `$urltransform=/X/Y/` для запросов к **example.com**, а `@@||example.com^$urlblock` отключит.

**Пример правила для очистки партнерских ссылок**

Многие сайты используют отслеживающие URL-адреса для мониторинга кликов перед перенаправлением на непосредственно запрашиваемый адрес. Эти URL содержат маркетинговые параметры и аналитические токены, которые можно удалить, чтобы повысить конфиденциальность.

Ниже показано, как получить чистую целевую ссылку, чтобы обойти отслеживающие сайты и сразу перейти на нужную страницу.

In our first example, the destination URL is percent-encoded:

 1. The initial URL (with click tracking): `https://www.aff.example.com/visit?url=https%3A%2F%2Fwww.somestore.com%2F&ref=ref-123`
 1. The website you want to visit: `https://www.somestore.com/`

Чтобы очистить URL-адрес, извлеките закодированный адрес назначения из параметра `url` и декодируйте его с помощью преобразования `pct`:

```adblock
/^https?:\/\/(?:[a-z0-9-]+\.)*?aff\.example\.com\/visit\?url=/$urltransform=/^https?:\/\/(?:[a-z0-9-]+\.)*?aff\.example\.com\/visit\?url=([^&]*).*/\$1/|pct
```

The first transformation extracts `https%3A%2F%2Fwww.somestore.com%2F`, and `pct` decodes it to `https://www.somestore.com/`.

If the full target URL with a tracking parameter is Base64-encoded, the same approach can be used with the `b64` transformation, followed by another substitution that removes the tracking parameter:

 1. Исходный URL (с отслеживанием кликов): `https://www.aff.example.com/visit?url=aHR0cHM6Ly93d3cuc29tZXN0b3JlLmNvbS8/cmVmPXJlZi0xMjM=`
 1. The website you want to visit: `https://www.somestore.com/`

```adblock
/^https?:\/\/(?:[a-z0-9-]+\.)*?aff\.example\.com\/visit\?url=/$urltransform=/^https?:\/\/(?:[a-z0-9-]+\.)*?aff\.example\.com\/visit\?url=([^&]*).*/\$1/|b64|/[?&]ref=[^&]*//
```

Первое преобразование извлекает `aHR0cHM6Ly93d3cuc29tZXN0b3JlLmNvbS8/cmVmPXJlZi0xMjM=`, а `b64` декодирует его в `https://www.somestore.com/?ref=ref-123`. В результате последней замены удаляется параметр отслеживания `ref`.

:::осторожно Изменение источника

Обратите внимание, что в обоих правилах значение `$urltransform` начинается с `/^http`, поэтому преобразуется полный URL-адрес запроса. Без этого префикса можно преобразовать только путь и параметры запроса URL-адреса.

:::

Теперь отслеживающие ссылки будут автоматически очищаться, что позволит переходить на целевой сайт сразу без отслеживания.

:::caution Ограничения

Правила с модификатором `$urltransform` могут использоваться [**только в доверенных фильтрах**](#trusted-filters).

`$urltransform` совместим только с `$domain`, `$third-party`, `$important`, `$match-case`, `$badfilter`, `$to`, `$method`, `$popup`, `$denyallow` и [модификаторами типа контента](#content-type-modifiers). Правила, использующие любые другие модификаторы, считаются недопустимыми и отбрасываются.

Правила `$urltransform` без [модификаторов типа содержимого](#content-type-modifiers) будут соответствовать только запросам, у которых тип содержимого — `document`.

:::

:::info Совместимость

Правила с модификатором `$urltransform` поддерживаются в AdGuard для Windows, AdGuard для Mac, AdGuard для Android и AdGuard для Linux с [CoreLibs][] версии 1.15 или выше.

Правила `$urltransform` с [модификаторами типа контента](#content-type-modifiers) поддерживаются начиная с версии [CoreLibs][] 1.19. В более ранних версиях модификаторы типа содержимого не допускались с `$urltransform`.

Правила с модификаторами `$urltransform` модификатором и [модификаторами content-type](#content-type-modifiers) также поддерживаются расширением [AdGuard Browser Extension][ext-chr] версии 5.5 и выше, а также [AdGuard для Chrome MV3][ext-mv3] версии 5.5 и выше с [некоторыми ограничениями](#urltransform-modifier-limitations).

:::

##### Ограничения модификатора `$urltransform` {#urltransform-modifier-limitations}

:::caution Ограничения

В [AdGuard для Chrome MV3][ext-mv3] модификатор `$urltransform` имеет следующие ограничения:

1. **Без этапов декодирования** — преобразования конвейера, содержащие этапы `b64` (декодирование Base64) или `pct` (процентное декодирование), не поддерживаются и будут отброшены.
2. **Без глобальной замены** — заменяется только **первое совпадение**. Флаг `/g` (глобальный) игнорируется. Обычно это не является проблемой для преобразований полного URL-адреса, привязанных с помощью `^`, однако шаблоны только для пути, в которых предполагается замена всех вхождений, заменят лишь первое из них.
3. **Одно перенаправление на запрос** — если одному запросу соответствуют несколько правил `$urltransform`, применяется только правило с наивысшим приоритетом. В CoreLibs все правила сопоставления применяются последовательно.
:::

#### **`$reason`** {#reason-modifier}

Модификатор `$reason` позволяет добавить собственное поясняющее сообщение, которое будет отображаться на странице блокировки, когда запрос блокируется этим правилом. This modifier only works with the `$document` content-type modifier or `$all`.

**Ограничения на количество символов и требования к экранированию:**

- Максимальная длина текста причины не ограничена
- В тексте причины разрешены все символы
- Специальные символы (кавычки, запятые, косая черта, ...) должны быть правильно экранированы с помощью обратной косой черты (`\`)

**Предопределённые локализуемые токены:**

Вместо собственного текста можно использовать предопределённые токены, которые будут автоматически локализованы:

- `malicious` — для вредоносного контента
- `tracker` — для отслеживающего контента
- `disreputable` — для контента с сомнительной репутацией

**Примеры**

```adblock
||example.com^$document,reason="Трекер"
||example.com^$document,reason="Вредоносный сайт заблокирован фильтром безопасности"
||ads.example.com^$document,reason="Этот сайт содержит скрипты отслеживания"
||malware.example.com^$document,reason="Сайт заблокирован: \"Известный распространитель вредоносного ПО\""
||tracking.example.com^$document,reason=неблагонадёжный
||analytics.example.com^$document,reason=трекер
```

:::info Совместимость

- Rules with the `$reason` modifier are supported by AdGuard for Windows, AdGuard for Mac, AdGuard for Android, and AdGuard for Linux with [CoreLibs][] v1.20 or later.
- Rules with the `$reason` modifier are supported by [AdGuard Browser Extension][ext-chr], [AdGuard for Chromium MV3][ext-mv3], and [AdGuard for Firefox][ext-ff] v5.7 or later.
- AdGuard for iOS and AdGuard Mini for Mac do not support this modifier: Safari cannot show a custom blocking page. SafariConverterLib will discard the modifier during conversion (see [SafariConverterLib#83](https://github.com/AdguardTeam/SafariConverterLib/issues/83)).
- AdGuard Mini for Android does not support these rules.

:::

#### **`noop`** {#noop-modifier}

Модификатор `noop` не делает ничего и используется только для того, чтобы улучшить читаемость правил. Он состоит из последовательности символов нижнего подчёркивания (`_`) произвольной длины и может фигурировать в правиле так часто, как это необходимо.

**Примеры**

```adblock
||example.com$_,removeparam=/^ss\\$/,_,image
||example.com$replace=/bad/good/,___,~third-party
```

:::info Совместимость

Правила с модификатором `noop` не поддерживаются в AdGuard Content Blocker.

:::

#### **`$empty` (устаревший)** {#empty-modifier}

:::caution Скоро устареет

Этот модификатор считается устаревшим. Вместо него теперь используется [модификатор `$redirect`](#redirect-modifier). Правила с `$empty` всё ещё поддерживаются и преобразуются в `$redirect=nooptext`, но в будущем перестанут поддерживаться.

:::

Обычно заблокированный запрос выглядит для браузера как ошибка сервера. В случае применения модификатора `$empty` AdGuard эмулирует пустой ответ сервера со статусом `200 OK`.

**Примеры**

- `||example.org^$empty` возвращает пустой ответ для всех запросов к домену `example.org` и всех его поддоменов.

:::info Совместимость

Правила с модификатором `$empty` не поддерживаются в AdGuard Content Blocker, AdGuard для iOS и AdGuard для Safari.

:::

#### **`$mp4` (устаревший)** {#mp4-modifier}

:::caution Скоро устареет

Этот модификатор считается устаревшим. Вместо него теперь используется [модификатор `$redirect`](#redirect-modifier). Правила с `$mp4` всё ещё поддерживаются и преобразуются в `$redirect=noopmp4-1s,media`, но в будущем перестанут поддерживаться.

:::

В качестве ответа на заблокированный запрос AdGuard возвращает короткую видео-заглушку.

**Примеры**

- `||example.com/videos/$mp4` блокирует загрузку видео с адресов `||example.com/videos/*` и заменяет ответ на видео-заглушку.

:::info Совместимость

Правила с модификатором `$mp4` не поддерживаются в AdGuard Content Blocker, AdGuard для iOS и AdGuard для Safari.

:::

### Приоритеты правил {#rule-priorities}

Каждое правило имеет свой приоритет, что необходимо, когда запросу соответствует несколько правил и фильтрующий механизм должен выбрать одно из них. Приоритет измеряется целым положительным числом.

:::note Конфликты

Когда два правила с одинаковым приоритетом соответствуют одному и тому же запросу, реализация механизма фильтрации определяет, какое из них будет выбрано.

:::

:::info

Концепция приоритетов правил становится всё более важной в свете Manifest V3, поскольку существующие правила должны быть преобразованы в правила declarativeNetRequest.

:::

#### Расчёт приоритетов

Для расчёта приоритета мы разделили модификаторы на разные группы. Эти группы ранжируются по степени приоритетности, от низшей к высшей. Модификатор, существенно сужающий область действия правила, увеличивает вес его общего приоритета. И наоборот, если правило применяется к более широкому кругу запросов, то его приоритет снижается.

Следует отметить, что существуют случаи, когда модификатор с одним параметром имеет более высокий приоритет, чем тот, у которого много параметров. Например, в случае `$domain=example.com|example.org` правило, включающее два домена, имеет несколько более широкую область действия, чем правило с одним указанным доменом, поэтому его приоритет ниже.

Базовый приоритет любого правила равен 1. Если вычисленный приоритет — число с плавающей точкой, то оно будет **округлено в большую сторону** до наименьшего целого числа, большего или равного вычисленному приоритету.

:::info Совместимость

- Понятие приоритета было введено [в TSUrlFilter][] 2.1.0 и [CoreLibs][] 1.13. До этого в AdGuard не было специального алгоритма вычисления приоритетов, и обработка конфликтов могла отличаться в зависимости от продукта и версии AdGuard.
- AdGuard для iOS, Safari и AdGuard Content Blocker зависят от реализации браузера и не могут следовать указанным здесь правилам.

:::

:::note

Псевдонимы-модификаторы (`1p`, `3p` и т. д.) не входят в эти категории, однако они используются в движке для вычисления приоритета правила.

:::

#### Базовые модификаторы, наличие каждого добавляет 1 к приоритету {#priority-category-1}

<!-- Please keep them sorted -->

- [`$app`](#app-modifier) с исключаемыми приложениями с использованием `~`,
- [`$denyallow`](#denyallow-modifier),
- [`$domain`](#domain-modifier) с исключаемыми доменами с использованием `~`,
- [`$match-case`](#match-case-modifier),
- [`$method`](#method-modifier) с исключаемыми методами с использованием `~`,
- [`$strict-first-party`](#strict-first-party-modifier),
- [`$strict-third-party`](#strict-third-party-modifier),
- [`$third-party`](#third-party-modifier),
- [`$to`](#to-modifier),
- ограниченные модификаторы [сontent-type](#content-type-modifiers) с `~`.

При работе с исключаемым доменом, приложением, методом или типом содержимого мы добавляем **1 балл** за существование самого модификатора, независимо от количества исключаемых доменов или типов содержимого. Это связано с тем, что область действия правила и так бесконечно широка. Проще говоря, запрещая несколько доменов, модификаторов content-type, методов или приложений, мы лишь немного сужаем область действия правила.

#### Определённые модификаторы content-type, методы, заголовки, $all, $popup, специальные исключения {#priority-category-2}

Все правильные типы контента:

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

Сюда также входят правила, которые неявно добавляют все типы контента:

- [`$all`](#all-modifier);

Или правила, которые неявно добавляют модификатор `$document`:

- [`$popup`](#popup-modifier);

Или некоторые специальные исключения, которые неявно добавляют `$document,subdocument`:

<!-- Please keep them sorted -->

- [`$content`](#content-modifier),
- [`$elemhide`](#elemhide-modifier),
- [`$extension`](#extension-modifier),
- [`$genericblock`](#genericblock-modifier),
- [`$generichide`](#generichide-modifier),
- [`$jsinject`](#jsinject-modifier),
- [`$specifichide`](#specifichide-modifier),
- [`$urlblock`](#urlblock-modifier);

Или методы, разрешённые модификатором [`$method`](#method-modifier).

Или правила с [`$header`](#header-modifier).

Наличие любых модификаторов content-type добавляет `(50 + 50 / N)`, где `N` — количество модификаторов, например: `||example.com^$image,script` добавит `50 + 50 / 2 = 50 + 25 = 75` к общему весу правила.

`$all` также относится к этой категории, поскольку он неявно добавляет все модификаторы content-type, например, `$document,subdocument,image,script,media,<etc>` + `$popup`.

К этой категории относится и `$popup`, поскольку неявно добавляет модификатор `$document`. Аналогично, конкретные исключения добавляют `$document,subdocument`.

If there is a `$method` modifier in the rule with allowed methods it adds `(50 + 50 / N)`, where `N` is the number of methods allowed, for example: `||example.com^$method=GET|POST|PUT` will add `50 + 50 / 3 = 50 + 16.6 = 67` to the total weight of the rule.

Если в правиле есть модификатор `$header`, то он добавляет `50`.

#### `$domain` или `$app` с разрешёнными доменами или приложениями {#priority-category-3}

Specified domains through `$domain` or specified applications through `$app` add `100 + 100 / N`, where `N` is the number of modifier values for example: `||example.com^$domain=example.com|example.org|example.net` will add `100 + 100 / 3 = 134.3 = 135` or `||example.com^$app=org.example.app1|org.example.app2` will add `100 + 100 / 2 = 151` or `||example.com^$domain=example.com,app=org.example.app1|org.example.app2` will add `100 + 100/1` ($domain part) and `100 + 100/2` ($app part), totaling `350`.

Значения модификаторов regexps или tld будут интерпретироваться как обычные записи вида `example.com` и считаться по одному, например: `||example.com^$domain=example.*` будет добавлено `100 + 100 / 1 = 200` или `||example.com^$domain=example.*|adguard.*` будет добавлено `100 + 100 / 2 = 150`.

#### Правила `$redirect` {#priority-category-6}

<!-- Please keep them sorted -->

- [`$redirect`](#redirect-modifier),
- [`$redirect-rule`](#redirect-rule-modifier).

Каждое из них добавляет `10^3` к приоритету правила.

#### Особые исключения {#priority-category-4}

<!-- Please keep them sorted -->

- [`$content`](#content-modifier),
- [`$elemhide`](#elemhide-modifier),
- [`$extension`](#extension-modifier),
- [`$genericblock`](#genericblock-modifier),
- [`$generichide`](#generichide-modifier),
- [`$jsinject`](#jsinject-modifier),
- [`$specifichide`](#specifichide-modifier),
- [`$urlblock`](#urlblock-modifier);

Каждое из них добавляет `10^4` к приоритету.

As well as exception with [`$document modifier`](#document-modifier): because it's an alias for `$elemhide,content,jsinject,urlblock,extension`. Оно добавит `10^4` для каждого модификатора из [верхнего списка](#priority-category-4), `10^4 * 5` в сумме.

Кроме того, каждое из этих исключений неявно добавляет два разрешённых модификатора типа контента: `$document,subdocument`.

#### Правила белого списка {#priority-category-5}

Модификатор `@@` добавляет `10^5` к приоритету правила.

#### Правила `$important` {#priority-category-7}

Модификатор [`$important`](#important-modifier) добавляет `10^6` к приоритету правила.

#### Правила, для которых нет веса приоритета {#priority-category-extra}

[Прочие модификаторы](#advanced-capabilities), которые должны выполнять дополнительную пост- или предобработку запросов, ничего не добавляют к приоритету правил.

:::note

Модификатор [`$replace`](#replace-modifier) имеет приоритет над всеми блокирующими правилами категорий 1–3, а также над правилами исключений из категорий 3–5, **кроме** [`$content`](#content-modifier), поскольку исключение с модификатором `$content` отменяет все правила `$replace`.

:::

#### Примеры

1. `||example.com^`

    Вес правила без модификаторов: `1`.

1. `||example.com^$match-case`

    Вес правила: базовый вес + вес модификатора из [категории 1](#priority-category-1): `1 + 1 = 2`.

1. `||example.org^$removeparam=p`

    Вес правила: базовый вес + 0, так как $removeparam [не участвует](#priority-category-extra) в расчёте приоритета: `1 + 0 = 1`.

1. `||example.org^$document,redirect=nooptext`

    Вес правила: базовый вес + допустимый тип содержимого, [категория 3](#priority-category-3) + $redirect из [категории 6](#priority-category-6): `1 + (100 + 100 / 1) + 1000 = 1201`.

1. `@@||example.org^$removeparam=p,document`

    Вес правила: базовый вес + правило белого списка, [категория 5](#priority-category-5) + 0, потому что $removeparam [не участвует](#priority-category-extra) в расчёте приоритета + разрешённый тип контента, [категория 2](#priority-category-2): `1 + 10000 + 0 + (50 + 50 / 1) = 10101`.

1. `@@||example.com/ad/*$domain=example.org|example.net,important`

    Вес правила: базовый вес + правило белого списка, [категория 5](#priority-category-5) + важное правило, [категория 7](#priority-category-7) + разрешённые домены, [категория 3](#priority-category-3): `1 + 10000 + 1000000 + (100 + 100 / 2) = 1010152`.

1. `@@||example.org^$document` without additional modifiers is an alias for `@@||example.com^$elemhide,content,jsinject,urlblock,extension`

    Вес правила: базовый вес + специфические исключения, [категория 4](#priority-category-4) + два разрешённых типа контента (document и subdocument), [категория 2](#priority-category-2): `1 + 10000 * 4 + (50 + 50 / 2) = 40076`.

1. `*$script,domain=a.com,denyallow=x.com|y.com`

    Вес правила: базовый вес + разрешённый тип контента, [категория 2](#priority-category-2) + разрешённый домен, [категория 3](#priority-category-3) + отказ, [категория 1](#priority-category-1): `1 + (50 + 50/1) + (100 + 100 / 1) + 1 = 303`.

1. `||example.com^$all` — alias to `||example.com^$document,subdocument,image,script,media,etc. + $popup`

    Вес правила: базовый вес + всплывающее окно ([категория 1](#priority-category-1)) + разрешённые типы контента ([категория 2](#priority-category-2)): `1 + 1 + (50 + 50/12) = 55`.

## Другие правила {#non-basic-rules}

Базовых правил может быть недостаточно для блокировки рекламы. Иногда для этого требуется скрыть какой-нибудь элемент или изменить часть HTML-кода страницы, при этом ничего не сломав. Для этого предназначены правила, описанные в данном разделе.

| Категории \ Продукты                         | [Приложения CoreLibs][cl-apps] | [AdGuard для Chromium][ext-chr] | [AdGuard для Chrome MV3][ext-mv3] | [AdGuard для Firefox][ext-ff] | [AdGuard для iOS][ios-app] | [AdGuard Mini for Mac][mini-mac] | [AdGuard Mini for Android][mini-android] |
| --------------------------------------------- |:------------------------------:|:-------------------------------:|:---------------------------------:|:-----------------------------:|:--------------------------:|:--------------------------------:|:----------------------------------------:|
| [Скрытие элементов](#cosmetic-elemhide-rules) |               ✅                |                ✅                |                 ✅                 |               ✅               |             ✅              |                ✅                 |                    ✅                     |
| [CSS-правила](#cosmetic-css-rules)            |               ✅                |                ✅                |                 ✅                 |               ✅               |             ✅              |                ✅                 |                    ❌                     |
| [Расширенный CSS](#extended-css-selectors)    |               ✅                |                ✅                |                 ✅                 |               ✅               |             ✅              |                ✅                 |                    ❌                     |
| [Фильтрация HTML](#html-filtering-rules)      |               ✅                |                ❌                |                 ❌                 |               ✅               |             ❌              |                ❌                 |                    ❌                     |
| [JavaScript](#javascript-rules)               |               ✅                |                ✅                |                 ✅                 |               ✅               |             ✅              |                ✅                 |                    ❌                     |
| [Скриптлеты](#scriptlets)                     |               ✅                |                ✅                |                 ✅                 |               ✅               |             ✅              |                ✅                 |                    ❌                     |

:::note

- ✅ — полностью поддерживается
- ❌ — не поддерживается

:::

## Косметические правила {#cosmetic-rules}

:::info

Для работы с косметическими правилами необходимы знания HTML и CSS. Итак, если вы хотите научиться создавать такие правила, рекомендуем ознакомиться [с этой документацией](https://developer.mozilla.org/en-US/docs/Web/Guide/CSS/Getting_started/What_is_CSS).

:::

### Правила скрытия элементов {#cosmetic-elemhide-rules}

Правила скрытия элементов предназначены, как это следует из их названия, для скрытия элементов веб-страниц. По сути это аналогично применению стиля `{ display: none; }` к выбранному элементу.

Правила скрытия элементов работают по-разному, и их приоритет меняется [в зависимости от платформы](#cosmetic-rules-priority).

#### Синтаксис

```text
   rule = [domains] "##" selector
domains = [domain0, domain1[, ...[, domainN]]]
```

- **`selector`** — [CSS селектор](https://developer.mozilla.org/en-US/docs/Web/Guide/CSS/Getting_Started/Selectors), определяет элементы, которые нужно скрыть.
- **`domains`** — доменное ограничение для правила.

Если вы хотите ограничить область действия одним или более доменами, просто перечислите их через запятую. Например: `example.org,example.com##selector`.

Это правило будет работать также на всех поддоменах `example.org` и `example.com`.

Если вы хотите, чтобы правило не применялось к определённым доменам, начните доменное имя со знака `~`. Например: `~example.org##selector`.

Вы можете использовать оба подхода в одном правиле. Например, правило `example.org,~subdomain.example.org##domain` будет работать для домена `example.org` и всех его поддоменов, **кроме `subdomain.example.org`**.

:::note

Правила скрытия не зависят друг от друга. Если в фильтре есть правило `example.org##selector` и вы добавляете правило `~example.org##selector`, то оба этих правила будут применены независимо друг от друга.

:::

**Примеры**

- `example.com##div.textad` скроет элемент `div` с классом `textad` на домене `example.com` и всех его поддоменах.
- `example.com,example.org###adblock` скроет элемент с атрибутом `id` равным `adblock` на доменах `example.com`, `example.org` и всех их поддоменах.
- `~example.com##.textad` скроет элемент с классом `textad` на всех доменах, кроме `example.com` и всех его поддоменов.

**Ограничения**

Safari не поддерживает одновременно разрешённые и запрещённые домены. Поэтому правила вида `example.org,~foo.example.org##.textad` не работают в AdGuard для Safari.

**Исключения**

Исключения могут отключать некоторые правила на определённых доменах. Они очень похожи на обычные правила-исключения, только вместо `##` нужно использовать `#@#`.

Например, в фильтре есть правило:

```adblock
##.textad
```

Если вы хотите отключить его для домена `example.com`, вы можете создать правило исключения:

```adblock
example.com#@#.textad
```

В некоторых случаях может потребоваться отключение всех запрещающих правил. Например, на время тестирования. Для этого воспользуйтесь правилом исключения без указания домена. Это полностью отключит соответствующее правило CSS elemhide для ВСЕХ доменов:

```adblock
#@#.textad
```

Правило такого вида даст аналогичный результат:

```adblock
*#@#.textad
```

Применять такие исключения рекомендуется только в случае, когда изменить само правило скрытия невозможно. Во всех остальных случаях лучше изменить исходное правило, используя ограничение на домены.

### CSS-правила {#cosmetic-css-rules}

Иногда недостаточно просто скрыть какой-либо элемент, чтобы заблокировать рекламу. Например, блокировка рекламного элемента может просто сломать вёрстку сайта. Для таких случаев AdGuard позволяет использовать гораздо более гибкие правила, чем обычные правила скрытия. С помощью таких правил вы можете добавить на страницу практически любой CSS-стиль.

**Синтаксис**

```text
   rule = [domains] "#$#" selector "{" style "}"
domains = [domain0, domain1[, ...[, domainN]]]
```

- **`selector`** — [CSS-селектор](https://developer.mozilla.org/en-US/docs/Web/Guide/CSS/Getting_Started/Selectors), определяющий элементы, к которым мы хотим применить стиль.
- **`domains`** — ограничение на домены, на страницах которых будет применено правило. Строится по тем же правилам, что и в случае [правил скрытия элементов](#cosmetic-elemhide-rules).
- **`style`** — CSS-стиль, который мы хотим применить к выбранным элементам.

**Примеры**

```adblock
example.com#$#body { background-color: #333!important; }
```

Это правило применит стиль `background-color: #333!important;` к элементу `body` для домена `example.com` и всех его поддоменов.

**Исключения**

По аналогии с правилами скрытия существует специальный тип правил, отключающий действие выбранного правила CSS-стилей для определённых доменов. Синтаксис правил-исключений практически такой же, только маркер `#$#` заменяется на `#@$#`.

Например, в фильтре есть правило:

```adblock
#$#.textad { visibility: hidden; }
```

Если вы хотите отключить его для домена `example.com`, вы можете создать правило исключения:

```adblock
example.com#@$#.textad { visibility: hidden; }
```

Применять такие исключения рекомендуется только в случае, когда невозможно изменить само CSS-правило. Во всех остальных случаях лучше изменить исходное правило, используя ограничение на домены.

:::caution Ограничения

Запрещено использование стилей, которые могут приводить к загрузке каких-либо ресурсов. Это означает, что нельзя использовать атрибуты типа `<url>`.

:::

:::info Совместимость

CSS-правила не поддерживаются в AdGuard Content Blocker.

CSS-правила работают по-разному, и их приоритет меняется [в зависимости от платформы](#cosmetic-rules-priority).

:::

:::info Совместимость с Adblock Plus

В продуктах AdGuard, использующих **CoreLibs версии 1.18 или более поздней**, вы также можете использовать правила скрытия элементов, чтобы добавить объявление `remove: true`:

```adblock
example.org##body { remove: true; }
```

Такое использование не рекомендуется; вместо него следует применять [правила CSS](#cosmetic-css-rules). Оно поддерживается только для совместимости со списками фильтров, созданными для Adblock Plus.

Исключения скрытия элементов (`#@#`) сопоставляются только по части селектора, а часть блока с объявлениями игнорируется. Например, приведённое выше правило можно отключить с помощью любого из следующих исключений:

```adblock
example.org#@#body
example.org#@#body { remove: true; }
example.org#@#body{remove:true;}
```

:::

### Расширенные CSS-селекторы {#extended-css-selectors}

- [Ограничения](#extended-css-limitations)
- [Псевдокласс `:has()`](#extended-css-has)
- [Псевдокласс `:contains()`](#extended-css-contains)
- [Псевдокласс `:matches-css()`](#extended-css-matches-css)
- [Псевдокласс `:matches-attr()`](#extended-css-matches-attr)
- [Псевдокласс `:matches-property()`](#extended-css-property)
- [Псевдокласс `:xpath()`](#extended-css-xpath)
- [Псевдокласс `:nth-ancestor()`](#extended-css-nth-ancestor)
- [Псевдокласс `:upward()`](#extended-css-upward)
- [Псевдокласс `:remove()` и псевдосвойство `remove`](#remove-pseudos)
- [Pseudo-class `:remove-attr()`](#extended-css-remove-attr)
- [Pseudo-class `:remove-class()`](#extended-css-remove-class)
- [Псевдокласс `:is()`](#extended-css-is)
- [Псевдокласс `:not()`](#extended-css-not)
- [Псевдокласс `:empty-trimmed`](#extended-css-empty-trimmed)
- [Псевдокласс `:if-not()` (удалён)](#extended-css-if-not)

Возможностей CSS 3.0 не всегда хватает для блокировки рекламы. Чтобы решить эту проблему, AdGuard расширяет возможности CSS, добавляя поддержку новых псевдоэлементов. Мы разработали отдельную [библиотеку с открытым исходным кодом](https://github.com/AdguardTeam/ExtendedCss) для выбора нестандартных элементов и применения CSS-стилей с расширенными свойствами.

Идея расширенных возможностей заключается в возможности сопоставлять элементы DOM с селекторами на основе их собственного представления (стиль, текстовое содержимое и т. д.) или отношений с другими элементами. Также есть возможность применять стили с нестандартными свойствами CSS.

**Область применения**

Расширенные селекторы можно применять в любом косметическом правиле, будь то [правила скрытия элементов](#cosmetic-elemhide-rules) или [CSS-правила](#cosmetic-css-rules).

:::info Совместимость

Правила с расширенными CSS-селекторами не поддерживаются в AdGuard Content Blocker.

:::

**Синтаксис**

Независимо от того, какие CSS-псевдоклассы вы используете в правиле, вы можете использовать специальные маркеры для принудительного применения этих правил с помощью ExtendedCss. Рекомендуется использовать эти маркеры для всех расширенных косметических CSS-правил, чтобы их было легче отличить.

Синтаксис расширенных CSS-правил:

- `#?#` — для скрытия элемента, `#@?#` — для исключений
- `#$?#` — для CSS-правил, `#@$?#` — для исключений

Мы **настоятельно рекомендуем** использовать эти маркеры каждый раз, когда вы используете расширенный CSS-селектор.

**Примеры**

- `example.org#?#div:has(> a[target="_blank"][rel="nofollow"])` — это правило блокирует все `div` элементы, содержащие дочерний узел, который имеет связь с атрибутами `[target="_blank"][rel="nofollow"]`. При этом правило будет работать только для домена `example.org` и всех его поддоменов.
- `example.com#$?#h3:contains(cookies) { display: none!important; }` — это правило устанавливает стиль `display: none!important` для всех элементов `h3`, которые содержат слово `cookies`. При этом правило будет работать только для домена `example.com` и всех его поддоменов.
- `example.net#?#.banner:matches-css(width: 360px)` — это правило блокирует все элементы `.banner`, которые содержат стиль `width: 360px`. При этом правило будет работать только для домена `example.net` и всех его поддоменов.
- `example.net#@?#.banner:matches-css(width: 360px)` — это правило отключает действие предыдущего правила.

Вы можете применять стандартные CSS-селекторы с помощью библиотеки ExtendedCss, используя маркер правила `#?#`. Например, `#?#div.banner`.

Подробнее [об отладке расширенных селекторов](#selectors-debugging-mode).

:::note

Некоторые псевдоклассы не требуют селектора перед ними. Несмотря на это, добавление [универсального селектора](https://www.w3.org/TR/selectors-4/#the-universal-selector) `*` облегчает чтение расширенного селектора, хотя и не влияет на поведение при подборе. Поэтому селектор `#block :has(> .inner)` работает точно так же, как `#block *:has(> .inner)`, но второй более понятен.

Названия псевдоклассов не чувствительны к регистру, например, `:HAS()` работает как `:has()`. Несмотря на это, в основном используются названия в нижнем регистре.

:::

#### Ограничения ExtendedCss {#extended-css-limitations}

1. [Комментарии](https://developer.mozilla.org/en-US/docs/Web/CSS/Comments) CSS и [at-правила](https://developer.mozilla.org/en-US/docs/Web/CSS/At-rule) не поддерживаются.

2. Specific pseudo-class may have its own limitations: [`:has()`](#extended-css-has-limitations), [`:xpath()`](#extended-css-xpath-limitations), [`:nth-ancestor()`](#extended-css-nth-ancestor-limitations), [`:upward()`](#extended-css-upward-limitations), [`:is()`](#extended-css-is-limitations), [`:not()`](#extended-css-not-limitations), [`:remove()`](#extended-css-remove-limitations), [`:remove-attr()`](#extended-css-remove-attr-limitations), and [`:remove-class()`](#extended-css-remove-class-limitations).

#### Псевдокласс `:has()` {#extended-css-has}

:::note

Правила с псевдоклассом `:has()` должны использовать [нативную реализацию `:has()`][native-has], если они содержат маркер правила `##` и если это возможно, то есть внутри нет других расширенных CSS-селекторов. Если продукт не поддерживает реализацию ExtendedCss, она будет использоваться даже для правил с маркером `##`.

AdGuard products support the native implementation of `:has()`:

- AdGuard для Windows, AdGuard для Mac, AdGuard для Android и AdGuard для Linux **поддерживают** её с [CoreLibs][] версии 1.12.
- AdGuard for iOS and AdGuard Mini for Mac **support** it with [SafariConverterLib](#safari-converter-lib) v2.0.39 or later and [Safari browser v16.4][safari-16.4] or later. Safari supports native `:has()` since 15.4, but content blockers apply `:has()` rules only since 16.4 ([WebKit bug 250609][webkit-250609]).
- Расширение AdGuard для браузера **поддерживает** это в версии 5.3 и выше:
    - **Manifest V3** (на базе Chromium): по умолчанию всегда использует нативный `:has()`.
    - **Manifest V2**: определяет наличие встроенной поддержки `:has()` с помощью `CSS.supports()` и использует ExtendedCss в качестве запасного варианта, если браузер не поддерживает его встроенными средствами.
- AdGuard Mini for Android passes native `:has()` to the browser. They work only if the engine supports `:has()`: Samsung Internet 20+ and Yandex Browser 23+. Content Blocker does not support ExtendedCss, so it cannot fall back.

Чтобы принудительно использовать реализацию ExtendedCss для `:has()`, используйте маркеры правила `#?#` или `#$?#` явно, например, `example.com#?#p:has(> a)` или `example.com#$?#div:has(> span) { display: none !important; }`.

And since the `:has()` pseudo-class cannot be nested within another `:has()` in native implementation, e.g. `div:has(p:has(a))`, such rules are always treated as extended CSS in products that support ExtendedCss. AdGuard Mini for Android drops them.

:::

**Совместимость с другими псевдоклассами**

Синонимы `:-abp-has()` поддерживаются ExtendedCss для лучшей совместимости.

:::danger Уведомление об удалении

`:if()` больше не поддерживается как синоним для `:has()`.

:::

**Синтаксис**

```text
[target]:has(selector)
```

- `target` — необязательный, стандартный или расширенный CSS-селектор, может быть пропущен для проверки *любых* элементов
- `selector` — required, standard or extended CSS selector

Псевдокласс `:has()` выбирает `target` элементы, которые подходят под `selector`. Also the `selector` can start with a combinator.

Список селекторов можно задать и в `selector`. В этом случае **все** селекторы в списке будут сопоставляться. В будущем это будет исправлено для [`<forgiving-relative-selector-list>`](https://www.w3.org/TR/selectors-4/#typedef-forgiving-relative-selector-list) в качестве аргумента.

##### Ограничения `:has()` {#extended-css-has-limitations}

Использование псевдокласса `:has()` [ограничено для некоторых случаев (2, 3)](https://bugs.chromium.org/p/chromium/issues/detail?id=669058#c54):

- запретить `:has()` внутри псевдоселекторов, принимающих только составные селекторы;
- запретить `:has()` после обычных псевдоэлементов.

Родной псевдокласс `:has()` не позволяет использовать `:has()`, `:is()` и `:where()` внутри `:has()`-аргумента, чтобы избежать увеличения сложности недействительности аргумента `:has()` ([случай 1](https://bugs.chromium.org/p/chromium/issues/detail?id=669058#c54)). Но ранее ExtendedCss не имел такого ограничения, а списки фильтров уже содержат такие правила, поэтому мы не стали добавлять это ограничение в ExtendedCss и разрешили использовать `:has()` внутри `:has()`, как это было возможно ранее. Чтобы использовать его, просто принудительно используйте ExtendedCss, установив маркер `#?#`/`#$?#`.

Нативная реализация не позволяет использовать `:scope` внутри аргумента `:has()` ([[1]](https://github.com/w3c/csswg-drafts/issues/7211), [[2]](https://github.com/w3c/csswg-drafts/issues/6399)). Тем не менее, в списках фильтров есть правила `div:has(:scope a)`, которые мы продолжаем поддерживать, просто преобразуя их в `div:has(> a)`, как это делалось ранее.

**Примеры**

`div:has(.banner)` выбирает все `div`-элементы, которые **включают** элемент с классом `banner`:

```html
<!-- HTML code -->
<div>Not selected</div>
<div>Selected
  <span class="banner">inner element</span>
</div>
```

`div:has(> .banner)` выбирает все `div`-элементы, которые **включают** элемент класса `banner` в качестве *прямого дочернего* элемента `div`:

```html
<!-- HTML code -->
<div>Not selected</div>
<div>Selected
  <p class="banner">child element</p>
</div>
```

`div:has(+ .banner)` выбирает все `div`-элементы, **предшествующие** элементу класса `banner`, который *непосредственно следует* за `div`, и оба являются детьми одного родителя:

```html
<!-- HTML code -->
<div>Not selected</div>
<div>Selected</div>
<p class="banner">adjacent sibling</p>
<span>Not selected</span>
```

`div:has(~ .banner)` выбирает все `div`-элементы, **предшествующие** элементу класса `banner`, который *следует* за `div`, но *не обязательно сразу*, и оба являются детьми одного родителя:

```html
<!-- HTML code -->
<div>Not selected</div>
<div>Selected</div>
<span>Not selected</span>
<p class="banner">general sibling</p>
```

`div:has(span, .banner)` выбирает все элементы `div`, которые **включают в себя** как элемент `span`, так и элемент класса `banner`:

```html
<!-- HTML code -->
<div>Not selected</div>
<div>Selected
  <span>child span</span>
  <p class="banner">child .banner</p>
</div>
```

:::danger Старый синтаксис

[Синтаксис обратной совместимости для `:has()`](https://github.com/AdguardTeam/ExtendedCss#old-syntax-has) поддерживается, но **не рекомендуется**.

:::

#### Псевдокласс `:contains()` {#extended-css-contains}

Принцип действия псевдокласса `:contains()` очень прост: он позволяет выбрать элементы, которые содержат заданный текст или содержимое которых соответствует указанному регулярному выражению. Поддерживаются флаги регулярных выражений.

:::note

Псевдокласс `:contains()` использует для сопоставления свойство элемента `textContent`, а не `innerHTML`.

:::

**Совместимость с другими псевдоклассами**

Синонимы `:-abp-contains()` и `:has-text()` поддерживаются для лучшей совместимости.

**Синтаксис**

```text
[target]:contains(match)
```

- `target` — необязательный, стандартный или расширенный CSS-селектор, может быть пропущен для проверки *любых* элементов
- `match` — требуется, строка или регулярное выражение для соответствия элементу `textContent`. Также поддерживаются флаги регулярных выражений.

**Примеры**

Для таких DOM:

```html
<!-- HTML code -->
<div>Not selected</div>
<div id="match">Selected as IT contains "banner"</div>
<div>Not selected <div class="banner"></div></div>
```

элемент `div#match` может быть выбран любым из этих расширенных селекторов:

```adblock
! plain text
div:contains(banner)

! регулярное выражение
div:contains(/as .*banner/)

! регулярное выражение с флагами
div:contains(/it .*banner/gi)
```

:::note

Выбран только `div` с `id=match`, так как следующий элемент не содержит текст, а `banner` — это часть кода, а не текст.

:::

:::danger Старый синтаксис

[Синтаксис обратной совместимости для `:contains()`](https://github.com/AdguardTeam/ExtendedCss#old-syntax-contains) поддерживается, но **не рекомендуется**.

:::

#### Псевдокласс `:matches-css()` {#extended-css-matches-css}

Псевдокласс `:matches-css()` позволяет сопоставить элемент по свойствам его текущего стиля. Работа псевдокласса основана на использовании метода [`Window.getComputedStyle()`](https://developer.mozilla.org/en-US/docs/Web/API/Window/getComputedStyle).

**Синтаксис**

```text
[target]:matches-css([pseudo-element, ] property: pattern)
```

- `target` — необязательный, стандартный или расширенный CSS-селектор, может быть пропущен для проверки *любых* элементов
- `pseudo-element` — необязательный, допустимый стандартный псевдоэлемент, например, `before`, `after`, `first-line` и т. д.
- `property` — требуется, название CSS-свойства, которое будет проверено у элемента
- `pattern` — требуется, шаблон значений, который использует то же простое сопоставление с подстановочными знаками, что и в основных правилах фильтрации URL-адресов, или регулярное выражение. При таком типе сопоставления AdGuard не учитывает регистр. В случае с регулярными выражениями шаблон будет выглядеть так: `/regexp/`.

**Экранирование и снятие специальных символов**

Для **нерегулярных выражений** паттерны `(`,`)`,`[`,`]` должны быть **без экранирования**, например, `:matches-css(background-image:url(data:*))`.

Для **регулярных выражений** паттерны `\` должны быть **экранированы**, например, `:matches-css(background-image: /^url\\("data:image\\/gif;base64.+/)`.

**Примеры**

Для таких DOM:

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

`div`-элементы с псевдоэлементом `::before` и с указанным свойством `content` могут быть выбраны любым из этих расширенных селекторов:

```adblock
! паттерн строки
div:matches-css(before, content: block me)

! паттерн строки с подстановочным знаком
div:matches-css(before, content: block*)

! паттерн регулярного выражения
div:matches-css(before, content: /block me/)
```

:::caution Ограничения

Паттерны регулярных выражений **не поддерживают** флаги.

:::

:::info Совместимость

Устаревшие псевдоклассы `:matches-css-before()` и `:matches-css-after()` больше не рекомендуются, но по-прежнему поддерживаются для лучшей совместимости.

:::

:::danger Старый синтаксис

[Синтаксис обратной совместимости для `:matches-css()`](https://github.com/AdguardTeam/ExtendedCss#old-syntax-matches-css) поддерживается, но **не рекомендуется**.

:::

#### Псевдокласс `:matches-attr()` {#extended-css-matches-attr}

Псевдокласс `:matches-attr()` позволяет выбрать элемент по его атрибутам, особенно если они рандомизированы.

**Синтаксис**

```text
[target]:matches-attr("name"[="value"])
```

- `target` — необязательный, стандартный или расширенный CSS-селектор, может быть пропущен для проверки *любых* элементов
- `name` — требуется, простая строка, *или* строка с подстановочным знаком, *или* регулярное выражение для сопоставления имени атрибута
- `value` — необязательный, простая строка, *или* строка с подстановочным знаком, *или* регулярное выражение для сопоставления значения атрибута

**Экранирование специальных символов**

Для паттернов **регулярных выражений** `"` и `\` должны быть **экранированы**, например, `div:matches-attr(class=/[\\w]{5}/)`.

**Примеры**

`div:matches-attr("ad-link")` выбирает элемент `div#target1`:

```html
<!-- HTML code -->
<div id="target1" ad-link="1random23-banner_240x400"></div>
```

`div:matches-attr("data-*"="adBanner")` выбирает элемент `div#target2`:

```html
<!-- HTML code -->
<div id="target2" data-1random23="adBanner"></div>
```

`div:matches-attr(*unit*=/^click$/)` выбирает элемент `div#target3`:

```html
<!-- HTML code -->
<div id="target3" random123-unit094="click"></div>
```

`*:matches-attr("/.{5,}delay$/"="/^[0-9]*$/")` выбирает элемент `#target4`:

```html
<!-- HTML code -->
<div>
  <inner-random23 id="target4" nt4f5be90delay="1000"></inner-random23>
</div>
```

:::caution Ограничения

Паттерны регулярных выражений **не поддерживают** флаги.

:::

#### Псевдокласс `:matches-property()` {#extended-css-property}

Псевдокласс `:matches-property()` позволяет выбирать элемент, сопоставляя его свойства.

**Синтаксис**

```text
[target]:matches-property("name"[="value"])
```

- `target` — необязательный, стандартный или расширенный CSS-селектор, может быть пропущен для проверки *любых* элементов
- `name` — требуется, простая строка, *или* строка с подстановочным знаком, *или* регулярное выражение для сопоставления имени свойства элемента
- `value` — необязательный, простая строка, *или* строка с подстановочным знаком, *или* регулярное выражение для сопоставления значения свойства элемента

**Экранирование специальных символов**

Для паттернов **регулярных выражений** `"` и `\` должны быть экранированы, например, `div:matches-property(prop=/[\\w]{4}/)`.

:::note

Паттерны регулярных выражений поддерживаются в `name` для любого свойства в цепочке, например, `prop./^unit[\\d]{4}$/.type`.

:::

**Примеры**

Элемент с такими свойствами:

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

может быть выбран любым из этих расширенных селекторов:

```adblock
div:matches-property(check.track)

div:matches-property("check./^unit_.{4,8}$/")

div:matches-property("check.unit_*"=true)

div:matches-property(memoizedProps.key="null")

div:matches-property(memoizedProps._owner.src=/ad/)
```

:::tip Для разработчиков фильтров

Чтобы проверить свойства конкретного элемента, сделайте следующее:

1. Inspect the page element or select it in `Elements` tab of browser DevTools
1. Run `console.dir($0)` in `Console` tab

:::

:::caution Ограничения

Паттерны регулярных выражений **не поддерживают** флаги.

:::

#### Псевдокласс `:xpath()` {#extended-css-xpath}

Псевдокласс `:xpath()` позволяет выбирать элементы согласно выражению XPath.

**Синтаксис**

```text
[target]:xpath(expression)
```

- `target` — необязательный, стандартный или расширенный CSS-селектор
- `expression` — требуется, допустимое XPath выражение

##### Ограничения `:xpath()` {#extended-css-xpath-limitations}

`target` можно опустить, поэтому использовать его необязательно. Для любого другого псевдокласса это будет означать «применить ко *всем* узлам DOM», но в случае `:xpath()` это просто означает «применить к *целому* документу», и такое применение значительно замедляет выбор элементов. Вот почему такие правила, как `#?#:xpath(expression)`, ограничены поиском внутри тега `body`. For example, rule `#?#:xpath(//div[@data-st-area=\'Advert\'])` is parsed as `#?#body:xpath(//div[@data-st-area=\'Advert\'])`.

Расширенные селекторы с `target`, определённым как *любой* селектор, — `*:xpath(expression)` — всё ещё можно использовать, но не рекомендуется. Поэтому следует уточнить `target`.

Корректно работает только в конце селектора, за исключением псевдокласса [:remove()](#remove-pseudos).

**Примеры**

`:xpath(//*[@class="banner"])` выбирает элемент `div#target1`:

```html
<!-- HTML code -->
<div id="target1" class="banner"></div>
```

`:xpath(//*[@class="inner"]/..)` выбирает элемент `div#target2`:

```html
<!-- HTML code -->
<div id="target2">
  <div class="inner"></div>
</div>
```

#### Псевдокласс `:nth-ancestor()` {#extended-css-nth-ancestor}

Псевдокласс `:nth-ancestor()` позволяет искать *n-ного* предка по отношению к ранее выбранному элементу.

```text
subject:nth-ancestor(n)
```

- `subject` — обязателен. Стандартный или расширенный CSS-селектор
- `n` — required, number >= 1 and < 256, distance to the needed ancestor from the element selected by `subject`

**Синтаксис**

```text
subject:nth-ancestor(n)
```

- `subject` — обязателен. Стандартный или расширенный CSS-селектор
- `n` — требуется, число >= 1 и < 256, расстояние до нужного предка от элемента, выбранного `subject`

##### Ограничения `:nth-ancestor()` {#extended-css-nth-ancestor-limitations}

Псевдокласс `:nth-ancestor()` не поддерживается внутри аргумента псевдокласса [`:not()`](#extended-css-not).

**Примеры**

Для таких DOM:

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

`.child:nth-ancestor(1)` выбирает элемент `div#target1`, `div[class="inner"]:nth-ancestor(3)` выбирает элемент `div#target2`.

#### Псевдокласс `:upward()` {#extended-css-upward}

Псевдокласс `:upward()` позволяет искать предка по отношению к ранее выбранному элементу.

**Синтаксис**

```text
subject:upward(ancestor)
```

- `subject` — обязателен. Стандартный или расширенный CSS-селектор
- `ancestor` — обязателен. Спецификация для предка элемента, выбранного `subject`, может быть задана как:
    - *число* >= 1 и < 256 для указания расстояния до нужного предка, то же, что и [`:nth-ancestor()`](#extended-css-nth-ancestor)
    - *стандартный CSS-селектор* для поиска ближайшего предка

##### Ограничения `:upward()` {#extended-css-upward-limitations}

Псевдокласс `:upward()` не поддерживается внутри аргумента псевдокласса [`:not()`](#extended-css-not).

**Примеры**

Для таких DOM:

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

`.inner:upward(div[data])` выбирает элемент `div#target1`, `.inner:upward(div[id])` выбирает элемент `div#target2`, `.child:upward(1)` выбирает элемент `div#target1`, `.inner:upward(3)` выбирает элемент `div#target2`.

#### Псевдокласс `:remove()` и псевдосвойство `remove` {#remove-pseudos}

Иногда необходимо удалить определённый элемент, а не просто скрыть его или применить какие-либо правила стиля. Для этого можно использовать псевдокласс `:remove()`, а также псевдосвойство `remove`.

**Псевдокласс `:remove()` может быть только в конце селектора.**

**Синтаксис**

```text
! pseudo-class
selector:remove()

! псевдосвойство
selector { remove: true; }
```

- `selector` — required, standard or extended CSS selector

##### Ограничения `:remove()` и `remove` {#extended-css-remove-limitations}

Псевдокласс `:remove()` может корректно работать только в конце селектора.

Для применения псевдокласса `:remove()` к любому элементу следует использовать [универсальный селектор](https://www.w3.org/TR/selectors-4/#the-universal-selector) `*`. В противном случае такой расширенный селектор может считаться некорректным. Например, `.banner > :remove()` недействителен для удаления любого дочернего элемента класса `banner`, поэтому он должен выглядеть как `.banner > *:remove()`.

Если используется псевдокласс `:remove()` или псевдосвойство `remove`, все свойства стиля игнорируются, кроме псевдосвойства [`debug`](#selectors-debug-mode).

**Примеры**

```adblock
div.banner:remove()
div:has(> div[ad-attr]):remove()

div:contains(advertisement) { remove: true; }
div[class]:has(> a > img) { remove: true; }
```

:::note

Правила с псевдосвойством `remove` должны использовать маркер `#$?#`: `$` для синтаксиса правил CSS-стиля, `?` для синтаксиса ExtendedCss.

:::

#### Pseudo-class `:remove-attr()` {#extended-css-remove-attr}

The `:remove-attr()` pseudo-class removes attributes from matching elements instead of hiding them. It is compatible with the [`:remove-attr()`](https://github.com/gorhill/uBlock/wiki/Static-filter-syntax#subjectremove-attrarg-subjectremove-classarg) action operator of uBlock Origin.

**The pseudo-class can be placed only at the end of a selector.**

**Синтаксис**

```text
target:remove-attr(attr)
```

- `target` — required, standard or extended CSS selector; use the universal selector `*` to apply the action to any element
- `attr` — required, an attribute name for exact match (optionally quoted, e.g. `"onclick"`), or a regexp literal `/.../` with optional `i`, `m`, `u` flags

:::info Совместимость

Added in ExtendedCSS v2.3.0.

Rules with the `:remove-attr()` pseudo-class are supported by AdGuard Browser Extension v5.6 or later. Такие правила не работают в Блокировщике контента AdGuard.

:::

**Примеры**

```adblock
a:remove-attr(href)
*:remove-attr(onclick)
div:remove-attr(/^on[a-z]+/)
div:remove-attr(/^data-(foo|bar)$/i)
```

##### `:remove-attr()` limitations {#extended-css-remove-attr-limitations}

The `:remove-attr()` pseudo-class works only at the end of a selector. All style properties declared in the same rule are ignored except for the [`debug` pseudo-property](#selectors-debug-mode). Unlike the [`remove-attr` scriptlet](#scriptlets), the pseudo-class does not require a [trusted filter](#trusted-filters).

#### Pseudo-class `:remove-class()` {#extended-css-remove-class}

The `:remove-class()` pseudo-class removes classes from matching elements instead of hiding them. It is compatible with the [`:remove-class()`](https://github.com/gorhill/uBlock/wiki/Static-filter-syntax#subjectremove-attrarg-subjectremove-classarg) action operator of uBlock Origin.

**The pseudo-class can be placed only at the end of a selector.**

**Синтаксис**

```text
target:remove-class(class)
```

- `target` — required, standard or extended CSS selector; use the universal selector `*` to apply the action to any element
- `class` — required, a class name for exact match (optionally quoted, e.g. `"ads"`), or a regexp literal `/.../` with optional `i`, `m`, `u` flags

:::info Совместимость

Added in ExtendedCSS v2.3.0.

Rules with the `:remove-class()` pseudo-class are supported by AdGuard Browser Extension v5.6 or later. Такие правила не работают в Блокировщике контента AdGuard.

:::

**Примеры**

```adblock
div:remove-class(ads)
*:remove-class(ads)
div:remove-class(/^ad-/)
```

##### `:remove-class()` limitations {#extended-css-remove-class-limitations}

The `:remove-class()` pseudo-class works only at the end of a selector. All style properties declared in the same rule are ignored except for the [`debug` pseudo-property](#selectors-debug-mode). Unlike the [`remove-class` scriptlet](#scriptlets), the pseudo-class does not require a [trusted filter](#trusted-filters).

#### Псевдокласс `:is()` {#extended-css-is}

Псевдокласс `:is()` позволяет сопоставить любой элемент, который может быть выбран любым из переданных ему селекторов. Некорректные селекторы пропускаются, и псевдокласс работает с допустимыми селекторами без каких-либо ошибок. Наша реализация [нативного`:is()` псевдокласса](https://developer.mozilla.org/en-US/docs/Web/CSS/:is).

**Синтаксис**

```text
[target]:is(selectors)
```

- `target` — необязательный, стандартный или расширенный CSS-селектор, может быть пропущен для проверки *любых* элементов
- `selectors` — [*щадящий список*](https://drafts.csswg.org/selectors-4/#typedef-forgiving-selector-list) стандартных или расширенных селекторов. Для расширенных селекторов поддерживаются только составные селекторы, а не сложные.

##### Ограничения `:is()` {#extended-css-is-limitations}

Правила с псевдоклассом `:is()` должны использовать [нативную реализацию `:is()`](https://developer.mozilla.org/en-US/docs/Web/CSS/:is), если они используют маркер `##` и если это возможно, то есть без других расширенных селекторов внутри. Чтобы принудительно применить правила ExtendedCss с `:is()`, используйте маркер `#?#`/`#$?#` явно.

Если `selectors` аргумент псевдокласса `:is()` — расширенный селектор, то из-за того, как псевдокласс `:is()` реализован в ExtendedCss 2.0, его невозможно применить к верхнему узлу DOM, который является `html`, т.е. `#?#html:is(<extended-selectors>)` не работает. Таким образом, если `target` не определён или определён как [универсальный селектор](https://www.w3.org/TR/selectors-4/#the-universal-selector) `*`, применение расширенного псевдокласса ограничено **`html`дочерними элементами**, например, правила `#?#:is(...)` и `#?#*:is(...)` парсятся как `#?#html *:is(...)`. Обратите внимание, что для стандартного аргумента селектора такого ограничения нет, т.е. `#?#html:is(.locked)` работает нормально.

[Сложные селекторы](https://www.w3.org/TR/selectors-4/#complex) с расширенными псевдоклассами не поддерживаются в качестве аргумента `selectors` для псевдокласса `:is()` — разрешены только [составные](https://www.w3.org/TR/selectors-4/#compound). Ознакомьтесь с примерами, чтобы разобраться в деталях.

**Примеры**

`#container *:is(.inner, .footer)` выбирает только элемент `div#target1`:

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

Из-за ограничений `:is(*:not([class]) > .banner)'` не работает, но `:is(*:not([class]):has(> .banner))` можно использовать вместо него для выбора элемента `div#target2`:

```html
<!-- HTML code -->
<span class="span">text</span>
<div id="target2">
  <p class="banner">inner paragraph</p>
</div>
```

#### Псевдокласс `:not()` {#extended-css-not}

Псевдокласс `:not()` позволяет выбрать элементы, которые *не соответствуют* селекторам, переданным в качестве аргумента. Неправильные селекторы аргументов не допускаются, и будет выдана ошибка. Наша реализация [псевдокласса`:not()`](https://developer.mozilla.org/en-US/docs/Web/CSS/:not).

**Синтаксис**

```text
[target]:not(selectors)
```

- `target` — необязательный, стандартный или расширенный CSS-селектор, может быть пропущен для проверки *любых* элементов
- `selectors` — список стандартных или расширенных селекторов

##### Ограничения `:not()` {#extended-css-not-limitations}

Правила с псевдоклассом `:not()` должны использовать [нативную реализацию `:not()`](https://developer.mozilla.org/en-US/docs/Web/CSS/:not), если они используют маркер `##` и если это возможно, то есть без других расширенных селекторов внутри. Чтобы принудительно применить правила ExtendedCss с `:not()`, используйте маркер `#?#`/`#$?#` явно.

Если `selectors` аргумент псевдокласса `:not()` — расширенный селектор, то из-за того, как псевдокласс `:not()` реализован в ExtendedCss 2.0, его невозможно применить к верхнему узлу DOM, который является `html`, т.е. `#?#html:not(<extended-selectors>)` не работает. Таким образом, если `target` не определён или определён как [универсальный селектор](https://www.w3.org/TR/selectors-4/#the-universal-selector) `*`, применение расширенного псевдокласса ограничено **дочерними `html`-элементами**, например, правила `#?#:not(...)` и `#?#*:not(...)` парсятся как `#?#html *:not(...)`. Обратите внимание, что для стандартного аргумента селектора такого ограничения нет, т.е. `#?#html:not(.locked)` работает нормально.

Псевдокласс `:not()` рассматривается как стандартный псевдокласс CSS внутри аргумента псевдокласса [`:upward()`](#extended-css-upward), поскольку `:upward()` поддерживает только стандартные селекторы.

«Восходящие» псевдоклассы [`:nth-ancestor()`](#extended-css-nth-ancestor) и [`:upward()`](#extended-css-upward) не поддерживаются внутри аргумента `selectors` для псевдокласса `:not()`.

**Примеры**

`#container > *:not(h2, .text)` выбирает только элемент `div#target1`:

```html
<!-- HTML code -->
<div id="container">
  <h2>Header</h2>
  <div id="target1"></div>
  <span class="text">text</span>
</div>
```

#### Псевдокласс `:empty-trimmed` {#extended-css-empty-trimmed}

Псевдокласс `:empty-trimmed` позволяет выбирать элементы без текстового содержимого. В отличие от нативного псевдокласса CSS [`:empty`](https://developer.mozilla.org/en-US/docs/Web/CSS/:empty), который соответствует элементам, вообще не имеющим дочерних узлов (ни элементов, ни текстовых), `:empty-trimmed` проверяет `textContent` элемента **и его потомков**. Он также находит элементы, текстовое содержимое которых состоит только из пробельных символов, включая неразрывные пробелы, такие как `&nbsp;`.

**Синтаксис**

```text
[target]:empty-trimmed
```

- `target` — необязательный, стандартный или расширенный CSS-селектор, может быть пропущен для проверки *любых* элементов

:::note

У этого псевдокласса нет аргументов.

:::

:::info Совместимость

Добавлено в ExtendedCSS v2.0.0.

Правила с псевдоклассом `:empty-trimmed` поддерживаются расширением AdGuard для браузера версии 5.5 и выше. Такие правила не работают в Блокировщике контента AdGuard.

:::

**Примеры**

`div > p:empty-trimmed` выбирает `p#empty`, `p#spaces`, `p#nbsp`, `p#child-empty` и `p#comment`:

```html
<!-- HTML-код -->
<div>
  <p id="empty"></p>
  <p id="spaces">   </p>
  <p id="nbsp">&nbsp;</p>
  <p id="text">привет</p>
  <p id="child-empty"><span></span></p>
  <p id="child-text"><span>мир</span></p>
  <p id="comment"><!-- скрыто --></p>
  <p id="zwsp">&#x200B;</p>
</div>
```

`div > p:not(:empty-trimmed)` выбирает `p#text`, `p#child-text` и `p#zwsp`.

:::note

Элемент, подобный `<p><span></span></p>` , соответствует `:empty-trimmed` (его текстовое содержимое пустое), но не соответствует **** , соответствует нативному `:empty` (у него есть дочерний элемент) `<span>` узел).

Elements containing only HTML comments (e.g. `<!-- hidden -->`) also match `:empty-trimmed`, because comment nodes are not reflected in `textContent`.

Символы нулевой ширины, такие как пробел нулевой ширины (`\u200B`), **не** считаются пробельными символами. Элемент, содержащий только символы нулевой ширины, **не** соответствует `:empty-trimmed`.

:::

#### Псевдокласс `:if-not()` (удалён) {#extended-css-if-not}

:::danger Уведомление об удалении

Псевдокласс `:if-not()` удалён и больше не поддерживается. Правила с ним считаются недействительными.

:::

Этот псевдокласс изначально был сокращением для `:not(:has())`. Он поддерживался ExtendedCss для лучшей совместимости с подписками на некоторые фильтры.

### Приоритет косметических правил {#cosmetic-rules-priority}

То, как применяются правила **скрытия элементов** и **CSS-правила**, зависит от платформы.

**В AdGuard для Windows, AdGuard для Mac, AdGuard для Android и AdGuard для Linux** мы используем таблицу стилей, встроенную в страницу. Приоритет у косметических правил такой же, как и у любых других таблиц стилей CSS на сайтах. Но есть ограничение: [правила скрытия элементов](#cosmetic-elemhide-rules) и [CSS-правила](#cosmetic-css-rules) не могут обходить встроенные стили. В таких случаях рекомендуется использовать расширенные селекторы или HTML-фильтрацию.

**В Браузерном расширении AdGuard** используются так называемые «пользовательские таблицы стилей». Их приоритет выше, даже чем у встроенных стилей.

**Расширенные CSS-селекторы** используют для работы JavaScript и добавляют встроенные стили сами, поэтому могут игнорировать любой стиль.

## Правила фильтрации HTML {#html-filtering-rules}

В большинстве случаев для фильтрации рекламы достаточно базовых и косметических правил. Но иногда необходимо изменить HTML-код самой страницы перед её загрузкой. Для этого применяются правила фильтрации HTML-контента. Они позволяют указать, какие HTML-элементы необходимо вырезать из страницы перед тем, как страница попадёт в браузер.

:::info Совместимость

Правила HTML-фильтрации поддерживаются в AdGuard для Windows, AdGuard для Mac, AdGuard для Android, AdGuard для Linux, а также в Браузерном расширении AdGuard для Firefox. Такие правила не работают в расширениях для других браузеров, потому что они не могут модифицировать содержимое страниц на сетевом уровне.

Синтаксис с необязательным `value` в атрибутах поддерживается в AdGuard для Windows, AdGuard для Mac и AdGuard для Android с CoreLibs версии 1.18 или выше. Он также поддерживается Браузерным расширением AdGuard версии 5.2 или выше. Для других продуктов и предыдущих версий значение `value` должно быть **всегда** указано. В противном случае правило будет считаться неправильным и игнорироваться.

:::

### Синтаксис

Синтаксис, поддерживаемый AdGuard для Windows, AdGuard для Mac, AdGuard для Android, AdGuard для Linux с CoreLibs и Браузерным расширением AdGuard до версии 5.2:

```text
     selector = [tagName] [attributes] [pseudoClasses]
   combinator = ">"
         rule = [domains] "$$" selector *(combinator selector)
      domains = [domain0, domain1[, ...[, domainN]]]
   attributes = "[" name0[ = value0] "]" "[" name1[ = value2] "]" ... "[" nameN[ = valueN] "]"
pseudoClasses = pseudoClass *pseudoClass
  pseudoClass = ":" pseudoName [ "(" pseudoArgs ")" ]
```

- **`tagName`** — имя элемента в нижнем регистре, например, `div` или `script`.
- **`domains`** — ограничение на домены, на страницах которых будет применено правило. Те же принципы, что и в [синтаксисе правил скрытия элементов](#cosmetic-elemhide-rules).
- **`attributes`** — список атрибутов, ограничивающих выбор элементов. `name` — обязателен, имя атрибута; `value` — необязательный (может быть не указан), подстрока, которая содержится в значении атрибута.
- **`pseudoName`** — имя псевдокласса.
- **`pseudoArgs`** — аргументы псевдокласса, записанного в виде функции.
- **`combinator`** — оператор, который работает аналогично [CSS-комбинатору дочерних элементов](https://developer.mozilla.org/en-US/docs/Web/CSS/Child_combinator): то есть `selector` справа от `combinator` будет относиться только к элементу, прямой родительский элемент которого соответствует `selector` слева от `combinator`.

Синтаксис, поддерживаемый Браузерным расширением AdGuard версии 5.3 или более поздней:

```text
         rule = [domains] "$$" selector
      domains = [domain0, domain1[, ...[, domainN]]]
```

- **`selector`** — [CSS-селектор](https://developer.mozilla.org/en-US/docs/Web/Guide/CSS/Getting_Started/Selectors), определяющий элемент(ы), которые необходимо удалить из HTML-кода до загрузки страницы.
- **`domains`** — доменное ограничение для правила. Те же принципы, что и в [синтаксисе правил скрытия элементов](#cosmetic-elemhide-rules).

:::caution Ограничения

К расширению AdGuard для браузера версии 5.3 и выше применяются следующие ограничения:

- Псевдоэлементы (например, `::before`, `::after`) не поддерживаются, поскольку они неприменимы в контексте фильтрации HTML.

:::

### Примеры

**HTML-код:**

```html
<script data-src="/banner.js"></script>
```

**Правило:**

```adblock
example.org$$script[data-src="banner"]
```

Это правило удалит из кода страниц все элементы `script` с атрибутом `data-src`, содержащим подстроку `banner`. Правило применяется только к `example.org` и всем его поддоменам.

Если значение атрибута опущено в правиле, то элемент будет удалён, если он содержит указанный атрибут, независимо от его значения. Таким же образом можно удалить элементы, атрибуты которых не имеют вообще никакого значения.

```html
<div some_attribute="some_value"></div>
<div some_attribute></div>
```

```adblock
example.org$$div[some_attribute]
```

Это правило удаляет все элементы `div` с атрибутом `some_attribute` на `example.org` и всех его поддоменах. Таким образом, оба элемента `div` из приведённого выше примера будут удалены.

### Специальные атрибуты {#html-filtering-rules--special-attributes}

Помимо проверки стандартных атрибутов HTML, вы можете фильтровать элементы на основе содержащегося в них текста или содержимого скриптов.

#### `:contains()`

Рекомендуемый способ фильтрации элементов по их содержимому — использование псевдокласса `:contains()`. Он позволяет выбирать элементы на основе фактического текста или переменных скрипта, которые они содержат, с поддержкой как обычных текстовых строк, так и регулярных выражений.

**Примеры:**

```adblock
example.com$$script:contains(Adverts)
example.com$$div:contains(Sponsored by)
example.com$$script:contains(/ad_system_\d+/)
```

Первое правило удаляет любой тег `<script>`, содержащий слово `Adverts`. Второе нацелено на любой `<div>` , содержащий фразу `Sponsored by`. Третье правило использует регулярное выражение для сопоставления с динамическими шаблонами скриптов.

:::note

The argument of `:contains()` is the raw text between the parentheses, taken as-is: quotes (of any kind), if present, are literal characters of the text to match, not delimiters. For example, `:contains("Sponsored by")` matches text containing the characters `"Sponsored by"` (double quotes included). The argument may also contain unbalanced parentheses, e.g. `:contains((function(g,b,a,c,e,d)`.

:::

:::caution Скоро устареет

Перечисленные ниже атрибуты являются устаревшими функциями, сохранёнными исключительно для обратной совместимости. В будущих обновлениях их поддержка может быть прекращена. Предпочтительнее использовать псевдокласс `:contains()` там, где это возможно.

:::

Each of these attributes has an equivalent `:contains()` form, and filter lists are converted to these forms where possible:

| Attribute form                                  | Equivalent `:contains()` form                          |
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

Это наиболее часто используемый специальный атрибут. Он ограничивает выбор теми элементами, внутренний HTML-код которых содержит указанную подстроку.

Используйте `""` для экранирования `"`, например: `$$script[tag-content="alert(""this is ad"")"]`

Например, рассмотрим такой HTML-код:

```html
<script type="text/javascript">
    document.write('<div>banner text</div>" />');
</script>
```

Следующее правило удалит все `script`-элементы с подстрокой `banner` в их коде:

```adblock
$$script[tag-content="banner"]
```

:::caution Ограничения

Специальный атрибут `tag-content` не должен появляться в селекторе слева от комбинатора `>`.

This limitation does not apply to AdGuard Browser Extension v5.3 or later.

:::

#### `wildcard`

Этот специальный атрибут работает почти как `tag-content` и позволяет проверить внутренний HTML-код документа. Правило проверит, удовлетворяет ли HTML-код элемента заданному [шаблону поиска](https://en.wikipedia.org/wiki/Glob_(programming)).

Используйте `""` для экранирования `"`, например: `$$script[wildcard=""banner""]`

Например: `$$script[wildcard="*banner*text*"]`

Оно проверяет, что код элемента содержит две последовательные подстроки `banner` и `text`.

:::caution Ограничения

Специальный атрибут `wildcard` не должен появляться в селекторе слева от комбинатора `>`.

This limitation does not apply to AdGuard Browser Extension v5.3 or later.

:::

#### `max-length`

Задаёт максимальную длину содержимого HTML-элемента. Если этот параметр задан и длина содержимого превышает указанное значение, правило не применяется к элементу.

Например:

```adblock
$$div[tag-content="banner"][max-length="400"]
```

Это правило удалит все элементы `div`, код которых содержит подстроку `banner` и длина которых не превышает `400` символов.

:::caution Ограничения

The `max-length` special attribute must not appear in a selector to the left of a `>` combinator.

This limitation does not apply to AdGuard Browser Extension v5.3 or later.

:::

#### `min-length`

Задаёт минимальную длину содержимого HTML-элемента. Если этот параметр задан и длина содержимого меньше заданного значения, правило не применяется к элементу.

Например:

```adblock
$$div[tag-content="banner"][min-length="400"]
```

Это правило удалит все элементы `div`, код которых содержит подстроку `banner` и длина которых превышает `400` символов.

:::caution Ограничения

Специальный атрибут `min-length` не должен появляться в селекторе слева от комбинатора `>`.

This limitation does not apply to AdGuard Browser Extension v5.3 or later.

:::

### Псевдоклассы {#html-filtering-rules--pseudo-classes}

#### `:contains()` {#html-filtering-rules--contains}

##### Синтаксис

```text
:contains(value)
```

where `value` is:

- Raw text between the parentheses of the pseudo-class, taken as-is and matched as a literal substring. Quotes (of any kind) inside the text are literal characters of the matched text, not delimiters: `:contains("Sponsored by")` matches text containing the characters `"Sponsored by"` (double quotes included). The text may also contain unbalanced parentheses, e.g. `:contains((function(g,b,a,c,e,d)` — the argument runs from the opening parenthesis up to the last closing parenthesis of the selector.
- Argument in the `/regexp/flags` form is treated as a regular expression.

:::note

`:-abp-contains()` и `:has-text()` являются синонимами для `:contains()`.

:::

:::info Совместимость

The `:contains()` pseudo-class is supported by AdGuard for Windows, AdGuard for Mac, AdGuard for Android, AdGuard for Linux with [CoreLibs][] v1.13 or later, and AdGuard Browser Extension v5.3 or later.

Псевдокласс `:contains()` поддерживается AdGuard для Windows, AdGuard для Mac, AdGuard для Android, AdGuard для Linux с [CoreLibs][] версии 1.13 или более поздней, а также AdGuard Browser Extension версии 5.3 или более поздней.

:::

Требует, чтобы внутренний HTML-код элемента содержал указанный текст или соответствовал указанному регулярному выражению.

:::caution Ограничения

Псевдокласс `:contains()` не должен появляться в селекторе слева от комбинатора `>`.

This limitation does not apply to AdGuard Browser Extension v5.3 or later.

A regular expression argument is compiled by the regular expression engine of the product. In AdGuard for Windows, AdGuard for Mac, AdGuard for Android, and AdGuard for Linux the engine is PCRE2, which limits the number in a repetition (quantifier) — `{n}`, `{n,m}`, `{n,}` — to `65535`. A pattern with a larger number is invalid, and the rule is ignored by these products.

This is why a content length condition cannot use a value above `65535` in these products: the length is matched with a quantifier, so the pattern `/^(?=.{0,300000}$).*/s` is invalid. To match elements by a larger content length, use the [`max-length`](#max-length) or [`min-length`](#min-length) attribute.

:::

### Исключения

По аналогии с правилами скрытия, существует специальный тип правил, отключающий действие выбранного правила HTML-фильтрации для определённых доменов. Синтаксис тот же, просто нужно заменить `$$` на `$@$`.

Например, в фильтре есть правило:

```adblock
$$script[tag-content="banner"]
```

Если вы хотите отключить его для домена `example.com`, вы можете создать правило исключения:

```adblock
example.com$@$script[tag-content="banner"]
```

В некоторых случаях может потребоваться отключение всех запрещающих правил. Например, на время тестирования. Для этого воспользуйтесь правилом исключения без указания домена.

```adblock
$@$script[tag-content="banner"]
```

Применять такие исключения рекомендуется только в случае, когда изменить само правило скрытия невозможно. Во всех остальных случаях лучше изменить исходное правило, используя ограничение на домены.

## Правила JavaScript {#javascript-rules}

AdGuard поддерживает особый тип правил, который позволяет внедрять любой код JavaScript на страницы сайтов.

Мы **настоятельно рекомендуем** использовать [скриптлеты](#scriptlets) вместо JavaScript-правил везде, где это возможно. JS-правила должны помочь в процессе отладки, но в качестве долгосрочного решения следует использовать скриптлеты.

**Синтаксис**

```text
rule = [domains] "#%#" script
```

- **`domains`** — доменное ограничение для правила. Строится по тем же правилам, что и в случае [правил скрытия элементов](#cosmetic-elemhide-rules).
- **`script`** — произвольный JavaScript-код **в одну строку**.

**Примеры**

- `example.org#%#window.__gaq = undefined;` выполняет код `window.__gaq = undefined;` на всех страницах сайта `example.org` и всех его поддоменах.

**Исключения**

По аналогии с правилами скрытия, существует специальный тип правил, отключающий действие выбранного javascript-правила фильтрации для определённых доменов. Синтаксис тот же, просто нужно заменить `#%#` на `#@%#`.

Например, в фильтре есть правило:

```adblock
#%#window.__gaq = undefined;
```

Если вы хотите отключить его для домена `example.com`, вы можете создать правило исключения:

```adblock
example.com#@%#window.__gaq = undefined;
```

В некоторых случаях может потребоваться отключение всех запрещающих правил. Например, на время тестирования. Для этого воспользуйтесь правилом исключения без указания домена.

```adblock
#@%#window.__gaq = undefined;
```

Применять такие исключения рекомендуется только в случае, когда изменить само правило скрытия невозможно. Во всех остальных случаях лучше изменить исходное правило, используя ограничение на домены.

:::caution Ограничения

Правила JavaScript можно использовать только [**в доверенных фильтрах**](#trusted-filters).

:::

:::info Совместимость

JavaScript-правила не поддерживаются в AdGuard Content Blocker.

:::

## Правила скриптлета {#scriptlets}

Скриптлет — это функция JavaScript с расширенными возможностями для блокировки контента. Такие функции могут использоваться в декларативной манере в правилах фильтрации AdGuard.

:::note

AdGuard поддерживает множество различных скриптлетов. Чтобы добиться совместимости между различными блокировщиками, мы также поддерживаем синтаксис uBO и ABP.

:::

**Синтаксис правил блокировки**

```text
[domains]#%#//scriptlet(name[, arguments])
```

- `domains` — опционально, список доменов, к которым должно применяться правило;
- `name` — required, a name of the scriptlet from the AdGuard Scriptlets library;
- `arguments` — опционально, список аргументов в формате `string` (другие типы аргументов не поддерживаются).

**Примеры**

1. Применить скриптлет `abort-on-property-read` на всех страницах сайта `example.org` и его поддоменах, и передать ему аргумент `alert`:

    ```adblock
    example.org#%#//scriptlet('abort-on-property-read', 'alert')
    ```

1. Удалить класс `branding` из всех элементов `div[class^="inner"]` на всех страницах сайта `example.org` и его поддоменах:

    ```adblock
    example.org#%#//scriptlet('remove-class', 'branding', 'div[class^="inner"]')
    ```

**Синтаксис правил исключений**

Правила исключений могут отключать некоторые скриптлеты на определённых доменах. Синтаксис правил исключений скриптлетов аналогичен обычным правилам скриптлетов, но использует `#@%#` вместо `#%#`:

```text
[domains]#@%#//scriptlet([name[, arguments]])
```

- `domains` — опционально, список доменов, к которым должно применяться правило;
- `name` — optional, a name of the scriptlet to except from the applying; if not set, all scriptlets will not be applied;
- `arguments` — опционально, список аргументов `string` для соответствия одному и тому же правилу блокировки и его отключения.

**Примеры**

1. Отключить определённое правило скриптлетов, чтобы только `abort-on-property-read` применялось только на `example.org` и его поддоменах:

    ```adblock
    example.org,example.com#%#//scriptlet("abort-on-property-read", "alert")
    example.com#@%#//scriptlet("abort-on-property-read", "alert")
    ```

1. Отключить все скриптлеты `abort-on-property-read` для `example.com` и его поддоменов:

    ```adblock
    example.org,example.com#%#//scriptlet("abort-on-property-read", "alert")
    example.com#@%#//scriptlet("abort-on-property-read")
    ```

1. Отключить все скриптлеты для `example.com` и его поддоменов:

    ```adblock
    example.org,example.com#%#//scriptlet("abort-on-property-read", "alert")
    example.com#@%#//scriptlet()
    ```

1. Применить `set-constant` и `set-cookie` к любой веб-странице. Из-за специального правила исключения скриптов только скрипт `set-constant` будет применён на `example.org` и его поддоменах:

    ```adblock
    #%#//scriptlet('set-constant', 'adList', 'emptyArr')
    #%#//scriptlet('set-cookie', 'accepted', 'true')
    example.org#@%#//scriptlet('set-cookie')
    ```

1. Применить `adjust-setInterval` к любой веб-странице и `set-local-storage-item` на `example.com` и его поддоменах, но есть также несколько правил исключения скриптлетов, поэтому правила скриптлетов не будут применяться на `example.com` и его поддоменах:

    ```adblock
    #%#//scriptlet('adjust-setInterval', 'count', '*', '0.001')
    example.com#%#//scriptlet('set-local-storage-item', 'ALLOW_COOKIES', 'false')
    example.com#@%#//scriptlet()
    ```

Подробнее [об отладке скриптлетов](#debug-scriptlets).

Более подробную информацию о скриптлетах можно найти [на GitHub](https://github.com/AdguardTeam/Scriptlets#scriptlets).

:::caution Ограничения

Правила скриптлетов можно использовать только [**в доверенных фильтрах**](#trusted-filters).

:::

:::info Совместимость

Скриптлеты не поддерживаются в AdGuard Content Blocker.

The full syntax of scriptlet exception rules is supported by AdGuard for Windows, AdGuard for Mac, AdGuard for Android, and AdGuard for Linux with [CoreLibs][] v1.16 or later, and AdGuard Browser Extension for Chrome, Firefox, and Edge with [TSUrlFilter][] v3.0 or later. Предыдущие версии поддерживали только правила исключений, которые отключали определённые скриптлеты.

:::

### Доверенные скриптлеты {#trusted-scriptlets}

Доверенные скриптлеты — это [скриптлеты](#scriptlets) с расширенной функциональностью. У них тот же синтаксис и ограничения. У имён доверенных скриптлетов есть префикс `trusted-`, например, `trusted-set-cookie`, чтобы их было легко отличить от обычных скриптлетов.

:::note

Доверенные скриптлеты несовместимы с другими блокировщиками рекламы, кроме AdGuard.

:::

:::caution Ограничения

Правила доверенных скриптлетов могут использоваться только [**в доверенных фильтрах**](#trusted-filters).

:::

:::info Совместимость

Правила доверенных скриптлетов не поддерживаются в AdGuard Content Blocker.

:::

Подробнее [об отладке скриптлетов](#debug-scriptlets).

Более подробную информацию о доверенных скриптлетах можно найти [на GitHub](https://github.com/AdguardTeam/Scriptlets#trusted-scriptlets).

## Модификаторы для небазовых правил {#non-basic-rules-modifiers}

Любое правило можно изменить с помощью модификаторов, описанных ниже.

**Синтаксис**

```text
rule = "[$" modifiers "]" [rule text]
modifiers = modifier0[, modifier1[, ...[, modifierN]]]
```

- **`modifier`** — набор модификаторов, описанных ниже.
- **`rule text`** — правило, которое нужно модифицировать.

Например: `[$domain=example.com,app=test_app]##selector`.

В значениях модификаторов следующие символы должны быть экранированы: `[`, `]`, `,` и `\` (если он не используется для экранирования). Используйте `\`, чтобы экранировать их. Например, экранированная скобка выглядит так: `\]`.

| Модификатор \ Продукты               | [Приложения CoreLibs][cl-apps] |        [AdGuard для Chromium][ext-chr]         |        [AdGuard для Chrome MV3][ext-mv3]         |         [AdGuard для Firefox][ext-ff]          | [AdGuard для iOS][ios-app] | [AdGuard Mini for Mac][mini-mac] | [AdGuard Mini for Android][mini-android] |
| ------------------------------------- |:------------------------------:|:----------------------------------------------:|:------------------------------------------------:|:----------------------------------------------:|:--------------------------:|:--------------------------------:|:----------------------------------------:|
| [$app](#non-basic-app-modifier)       |               ✅                |                       ❌                        |                        ❌                         |                       ❌                        |             ❌              |                ❌                 |                    ❌                     |
| [$domain](#non-basic-domain-modifier) |               ✅                |                       ✅                        | ✅ [*[1]](#non-basic-domain-modifier-limitations) |                       ✅                        |             ✅              |                ✅                 |                    ❌                     |
| [$path](#non-basic-path-modifier)     |               ✅                | ✅ [*[2]](#non-basic-path-modifier-limitations) |                        ❌                         | ✅ [*[2]](#non-basic-path-modifier-limitations) |             ✅              |                ✅                 |                    ❌                     |
| [$url](#non-basic-url-modifier)       |               ✅                | ✅ [*[3]](#non-basic-url-modifier-limitations)  |  ✅ [*[3]](#non-basic-url-modifier-limitations)   | ✅ [*[3]](#non-basic-url-modifier-limitations)  |             ❌              |                ❌                 |                    ❌                     |

:::note

- ✅ — полностью поддерживается
- ✅ * — поддерживается, но надёжность может быть разной или могут возникнуть ограничения; ознакомьтесь с описанием модификатора для получения подробной информации
- ❌ — не поддерживается

:::

### **`$app`** {#non-basic-app-modifier}

Модификатор `$app` ограничивает действие правила до конкретного приложения или списка приложений. Поведение и синтаксис модификатора полностью совпадают с соответствующим [модификатором `$app` для базовых правил](#app-modifier).

**Примеры**

- `[$app=org.example.app]example.com##.textad` скрывает `div` с классом `textad` на `example.com` и всех поддоменах в запросах, отправленных из приложения Android `org.example.app`.
- `[$app=~org.example.app1|~org.example.app2]example.com##.textad` скрывает `div` с классом `textad` на `example.com` и всех поддоменах в запросах, отправленных из любого приложения, кроме `org.example.app1` и `org.example.app2`.
- `[$app=com.apple.Safari]example.org#%#//scriptlet('prevent-setInterval', 'check', '!300')` применяет скриптлет `prevent-setInterval` только в браузере Safari на Mac.
- `[$app=org.example.app]#@#.textad` отключает все правила `##.textad` для всех доменов при использовании `org.example.app`.

:::info Совместимость

Правила с модификатором `$app` поддерживаются в AdGuard для Windows, AdGuard для Mac, AdGuard для Android и AdGuard для Linux.

:::

### **`$domain`** {#non-basic-domain-modifier}

Модификатор `$domain` ограничивает область действия правила списком доменов и их поддоменов. Поведение и синтаксис модификатора полностью совпадают с соответствующим [модификатором `$domain` для базовых правил](#domain-modifier).

**Примеры**

- `[$domain=example.com]##.textad` скрывает элемент `div` с классом `textad` на домене `example.com` и всех его поддоменах.
- `[$domain=example.com|example.org]###adblock` — hides an element with attribute `id` equals `adblock` at `example.com`, `example.org` and all subdomains.
- `[$domain=~example.com]##.textad` скрывает `div`-элементы с классом `textad` на всех доменах, кроме `example.com` и всех его поддоменов.

Существует 2 способа указать ограничения домена для небазовых правил:

1. «классический»: обозначить ограничение на домены перед маской и атрибутами правила: `example.com##.textad`;
2. с помощью модификаторов: обозначить ограничение на домены через модификатор `$domain`: `[$domain=example.com]##.textad`.

Однако правила с ограничением доменов смешанного стиля считаются недействительными. Так, например, правило `[$domain=example.org]example.com##.textad` будет проигнорировано.

### Небазовые ограничения модификатора `$domain` {#non-basic-domain-modifier-limitations}

:::caution Ограничения

Так как небазовый `$domain` работает так же, как и базовый, он имеет те же [ограничения](#domain-modifier-limitations).

:::

:::info Совместимость

Такие правила с модификатором `$domain` поддерживаются AdGuard для Windows, AdGuard для Mac, AdGuard для Android, Браузерным расширением AdGuard для Chrome, Chrome MV3, Firefox и Edge.

:::

### **`$path`** {#non-basic-path-modifier}

Модификатор `$path` ограничивает область применения правила определёнными местами или страницами на сайтах.

**Синтаксис**

```text
$path ["=" pattern]
```

`pattern` — опционально, маска пути, которой ограничивается правило. Его синтаксис и поведение почти такие же, как [в шаблоне базовых правил](#basic-rules-syntax). Вы также можете использовать [специальные символы](#basic-rules-special-characters), кроме `||`, который в этом случае не имеет смысла (см. примеры ниже).

Если не задан `pattern` для `$path`, правило будет применяться только на главной странице сайта.

Модификатор `$path` также соответствует строке запроса.

Модификатор `$path` поддерживает регулярные выражения [так же, как и базовые правила](#regexp-support).

**Примеры**

- `[$path=page.html]##.textad` скрывает `div` с классом `textad` на `/page.html` или `/page.html?<query>` или `/sub/page.html` или `/another_page.html`
- `[$path=/page.html]##.textad` скрывает `div` с классом `textad` на `/page.html` или `/page.html?<query>` или `/sub/page.html` любого домена, но не на `/another_page.html`
- `[$path=|/page.html]##.textad` скрывает `div` с классом `textad` на `/page.html` или `/page.html?<query>` любого домена, но не на `/sub/page.html`
- `[$path=/page.html|]##.textad` скрывает `div` с классом `textad` на `/page.html` или `/sub/page.html` любого домена, но не на `/page.html?<query>`
- `[$path=/page*.html]example.com##.textad` скрывает `div` с классом `textad` на `/page1.html`, `/page2.html` или любом другом пути, соответствующем `/page<...>.html` сайта `example.com`
- `[$path]example.com##.textad` скрывает `div` с классом `textad` на главной странице `example.com`
- `[$domain=example.com,path=/page.html]##.textad` скрывает `div` с классом `textad` на `page.html` домена `example.com` и всех его поддоменах, но не на `another_page.html`
- `[$path=/\\/(sub1|sub2)\\/page\\.html/]##.textad` скрывает `div` с классом `textad` как на `/sub1/page.html`, так и на `/sub2/page.html` любого домена (обратите внимание на [специальные экранированные символы](#non-basic-rules-modifiers-syntax))

#### Синтаксис пути в домене {#path-in-domain-syntax}

Для косметических правил можно использовать упрощённый синтаксис пути в домене, указав путь непосредственно в доменной части правила вместо использования модификатора `$path`.

**Синтаксис**

```text
   rule = [targets] "##" selector
targets = [target0, target1[, ...[, targetN]]]
 target = domain [path]
```

**Примеры:**

- `example.org/checkout##.promo-banner` — скрывает элементы `.promo-banner` только на страницах оформления заказа
- `news.site.com/article##.sidebar-ad` — скрывает рекламу на боковой панели только на страницах статей
- `domain1.com,example.org/path##.banner` — применяется ко всем страницам на `domain1.com` и только к страницам `/path` на `example.org`
- `/example\.org\/article\d+/##.ad` — скрывает рекламу на страницах статей с числовыми идентификаторами

Синтаксис пути в домене работает со всеми типами косметических правил (`##`, `#@#`, `#$#`, `$$`, `$@$`, `#%#`, `#@%#`)

:::info Совместимость

Path-in-domain syntax has been introduced in [CoreLibs][] v1.20, Browser extension v5.4.

:::

#### Ограничения модификатора `$path` {#non-basic-path-modifier-limitations}

:::caution Ограничения

В браузерном расширении AdGuard небазовый модификатор `$path` совместим с другими небазовыми модификаторами, только если он указан последним, например: `[$domain=/example.(com|org)/,path=/foo]##.ad`. В противном случае он может работать не так, как ожидается.

:::

:::info Совместимость

Rules with `$path` modifier are not supported by AdGuard Mini for Android.

:::

### **`$url`** {#non-basic-url-modifier}

Модификатор `$url` ограничивает действие правила URL-адресами, соответствующими указанной маске.

**Синтаксис**

```text
url = pattern
```

где `pattern` практически то же самое, что и [`pattern` базовых правил](#basic-rules-syntax) за исключением того, что [некоторые символы](#non-basic-rules-modifiers-syntax) должны быть экранированы. [Специальные символы](#basic-rules-special-characters) и [регулярные выражения](#regexp-support) также поддерживаются.

**Примеры**

- `[$url=||example.com/content/*]##div.textad` скрывает `div` с классом `textad` в запросах, например, к `https://example.com/content/article.html` и `https://subdomain.example.com/content/article.html`.
- `[$url=||example.org^]###adblock` скрывает элемент с атрибутом `id` равным `adblock` в запросах к `example.org` и всем его поддоменам.
- `[$url=/\[a-z\]+\\.example\\.com^/]##.textad` скрывает `div`-элементы класса `textad` для всех доменов, соответствующих регулярному выражению `[a-z]+\.example\.com^`.

#### Ограничения модификатора `$url` {#non-basic-url-modifier-limitations}

:::caution Ограничения

В Браузерном расширении AdGuard небазовый модификатор `$url` несовместим с доменно-специфичными правилами и другими небазовыми модификаторами — [`$domain`](#non-basic-domain-modifier) и [`$path`](#non-basic-path-modifier). Например, правило `[$url=/category/*]example.com###textad` не будет применено.

:::

:::info Совместимость

Rules with the `$url` modifier are supported by AdGuard for Windows, AdGuard for Mac, AdGuard for Android, and AdGuard for Linux with [CoreLibs][] v1.11 or later, and AdGuard Browser Extension with [TSUrlFilter][] v3.0.0 or later.

:::

## Информация для разработчиков фильтров

Если вы разрабатываете сторонний фильтр, известный AdGuard, вам может быть интересна информация, представленная в этом разделе. Имейте в виду, что подсказки будут применяться только к зарегистрированным фильтрам. Фильтр считается зарегистрированным и известным AdGuard, если он присутствует [в индексе известных фильтров](https://filters.adtidy.org/extension/chromium/filters.json). Если вы хотите, чтобы ваш фильтр был зарегистрирован, направьте запрос в [репозиторий AdguardFilters](https://github.com/AdguardTeam/AdguardFilters).

### Директивы препроцессора

Мы предоставляем директивы препроцессора, которые могут использоваться разработчиками фильтров для улучшения совместимости с различными блокировщиками рекламы, а также обеспечиваем:

- [включение файла](#include-directive)
- [условное применение правил по типу блокировщика рекламы](#conditions-directive)
- [указание блокировщика контента для правил, применяемых в Safari](#safari-affinity-directive)

:::note

Любая ошибка в директиве препроцессора приведёт к тому, что AdGuard не сможет обновить фильтр так же, как если бы URL-адрес фильтра был недоступен.

Препроцессорные директивы можно использовать в пользовательских правилах или фильтрах.

:::

#### Включение файла {#include-directive}

Директива `!#include` позволяет включить содержимое указанного файла в фильтр. Она поддерживает только файлы из того же источника, чтобы удостовериться, что разработчик фильтров является владельцем указанного файла. Включённый файл также может содержать директивы препроцессора (даже другие`!#include`-директивы). Блокировщики должны принимать во внимание случай рекурсивного использования `!#include` и внедрять защитный механизм.

**Синтаксис**

```adblock
!#include file_path
```

where `file_path` is a same origin absolute URL or a path relative to the directory of the file that contains the directive. A path that starts with `/` is also relative to that directory: the leading slash is ignored.

Файлы должны находиться на том же домене, но могут быть расположены в другой директории.

A relative or root-absolute include must stay inside the directory of the file that contains the directive. If such an include points outside this directory, the ad blocker ignores the include and continues the filter update. The ad blocker does not download the file. This also applies to paths with `..`, percent-encoded dot segments, or encoded path separators.

An absolute URL from the same origin is allowed from any folder.

An absolute `file:` URL target is a local source. It follows the same containment rule: the ad blocker resolves it inside the directory of the file that contains the directive, and ignores a target outside this directory without downloading it. A `file:` target is resolved only when the filter itself is loaded from a `file:` URL. In a filter that is loaded from another URL, the ad blocker ignores the include without a request.

A scheme-less target whose first path segment has the `userinfo@host` shape, for example `user:pass@example.org/path/includedfile.txt`, is invalid. The ad blocker rejects it with an error before it reads a file or makes a request. The error hides the username and the password. The query and the fragment are not part of the path, so a colon and an at sign in them are ignored. Both `/` and `\` separate path segments here. A colon in a later path segment is not userinfo, so `sub/file:name@2x.txt` stays a path. An at sign without a userinfo colon also stays a path, for example `file@2x.txt`. An absolute Windows path stays a path, for example `C:\filters\include.txt`, and the same target is ignored for a URL origin. A drive-relative path such as `C:file@2x.txt` is rejected because it has the userinfo shape.

If an included file inside this directory is not found or unavailable, the whole filter update should fail.

:::info Совместимость

Ignoring an `!#include` that points outside the directory of the file that contains the directive is supported by the [FiltersDownloader][gh-filters-downloader] v3.1.0 or later. Earlier versions may download such an include or fail the filter update.

:::

:::info Совместимость

An absolute `file:` URL target in `!#include` is supported by the [FiltersDownloader][gh-filters-downloader] v4.0.0 or later. Earlier versions may build a doubled path and fail the filter update, or reject such an include.

:::

:::info Совместимость

A scheme-less `!#include` target whose first path segment has the `userinfo@host` shape is rejected by the [FiltersDownloader][gh-filters-downloader] v4.0.0 or later. Earlier versions may resolve it as a path, drop the include, or fail with a different error.

:::

:::info Совместимость

A cyclic `!#include`, where a filter includes itself directly or through another file, is rejected with the `Cyclic include detected` error by the [FiltersDownloader][gh-filters-downloader] v4.0.0 or later. Earlier versions may repeat the download until it fails.

:::

Same-origin limitation should be disabled for local custom filters.

**Примеры**

Filter URL: `https://example.org/path/filter.txt`

```adblock
! Корректный (тот же источник):
!#include https://example.org/path/includedfile.txt
!
! Корректный (относительный путь):
!#include /includedfile.txt
!#include ../path2/includedfile.txt
!
! Ignored (outside the directory):
!#include ../path2/includedfile.txt
!
! Invalid (another origin):
!#include https://domain.com/path/includedfile.txt
!
! Invalid (scheme-less userinfo):
!#include user:pass@example.org/path/includedfile.txt
```

#### Условия {#conditions-directive}

Filter maintainers can use conditions to supply different rules depending on the ad blocker type. A conditional directive beginning with an `!#if` directive must explicitly be terminated with an `!#endif` directive. Conditions support all basic logical operators. Both operands of `&&` and `||` must be non-empty. An empty operand makes the condition invalid, for example `!#if adguard ||`.

There are two possible scenarios:

1. Если блокировщик рекламы встречает директиву `!#if` и не встречает директиву `!#else`, то он компилирует код между директивами `!#if` и `!#endif` только в том случае, если указанное условие истинно.

1. Если существует директива `!#else`, код между `!#if` и `!#else` будет скомпилирован, если условие истинно; в противном случае будет скомпилирован код между `!#else` и `!#endif`.

:::note

Whitespaces matter. `!#if` is a valid directive, while `!# if` is not.

:::

**Синтаксис**

```adblock
!#if (условия)
rules_list
!#endif
```

или

```adblock
!#if (условия)
true_conditions_rules_list
!#else
false_conditions_rules_list
!#endif
```

где:

- `!#if (conditions)` — start of the block when conditions are true
- `conditions` — точно так же, как и в случае с некоторыми популярными языками программирования, условия препроцессинга основаны на константах, объявляемых блокировщиками. Разработчики блокировщиков самостоятельно определяют, какие именно константы объявлять. Возможные значения:
    - `adguard` объявляется всегда; даёт разработчикам фильтров понять, что это один из продуктов AdGuard; должно быть достаточно в 95% случаев
    - специфичные для конкретных продуктов константы, которые нужны в редких случаях, когда правило должно работать (или не работать — тогда перед константой используйте `!`) только для конкретного продукта:
        - `adguard_app_windows` — AdGuard для Windows
        - `adguard_app_mac` — AdGuard для Mac
        - `adguard_app_cli` — AdGuard для Linux
        - `adguard_app_android` — AdGuard для Android
        - `adguard_app_ios` — AdGuard для iOS
        - `adguard_ext_safari` — AdGuard для Safari
        - `adguard_ext_chromium` — Браузерное расширение AdGuard для Chrome (и браузеров на основе Chrome, например, новый Microsoft Edge)
        - `adguard_ext_chromium_mv3` — [AdGuard для Chrome MV3][ext-mv3]
        - `adguard_ext_firefox` — Браузерное расширение AdGuard для Firefox
        - `adguard_ext_edge` — Браузерное расширение AdGuard для Edge Legacy
        - `adguard_ext_edge_mv3` — AdGuard Browser Extension for Edge MV3
        - `adguard_ext_opera` — Браузерное расширение AdGuard для Opera
        - `adguard_ext_opera_mv3` — AdGuard Browser Extension for Opera MV3
        - `adguard_ext_android_cb` — AdGuard Content Blocker для мобильных браузеров Samsung и Яндекс
        - `ext_ublock` — особый случай; эта константа объявляется, когда версия фильтра для uBlock компилируется при помощи [FiltersRegistry][]
        - `cap_html_filtering` — продукты, поддерживающие правила HTML-фильтрации: AdGuard для Windows, AdGuard для Mac, AdGuard для Android и AdGuard для Linux
- `!#else` — начало блока, когда условия ложны
- `rules_list`, `true_conditions_rules_list`, `false_conditions_rules_list` — списки правил
- `!#endif` — конец блока

**Примеры**

```adblock
! для всех продуктов AdGuard, кроме AdGuard для Safari
!#if (adguard && !adguard_ext_safari)
||example.org^$third-party
domain.com##div.ad
!#endif
```

```adblock
! директивы можно комбинировать
!#if (adguard_app_android)
!#include /androidspecific.txt
!#endif
```

```adblock
!#if (adguard && !adguard_ext_safari)
! для всех продуктов AdGuard, кроме AdGuard для Safari
||example.org^$third-party
domain.com##div.ad
!#else
! только для AdGuard для Safari
||subdomain.example.org^$third-party
!#endif
```

:::info Совместимость

An `!#if` condition with an empty operand, for example `!#if adguard||` or `!#if unknown_platform&&`, is rejected by the [FiltersDownloader][gh-filters-downloader] v4.0.0 or later. Earlier versions may resolve the condition to `true` or `false`, or throw an error, depending on the other operand.

:::

:::info Совместимость

The `!#else` directive is supported by the [FiltersDownloader][gh-filters-downloader] v1.1.20 or later.

It is already supported for filter lists compiled by the [FiltersRegistry][], but it still may not be supported by AdGuard products when adding a filter list with `!#else` as a custom one. The following products will support it in the mentioned versions or later:

- AdGuard для Windows, Mac и Android c [CoreLibs][] 1.13;
- Браузерное расширение AdGuard 4.2.208;
- AdGuard 1.11.16 для Safari.

:::

:::info Совместимость

Unspaced `&&` and `||` operators in `!#if` conditions are supported by the [FiltersDownloader][gh-filters-downloader] v4.0.0 or later. Earlier versions remove the last character of the left operand when the operator has no spaces, for example `!#if adguard&&adguard_ext_chromium` may drop the block.

:::

:::info Совместимость

A conditional block with a nested `!#if` and an outer `!#else` is resolved correctly by the [FiltersDownloader][gh-filters-downloader] v4.0.0 or later. Earlier versions can drop the rules between `!#else` and `!#endif`, or stop the resolution with an error.

:::

#### Правила фильтрации в Safari {#safari-affinity-directive}

Safari’s limit for each content blocker is 150,000 active rules. But in AdGuard Mini for Mac and AdGuard for iOS, we’ve split the rules into 6 content blockers, thus increasing the rule limit to 900,000.

Here is the composition of each content blocker:

- AdGuard General — Блокировка рекламы, Языковые
- AdGuard Privacy — Антитрекинг
- AdGuard Social — Виджеты социальных сетей, Раздражители
- AdGuard Security — Безопасность
- AdGuard Other — Другие
- AdGuard Custom — Собственные

User rules and allowlist are added to every content blocker.

:::caution

The main disadvantage of using multiple content blockers is that rules from different blockers are applied independently. Blocking rules are not affected by this, but unblocking rules may cause problems. If a blocking rule is in one content blocker and an exception is in another, the exception will not work. Filter maintainers use `!#safari_cb_affinity` to define Safari content blocker affinity for the rules inside of the directive block.

:::

**Синтаксис**

```adblock
!#safari_cb_affinity(content_blockers)
rules_list
!#safari_cb_affinity
```

где:

- `!#safari_cb_affinity(content_blockers)` — начало блока
- `content_blockers` — список блокировщиков контента, разделённых запятой. Возможные значения:
    - `general` — блокировщик контента AdGuard General
    - `privacy` — блокировщик контента AdGuard Privacy
    - `social` — блокировщик контента AdGuard Social
    - `security` — блокировщик контента AdGuard Security
    - `other` — блокировщик контента AdGuard Other
    - `custom` — блокировщик контента AdGuard Custom
    - `all` — специальное ключевое слово, которое означает, что правила должны быть включены во **все** блокировщики контента
- `rules_list` — список правил
- `!#safari_cb_affinity` — конец блока

**Примеры**

```adblock
! чтобы не скрывать указанный элемент, который скрывается Базовым фильтром:
!#safari_cb_affinity(general)
example.org#@#.adBanner
!#safari_cb_affinity
```

```adblock
! чтобы разблокировать запрос, который блокируется Фильтром счётчиков и систем аналитики:
!#safari_cb_affinity(privacy)
@@||example.org^
!#safari_cb_affinity
```

### Подсказки

"Hint" is a special comment, instruction to the filters compiler used on the server side (see [FiltersRegistry][]).

**Синтаксис**

```adblock
!+ HINT_NAME1(PARAMS) HINT_NAME2(PARAMS)
```

Multiple hints can be applied.

#### Подсказка `NOT_OPTIMIZED`

For each filter, AdGuard compiles two versions: full and optimized. Optimized version is much more lightweight and does not contain rules which are not used at all or used rarely.

Rules usage frequency comes from the collected [filter rules statistics](../tracking-filter-statistics). But filters optimization is based on more than that — some filters have specific configuration. This is how it looks like for Base filter:

```text
"filter": Базовый фильтр AdGuard,
"percent": 30,
"minPercent": 20,
"maxPercent": 40,
"strict": true
```

где:

- **filter** — идентификатор фильтра
- **percent** — expected optimization percent `~= (rules count in optimized filter) / (rules count in original filter) * 100`
- **minPercent** — нижняя граница значения `percent`
- **maxPercent** — верхняя граница значения `percent`
- **strict** — если включены `percent < minPercent` или `percent > maxPercent` и строгий режим, то компиляция фильтра должна завершиться неудачно, в противном случае должны использоваться оригинальные правила

In other words, `percent` is the "compression level". For instance, for the Base filter it is configured to 40%. It means that optimization algorithm should strip 60% of rules.

Eventually, here are the two versions of the Base filter for AdGuard Browser Extension:

- полная: https://filters.adtidy.org/extension/chromium/filters/2.txt
- оптимизированная: https://filters.adtidy.org/extension/chromium/filters/2_optimized.txt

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

#### Подсказки `PLATFORM` и `NOT_PLATFORM`

Used to specify the platforms to apply the rules. List of existing platforms and links to Base filter, for example, for each of them:

- `windows` — AdGuard для Windows — [https://filters.adtidy.org/windows/filters/2.txt](https://filters.adtidy.org/windows/filters/2.txt)

- `mac` — AdGuard для Mac — [https://filters.adtidy.org/mac_v3/filters/2.txt](https://filters.adtidy.org/mac_v3/filters/2.txt)

- `cli` — AdGuard для Linux — [https://filters.adtidy.org/cli/filters/2.txt](https://filters.adtidy.org/cli/filters/2.txt)

- `android` — AdGuard для Android — [https://filters.adtidy.org/android/filters/2.txt](https://filters.adtidy.org/android/filters/2_optimized.txt)

- `ios` — AdGuard для iOS — [https://filters.adtidy.org/ios/filters/2.txt](https://filters.adtidy.org/ios/filters/2_optimized.txt)

- `ext_chromium` — Браузерное расширение AdGuard для Chrome — [https://filters.adtidy.org/extension/chromium/filters/2.txt](https://filters.adtidy.org/extension/chromium/filters/2.txt)

- `ext_chromium_mv3` — Браузерное расширение AdGuard для Chrome MV3 — [https://filters.adtidy.org/extension/chromium-mv3/filters/2.txt](https://filters.adtidy.org/extension/chromium-mv3/filters/2.txt)

- `ext_ff` — Браузерное расширение AdGuard для Firefox — [https://filters.adtidy.org/extension/firefox/filters/2.txt](https://filters.adtidy.org/extension/firefox/filters/2.txt)

- `ext_edge` — Браузерное расширение AdGuard для Edge — [https://filters.adtidy.org/extension/edge/filters/2.txt](https://filters.adtidy.org/extension/edge/filters/2.txt)

- `ext_edge_mv3` — AdGuard Browser Extension for Edge MV3 — [https://filters.adtidy.org/extension/edge-mv3/filters/2.txt](https://filters.adtidy.org/extension/edge-mv3/filters/2.txt)

- `ext_opera` — Браузерное расширение AdGuard для Opera — [https://filters.adtidy.org/extension/opera/filters/2.txt](https://filters.adtidy.org/extension/opera/filters/2.txt)

- `ext_opera_mv3` — AdGuard Browser Extension for Opera MV3 — [https://filters.adtidy.org/extension/opera-mv3/filters/2.txt](https://filters.adtidy.org/extension/opera-mv3/filters/2.txt)

- `ext_safari` — AdGuard для Safari — [https://filters.adtidy.org/extension/safari/filters/2.txt](https://filters.adtidy.org/extension/safari/filters/2_optimized.txt)

- `ext_android_cb` — AdGuard Content Blocker — [https://filters.adtidy.org/extension/android-content-blocker/filters/2.txt](https://filters.adtidy.org/extension/android-content-blocker/filters/2_optimized.txt)

- `ext_ublock` — uBlock Origin — [https://filters.adtidy.org/extension/ublock/filters/2.txt](https://filters.adtidy.org/extension/ublock/filters/2.txt)

The `corelibs` alias stands for `windows,mac,cli,android`, i.e. all [CoreLibs][]-based apps. It can be used in both `PLATFORM` and `NOT_PLATFORM`:

```adblock
! the same as !+ PLATFORM(windows,mac,cli,android)
!+ PLATFORM(corelibs)
||example.org^
```

**Примеры**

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

## Отладка правил фильтрации

It may be possible to create simple filtering rules "in your head" but for anything even slightly more complicated you will need additional tools to debug and iterate them. There are tools to assist you with that. You can use DevTools in Chrome and its analogs in other browsers but most AdGuard products provide another one — Filtering log.

### Журнал фильтрации

Filtering log is an advanced tool that will be helpful mostly to filter developers. It lists all web requests that pass through AdGuard, gives you exhaustive information on each of them, offers multiple sorting options, and has other useful features.

Depending on which AdGuard product you are using, Filtering log can be located in different places.

- В **AdGuard для Windows** вы найдёте его во вкладке настроек *Блокировка рекламы* или через меню трея
- В **AdGuard для Mac** он располагается в разделе *Настройки → Дополнительно → Журнал фильтрации*
- В **AdGuard для Android** его можно найти в разделе *Статистика → Недавняя активность*. *Доступ к недавней активности* также можно получить из *Помощника*
- В **Браузерном расширении AdGuard** он находится во вкладке настроек *Дополнительно*, а также доступен по клику правой кнопкой мыши по иконке расширения. Только веб-браузеры на основе Chromium и Firefox отображают применённые **правила скрытия элементов** (включая CSS, ExtCSS) и **JS-правила и скриптлеты** в своих Журналах фильтрации

:::note

In **AdGuard for iOS** and **AdGuard Mini for Mac**, Filtering log does not exist because of the way content blockers are implemented in Safari. AdGuard does not see the web requests and therefore cannot display them.

:::

### Режим отладки селекторов {#selectors-debug-mode}

Sometimes, you might need to check the performance of a given selector or a stylesheet. In order to do it without interacting with JavaScript directly, you can use a special `debug` style property. When `ExtendedCss` meets this property, it enables the debugging mode either for a single selector or for all selectors, depending on the `debug` value.

Open the browser console while on a web page to see the timing statistics for selector(s) that were applied there. Debugging mode displays the following stats as object where each of the debugged selectors are keys, and value is an object with such properties:

**Always printed:**

- `selectorParsed` — текст разобранного селектора, может отличаться от входного
- `timings` — список узлов DOM, соответствующих селектору
    - `appliesCount` — общее количество раз, когда на странице был применён селектор
    - `appliesTimings` — время, которое ушло на применение селектора на странице, для каждого из случаев применения этого селектора (в миллисекундах)
    - `meanTiming` — среднее время, ушедшее на применение селектора на странице
    - `standardDeviation` — стандартное отклонение
    - `timingsSum` — общее время, ушедшее на все применения селектора на текущей странице

**Printed only for remove pseudos:**

- `removed` — флаг, сигнализирующий об удалении элементов

**Printed if elements are not removed:**

- `matchedElements` — список узлов DOM, соответствующих селектору
- `styleApplied` — объявление обработанного стиля правила, связанного с селектором

**Примеры**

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

**Примеры**

```js
const selector = 'div.block:has(.header:matches-css(after, content: Ads))';

// array of HTMLElements matched the `selector` is to be returned
ExtendedCss.query(selector);
```

### Отладка скриптлетов {#debug-scriptlets}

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
- [`prevent-window-open`](https://github.com/AdguardTeam/Scriptlets/blob/master/wiki/about-scriptlets.md#prevent-window-open) с указанным параметром `replacement`
- [`prevent-xhr`](https://github.com/AdguardTeam/Scriptlets/blob/master/wiki/about-scriptlets.md#prevent-xhr)
- [`trusted-replace-fetch-response`](https://github.com/AdguardTeam/Scriptlets/blob/master/wiki/about-trusted-scriptlets.md#trusted-replace-fetch-response)
- [`trusted-replace-xhr-response`](https://github.com/AdguardTeam/Scriptlets/blob/master/wiki/about-trusted-scriptlets.md#trusted-replace-xhr-response)

## Легенда таблиц совместимости {#compatibility-tables-legend}

### Краткие обозначения продуктов {#what-product}

1. `CoreLibs apps` — [AdGuard для Windows](/adguard-for-windows/), [AdGuard для Mac](/adguard-for-mac/features/main) и [AdGuard для Android](/adguard-for-android/features/protection/ad-blocking) и [AdGuard для Linux](/adguard-for-linux)
1. `AdGuard for Chromium` — [AdGuard Browser Extension](/adguard-browser-extension/availability) for Chrome and other Chromium-based browsers such as Microsoft Edge and Opera
1. `AdGuard for Chromium MV3` — MV3 versions of [AdGuard Browser Extension](/adguard-browser-extension/mv3-version) for Chrome, Microsoft Edge, and Opera
1. `AdGuard for Firefox` — [AdGuard Browser Extension](/adguard-browser-extension/availability) for Firefox
1. `AdGuard for iOS` — [AdGuard for iOS](/adguard-for-ios/features/safari-protection) and AdGuard Pro for iOS (for mobile Safari browser)
1. `AdGuard для Safari` — [AdGuard для десктопного браузера Safari](/adguard-mini-for-mac)
1. `AdGuard Content Blocker` — [Блокировщик контента](/adguard-mini-for-android/adguard-mini-for-android.md) для мобильных браузеров Android: Samsung Internet и Яндекс Браузера

### Краткие обозначения совместимости {#what-compatibility}

:::note

- ✅ — полностью поддерживается
- ✅ * — поддерживается, но надёжность может быть разной или могут возникнуть ограничения; ознакомьтесь с описанием модификатора для получения подробной информации
- 🧩 — может быть уже реализован в nightly- или бета-версиях, но пока не поддерживается в релизных версиях
- ⏳ — планируется к реализации, но пока недоступен ни в одном продукте
- ❌ — не поддерживается
- 👎 — устарел; всё ещё поддерживается, но в будущем будет удалён
- 🚫 — удалён и больше не поддерживается

:::

[popup-in-mv3]: https://github.com/AdguardTeam/tsurlfilter/tree/master/packages/dnr-converter/src/examples/README.md#basic_modifiers__$popup

[по заголовку Sec-Fetch-Dest]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Sec-Fetch-Dest

[jsinject-in-mv3]: https://github.com/AdguardTeam/tsurlfilter/tree/master/packages/dnr-converter/src/examples/README.md#exception_rules_modifiers__$jsinject

[jsinject-in-mv3]: https://github.com/AdguardTeam/tsurlfilter/tree/master/packages/dnr-converter/src/examples/README.md#exception_rules_modifiers__$jsinject

[badfilter-in-mv3]: https://github.com/AdguardTeam/tsurlfilter/tree/master/packages/dnr-converter/src/examples/README.md#mv3_specific_limitations__$badfilter

[native-has]: https://developer.mozilla.org/docs/Web/CSS/:has
[safari-16.4]: https://www.webkit.org/blog/13966/webkit-features-in-safari-16-4/
[webkit-250609]: https://bugs.webkit.org/show_bug.cgi?id=250609

[cl-apps]: #what-product "AdGuard для Windows, Mac, Linux и Android"
[ext-chr]: #what-product "Браузерное расширение AdGuard для Chrome и других браузеров на основе Chromium"
[ext-chr]: #what-product "AdGuard Browser Extension for Chrome and other Chromium-based browsers"
[ext-mv3]: #what-product "Браузерное расширение AdGuard MV3 для Chrome"
[ext-mv3]: #what-product "MV3 versions of AdGuard Browser Extension for Chrome, Microsoft Edge, and Opera"
[ext-mv3]: #what-product "MV3 versions of AdGuard Browser Extension for Chrome, Microsoft Edge, and Opera"
[ext-mv3]: #what-product "MV3 versions of AdGuard Browser Extension for Chrome, Microsoft Edge, and Opera"
[ext-ff]: #what-product "Браузерное расширение AdGuard для Firefox"
[ext-ff]: #what-product "AdGuard Browser Extension for Firefox"
[ios-app]: #what-product "AdGuard для iOS и AdGuard Pro для iOS"
[ios-app]: #what-product "AdGuard for iOS and AdGuard Pro for iOS"
[mini-mac]: #what-product "AdGuard Mini for Mac"
[mini-mac]: #what-product "AdGuard Mini for Mac"
[mini-android]: #what-product "AdGuard Mini for Android"
[mini-android]: #what-product "AdGuard Mini for Android"

[gh-filters-downloader]: https://github.com/AdguardTeam/FiltersDownloader
[FiltersRegistry]: https://github.com/AdguardTeam/FiltersRegistry
[c CoreLibs]: https://adguard.com/en/blog/introducing-corelibs.html
[с CoreLibs]: https://adguard.com/en/blog/introducing-corelibs.html
[CoreLibs]: https://adguard.com/en/blog/introducing-corelibs.html
[с TSUrlFilter]: https://github.com/AdguardTeam/tsurlfilter/tree/master/packages/tsurlfilter#tsurlfilter
[TSUrlFilter]: https://github.com/AdguardTeam/tsurlfilter/tree/master/packages/tsurlfilter#tsurlfilter
[в TSUrlFilter]: https://github.com/AdguardTeam/tsurlfilter/tree/master/packages/tsurlfilter#tsurlfilter
[TSWebExtension]: https://github.com/AdguardTeam/tsurlfilter/tree/master/packages/tswebextension#tswebextension
