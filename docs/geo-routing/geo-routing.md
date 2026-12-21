# Маршрутизация по доменам и IP-адресам

```mermaid
---
config:
  flowchart:
    nodeSpacing: 10
    rankSpacing: 32
    padding: 5
---
flowchart TD
    subgraph INPUT[" "]
        Z["Архив zerikc<br/>и google_ai.lst<br/>от itdoginfo"]
        M["MaxMind<br/>GeoLite2<br/>MMDB"]
        H["hxehex<br/>whitelist.txt"]
        V["V2Fly DLC<br/>category-ru<br/>и сервисы"]
        R["RunetFreedom<br/>russia-<br/>domains-list"]
        A["AntiFilter<br/>Реестр РКН"]
        C["AntiFilter<br/>Community"]
        HC["hxehex<br/>cidrwhitelist.txt"]
        IP["IPinfo Lite"]
        MM["MaxMind<br/>GeoLite2<br/>CSV"]
    end

    A --> F["Re:filter<br/>+ OONI и сообщество<br/>domains_all.lst · ipsum.lst"]
    A & F & C --> B["Блокировки РФ<br/>домены и сети"]
    V ---> S["Surge Geosite<br/>RULE-SET"]
    V & R & B --> D["Домены РФ<br/>и блокировки"]
    MM --> LI["Loyalsoldier/geoip<br/>CSV → geoip.dat"]
    B & HC & LI --> RI["RunetFreedom<br/>russia-blocked-geoip<br/>geoip.dat"]
    D --> RS["RunetFreedom<br/>russia-blocked-geosite<br/>geosite.dat"]
    D --> XT["XTLS · GeoSite<br/>geosite.dat → Xray-core<br/>geosite-expand.dat"]
    B & IP ----> XI["XTLS · GeoIP<br/>geoip-lite.dat<br/>→ Xray-core"]
    V ----> LS["Loyalsoldier<br/>v2ray-rules-dat<br/>релиз 3x-ui"]
    LI ---> LG["Loyalsoldier<br/>v2ray-rules-dat<br/>релиз 3x-ui"]
    RS --> RF["RunetFreedom<br/>russia-v2ray-rules-dat<br/>GeoSite · DAT → SRS"]
    RI --> RIP["RunetFreedom<br/>russia-v2ray-rules-dat<br/>GeoIP · DAT → SRS"]
    RIP -->|ru-whitelist| MI["Master-Yoba<br/>SRS → IP-CIDR"]
    RF -->|category-ru| MY["Master-Yoba<br/>SRS → RULE-SET"]
    H ----> MH["Master-Yoba<br/>DOMAIN-SUFFIX"]
    M ----> P["P3TERX<br/>зеркало MMDB"]
    Z ----> ZR["zerikc/router<br/>отбор доменов"]

    subgraph OUT[" "]
        T["google.txt<br/>claude.txt"]
        BAT["zerikc/router<br/>telegram-ip.bat<br/>meta-ip.bat"]
        MOB["geosite-ru-<br/>mobile-<br/>whitelist.list"]
        CAT["geosite-<br/>category-ru.list"]
        CID["geoip-ru-<br/>whitelist.list"]
        SG["/geosite/<br/>category-ru"]
        G["GeoLite2-<br/>Country.mmdb"]
        RU["x-ui.sh<br/>geosite_RU.dat"]
        RUIP["x-ui.sh<br/>geoip_RU.dat"]
        L["geosite.dat"]
        GI["geoip.dat"]
    end
    ZR ----> T
    MH ----> MOB
    MY --> CAT
    MI --> CID
    S -----> SG
    P ----> G
    RF -.-> RU
    RIP -.-> RUIP
    XT -.-> L
    XI -.-> GI
    LS ----> L
    LG ---> GI

    BAT & T --> K["KeeneticOS"]
    MOB -.-> SR["Shadowrocket"]
    CAT --> SR
    SG -.-> SR
    G --> SR
    RU -.-> UI["Xray в 3x-ui"]
    RUIP -.-> UI
    L & GI --> UI
    CID -.-> SR

    classDef source fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef build fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef file fill:#f3e8ff,stroke:#9333ea,color:#581c87
    classDef client fill:#fef3c7,stroke:#d97706,color:#78350f
    class Z,M,H,V,R,A,C,HC,IP,MM source
    class F,B,D,LI,RI,RS,XT,XI,LS,LG,RF,RIP,MI,MY,MH,S,P,ZR build
    class T,BAT,MOB,CAT,CID,SG,G,RU,RUIP,L,GI file
    class UI,SR,K client
    style INPUT fill:none,stroke:none
    style OUT fill:none,stroke:none
```

**Цепочка поставки.** Ни один файл не появляется сам: первоисточник → сборка или зеркало →
готовый файл → клиент. Ошибку в данных ищите в первоисточнике или сборке.

Например, `category-ru` для Shadowrocket проходит путь V2Fly DLC → RunetFreedom →
Master-Yoba → Shadowrocket. В [category-ru] V2Fly есть `include:tld-ru`, `include:yandex`
и отдельные домены, например `ru.com`. RunetFreedom собирает `geosite.dat` и преобразует
категорию в `geosite-category-ru.srs`. Master-Yoba выпускает [готовый список]
`geosite-category-ru.list`. В обоих основных профилях проекта для него задано `DIRECT`.
По порядку правил для `ru.com` первым подходит этот список, для `yandex.ru` —
`DOMAIN-SUFFIX,ru,DIRECT`.

Если в [списке зон][tld-ru] появилась новая зона, проверьте её в `category-ru` у каждого
сборщика. Изменение может попасть и в `located-in-ru` у XTLS. Состав `geoip.dat`
и мобильного списка `geosite-ru-mobile-whitelist.list` от этой категории не зависит.

Этот документ объясняет, откуда берутся списки доменов и IP-адресов для правил
маршрутизации и что выбрать для Shadowrocket, KeeneticOS и Xray в 3x-ui.
На узком экране увеличьте обзорную схему или посмотрите схемы по клиентам в разделе 1.
Если вы настраиваете это впервые, прочитайте раздел «Onboarding»,
затем откройте раздел про свой клиент или готовый выбор в разделе 6.

> Проверено 21.12.2026. Поставщики обновляют списки самостоятельно, поэтому на устройстве
> проверяйте URL обновления, имя файла и версию. Для проверки базы DAT сравните её SHA-256
> с контрольной суммой из того же выпуска поставщика.

## Onboarding

**Как работают правила.** Клиент проверяет домен или IP-адрес назначения по спискам
и выбирает действие: пустить напрямую (`DIRECT`), через прокси (`PROXY`) или заблокировать (`REJECT`).
В Shadowrocket срабатывает первое совпавшее правило. Списки бывают двух видов:
домены (GeoSite) и IP-сети (GeoIP). В Xray они лежат в `geosite.dat` и `geoip.dat`;
у других клиентов форматы отличаются.

**Что выбрать:**

| Клиент       | Домены                                                                            | IP-адреса                                                                   |
| ------------ | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| KeeneticOS   | Готовые TXT из [каталога zerikc/router][Каталог zerikc/router]                    | Готовые BAT оттуда же — для отдельных сервисов, например Telegram и Meta    |
| Shadowrocket | RULE-SET от [Master-Yoba], например `category-ru`                                 | [GeoLite2 Country через P3TERX][P3TERX]                                     |
| Xray в 3x-ui | Базы [Loyalsoldier DAT] из релиза панели или [XTLS/Xray-rules-dat]                | То же; для РФ можно добавить отдельные DAT [RunetFreedom]                   |

**Форматы файлов:**

| Обозначение                | Что это                                                           | Где встречается              |
| -------------------------- | ----------------------------------------------------------------- | ---------------------------- |
| `geosite.dat` / GeoSite    | Домены, разбитые по категориям                                    | Xray и 3x-ui                 |
| `geoip.dat` / GeoIP        | IP-сети, разбитые по категориям                                   | Xray и 3x-ui                 |
| SRS                        | Бинарные правила для sing-box; из них Master-Yoba собирает RULE-SET | RunetFreedom и Master-Yoba   |
| RULE-SET                   | Текстовые правила Shadowrocket                                    | Master-Yoba, Surge Geosite   |
| MMDB                       | База GeoLite2 для определения страны или ASN по IP-адресу         | Shadowrocket                 |
| TXT / BAT                  | Списки доменов и IP-сетей для ручного импорта                     | KeeneticOS                   |

## 1. Общая схема зависимостей

На схеме в начале документа синие блоки показывают источники, зелёные — обработку данных,
фиолетовые — готовые файлы, жёлтые — клиентов. Сплошные стрелки показывают основные пути,
пунктир — дополнительные варианты. Для Shadowrocket и KeeneticOS основной путь соответствует
рекомендациям этого документа, для 3x-ui — поставке из релиза панели.

В одном DAT хранятся разные категории. Подпись на стрелке от RunetFreedom к Master-Yoba
показывает, какая из них попадает в конкретный RULE-SET. При изменении `whitelist.txt`
у hxehex достаточно проверить `geosite-ru-mobile-whitelist.list`. Этот путь не проходит через DAT.

Для Keenetic готовые TXT и BAT публикует `zerikc/router`. Для BAT это последнее
подтверждённое звено. Источники TXT перечислены в каталоге.

**По клиентам.** Ниже — только то, что нужно выбрать для конкретного клиента:
поставщик → формат данных → клиент.
Для Shadowrocket показаны список доменов и база геолокации IP, для Keenetic — ручной импорт,
для 3x-ui — базы из релиза панели и варианты их замены или дополнения.
Первоисточники перечислены в таблице раздела 2.

```mermaid
---
config:
  flowchart:
    nodeSpacing: 12
    rankSpacing: 32
    padding: 6
---
flowchart TD
    subgraph SRG["Shadowrocket"]
        direction TB
        MY["Master-Yoba"] --> CAT["category-ru<br/>RULE-SET"] --> SR["Shadowrocket"]
        P["P3TERX"] --> MM["MaxMind<br/>GeoLite2 Country<br/>MMDB"] --> SR
    end

    subgraph KG["KeeneticOS"]
        direction TB
        Z["zerikc/router"] --> TXT["TXT<br/>Домены"] --> K["KeeneticOS"]
        Z --> BAT["BAT<br/>Подсети IPv4"] --> K
    end

    subgraph XG["Xray в 3x-ui"]
        direction TB
        L["Loyalsoldier<br/>релиз 3x-ui"] --> DAT["geoip.dat<br/>geosite.dat"] --> X["Xray в 3x-ui"]
        T["XTLS<br/>замена"] -.-> DAT
        R["RunetFreedom<br/>RU"] -.-> RU["geoip_RU.dat<br/>geosite_RU.dat"] -.-> X
    end

    SRG ~~~ KG ~~~ XG

    classDef provider fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef data fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef client fill:#fef3c7,stroke:#d97706,color:#78350f
    class MY,P,Z,L,T,R provider
    class CAT,MM,TXT,BAT,DAT,RU data
    class SR,K,X client
```

## 2. Источники данных

### Кто кому поставляет данные

| Источник              | Что поставляет                                                       | Кто использует                                  |
| --------------------- | -------------------------------------------------------------------- | ----------------------------------------------- |
| [V2Fly DLC]           | Домены сервисов и [category-ru]                                      | XTLS, RunetFreedom, Loyalsoldier, Surge Geosite |
| [russia-domains-list] | Список `ru-available-only-inside`                                    | XTLS и RunetFreedom                             |
| [IPinfo Lite]         | География IP-адресов                                                 | XTLS                                            |
| [MaxMind]             | GeoLite2 Country (страны) и ASN (номера автономных систем)           | P3TERX и [Loyalsoldier/geoip]                   |
| [Loyalsoldier/geoip]  | Конфигурация GeoIP на основе GeoLite2 с изменениями                  | [Loyalsoldier DAT] и [GeoIP RunetFreedom]       |
| [RunetFreedom]        | Базы DAT и правила sing-box в формате SRS                            | 3x-ui (отдельные DAT) и [Master-Yoba] (SRS)     |
| [hxehex]              | Мобильные списки доступных доменов и подсетей РФ                     | Master-Yoba (домены) и RunetFreedom (подсети)   |
| [Netify]              | Сведения о доменах сервисов                                          | Ручная проверка покрытия                        |

[V2Fly DLC]:            https://github.com/v2fly/domain-list-community
[category-ru]:          https://github.com/v2fly/domain-list-community/blob/master/data/category-ru
[tld-ru]:               https://github.com/v2fly/domain-list-community/blob/master/data/tld-ru
[russia-domains-list]:  https://github.com/runetfreedom/russia-domains-list/blob/main/ru-available-only-inside
[IPinfo Lite]:          https://ipinfo.io/developers/ipinfo-lite-database
[MaxMind]:              https://www.maxmind.com/
[Loyalsoldier/geoip]:   https://github.com/Loyalsoldier/geoip/blob/master/config.json
[Loyalsoldier DAT]:     https://github.com/Loyalsoldier/v2ray-rules-dat/blob/master/.github/workflows/run.yml
[GeoIP RunetFreedom]:   https://github.com/runetfreedom/russia-blocked-geoip/blob/main/config.json
[hxehex]:               https://github.com/hxehex/russia-mobile-internet-whitelist
[Netify]:               https://www.netify.ai/

[Loyalsoldier/geoip] читает CSV GeoLite2 Country, заменяет набор `cn` и собирает `geoip.dat`.
[Loyalsoldier DAT] копирует этот файл без пересборки, а `geosite.dat` собирает из данных
V2Fly с дополнениями. [GeoIP RunetFreedom] использует тот же `geoip.dat` как основу
и добавляет свои категории. В [GeoIP XTLS] источник сетей РФ для `in-ru` — IPinfo Lite.

[GeoIP XTLS]: https://github.com/XTLS/Xray-rules-dat/blob/geoip/README_ru-RU.md

### Откуда берутся списки блокировок РФ

[AntiFilter] публикует данные реестра РКН и IP-адреса, полученные при разрешении доменов.
[Re:filter] [фильтрует домены AntiFilter], [проверяет доступность и содержимое страниц]
и сохраняет домены в `domains.lst`, а результаты DNS — в `ip.lst`.
Затем [объединяет результат] фильтрации доменов со списком своего сообщества
и [измерениями OONI] из РФ.
[AntiFilter Community] собирает предложения участников отдельно.

```mermaid
---
config:
  flowchart:
    nodeSpacing: 12
    rankSpacing: 32
    padding: 6
---
flowchart TD
    R["Реестр РКН"] --> A["AntiFilter<br/>domains.lst"]
    A --> F["Re:filter<br/>Фильтрация<br/>и проверки"]
    F --> B["domains.lst"]
    O["OONI<br/>из РФ"] --> P["ooni_domains.lst"]
    C["Сообщество<br/>Re:filter"] --> L["community.lst"]
    B & P & L --> D["domain_sum.py<br/>Объединение<br/>и удаление дублей"]
    D --> S["domains_all.lst"]
    S --> X["XTLS<br/>blocked-in-ru"]
    L --> X
    S --> G["RunetFreedom<br/>ru-blocked"]
    AC["AntiFilter<br/>Community<br/>domains.lst"] --> X & G

    classDef source fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#172554
    classDef data fill:#dcfce7,stroke:#16a34a,color:#14532d
    class R,O,C,AC source
    class A,F,B,P,L,D,S,X,G data
```

Что важно учитывать:

- Совпадение домена в AntiFilter и Re:filter может объясняться общим источником.
- В `domains_all.lst` уже входит `community.lst` проекта Re:filter.
- В `domains_all.lst` встречаются сервисы, которые сами ограничивают доступ с российских IP.
- [Аномалия OONI] сама по себе не доказывает блокировку у конкретного оператора.

[AntiFilter]:                  https://antifilter.download/
[AntiFilter Community]:        https://community.antifilter.download/
[Re:filter]:                   https://github.com/1andrevich/Re-filter-lists
[фильтрует домены AntiFilter]: https://github.com/1andrevich/Re-filter-lists/blob/main/src/step1-download-and-word-filter.py
[проверяет доступность и содержимое страниц]: https://github.com/1andrevich/Re-filter-lists/blob/main/.github/workflows/main.yml
[объединяет результат]:        https://github.com/1andrevich/Re-filter-lists/blob/main/src/step%205%20ooni%20list/domain_sum.py
[измерениями OONI]:            https://github.com/1andrevich/Re-filter-lists/blob/main/src/step%205%20ooni%20list/ooni_list.py
[Аномалия OONI]:               https://ooni.org/nettest/web-connectivity/

### Какие категории РФ попадают в базы

У RunetFreedom категории `geosite:ru-blocked` и `geoip:ru-blocked` используют разные источники.
XTLS и RunetFreedom собирают близкие по смыслу категории из разных источников;
названия категорий различаются, поэтому ниже — таблица соответствий.

| Тип     | Что внутри                                      | XTLS                    | RunetFreedom               |
| ------- | ----------------------------------------------- | ----------------------- | -------------------------- |
| GeoSite | Домены российских сервисов и зон V2Fly          | `category-ru`           | `category-ru`              |
| GeoSite | Домены, доступные только с российского IP       | `available-only-in-ru`  | `ru-available-only-inside` |
| GeoSite | Объединение двух предыдущих категорий           | `located-in-ru`         | —                          |
| GeoSite | AntiFilter Community и Re:filter, домены        | `blocked-in-ru`         | `ru-blocked`               |
| GeoSite | Те же домены плюс полный список AntiFilter      | `blocked-in-ru-expand`  | `ru-blocked-all`           |
| GeoIP   | Сети РФ по геолокации                           | `in-ru` (IPinfo Lite)   | `ru` (через Loyalsoldier)  |
| GeoIP   | IP и подсети AntiFilter, дополнительные сети    | `blacklist-ru`          | `ru-blocked`               |
| GeoIP   | IP и подсети AntiFilter Community               | `blacklist-ru`          | `ru-blocked-community`     |
| GeoIP   | Подсети Re:filter из `ipsum.lst`                | `blacklist-ru`          | `re-filter`                |
| GeoIP   | Мобильные подсети hxehex из `cidrwhitelist.txt` | —                       | `ru-whitelist`             |

- **Российские домены.** [category-ru] включает доменные зоны и списки сервисов V2Fly.
  В [russia-domains-list] к категории V2Fly `category-gov-ru` добавлены отдельные домены,
  в том числе `rzd.ru` и `yandex.ru`; для Яндекса автор указывает частые CAPTCHA.
  XTLS сохраняет список как `available-only-in-ru`, RunetFreedom — как `ru-available-only-inside`.
  Оба сборщика оставляют `category-ru` отдельной категорией.
  Принадлежность домена к списку не гарантирует, что он недоступен из-за рубежа.
- **Блокировки доменов.** [Сборка XTLS] загружает и `domains_all.lst`, и `community.lst`
  проекта Re:filter. [Сборка RunetFreedom] использует только `domains_all.lst`.
  В XTLS расширенная категория `blocked-in-ru-expand` лежит в [расширенной базе] `geosite-expand.dat`.
- **GeoIP.** [XTLS] объединяет `ipresolve.lst` и `subnet.lst` от AntiFilter,
  `community.lst` от AntiFilter Community и `ipsum.lst` от Re:filter, добавляя префиксы Telegram.
  [GeoIP RunetFreedom] хранит списки раздельно и добавляет префиксы Telegram в обе категории AntiFilter.
  [Re:filter собирает IP] из [результатов DNS и списков сообщества], добавляет
  [сети отдельных сервисов] и записывает итог в `ipsum.lst`.
  Один IP может обслуживать несколько доменов.
- **Мобильные сети.** [Сборка Master-Yoba] преобразует `whitelist.txt` от hxehex
  в [geosite-ru-mobile-whitelist.list] с правилами `DOMAIN-SUFFIX`.
  Подсети из `cidrwhitelist.txt` попадают в `geoip.dat` RunetFreedom как `ru-whitelist`,
  затем через [geoip-ru-whitelist.srs] — в [geoip-ru-whitelist.list] с правилами `IP-CIDR`.
  Ни один из этих двух списков не подключён в основных профилях проекта.
  Доступность зависит от оператора и региона.

[Сборка XTLS]:           https://github.com/XTLS/Xray-rules-dat/blob/geosite/scripts/bash/download-list-ru.sh
[Сборка RunetFreedom]:   https://github.com/runetfreedom/russia-blocked-geosite/blob/main/.github/workflows/build.yml
[расширенной базе]:      https://github.com/XTLS/Xray-rules-dat/blob/geosite/README_ru-RU.md
[XTLS]:                  https://github.com/XTLS/Xray-rules-dat/blob/geoip/config-geoip-in.json
[Re:filter собирает IP]: https://github.com/1andrevich/Re-filter-lists/blob/main/.github/workflows/build.yml

[результатов DNS и списков сообщества]: https://github.com/1andrevich/Re-filter-lists/blob/main/src/step%205%20ooni%20list/ip_4files_sum.py
[сети отдельных сервисов]: https://github.com/1andrevich/Re-filter-lists/blob/main/src/step%206%20temp%20-%20summarization%20and%20ASN%20CIDRs.py
[geosite-ru-mobile-whitelist.list]: https://github.com/Master-Yoba/shadowrocket-rules/blob/release/rules-geosite/geosite-ru-mobile-whitelist.list
[geoip-ru-whitelist.srs]: https://github.com/runetfreedom/russia-v2ray-rules-dat/blob/release/sing-box/rule-set-geoip/geoip-ru-whitelist.srs
[geoip-ru-whitelist.list]: https://github.com/Master-Yoba/shadowrocket-rules/blob/release/rules-geoip/geoip-ru-whitelist.list

## 3. Готовые решения

### Keenetic без Entware

Для KeeneticOS основной вариант — готовые списки и штатный веб-интерфейс.
Собственные скрипты, Entware и отдельный сервер не нужны, но обновлять списки придётся вручную.

| Задача                                             | Готовое решение                   | Как применить                                                                                                      |
| -------------------------------------------------- | --------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Подключить отдельный сервис                        | [Каталог zerikc/router]           | Скопировать содержимое TXT для нужного сервиса                                                                     |
| Направить подключения по IP, например для Telegram | [Готовые BAT для Telegram и Meta] | Импортировать BAT через «Маршрутизация» → «Загрузить из файла» и выбрать интерфейс. Не запускать BAT на компьютере |

[Каталог zerikc/router]:           https://github.com/zerikc/router/blob/main/lists/README.md
[Готовые BAT для Telegram и Meta]: https://github.com/zerikc/router

В [каталоге zerikc/router][Каталог zerikc/router] у каждого TXT указан источник.
Пометка `legacy` означает, что записи перенесены из старых списков без повторной проверки.
Автор сверил [telegram-ip.bat] с [сетями Telegram], а [meta-ip.bat] — с объединёнными
[анонсами AS32934 в RIPEstat] за 24 ноября — 8 декабря 2026 года.
Исходные файлы BAT при этой проверке не менялись.
При повторной сверке 21.12.2026 покрытие IPv4 в обоих BAT совпало с данными Telegram
и RIPEstat (анонсы за 7–21 декабря) после объединения смежных подсетей.
Оба BAT содержат только IPv4; для IPv6 нужны отдельные маршруты.

[telegram-ip.bat]:             https://github.com/zerikc/router/blob/main/telegram-ip.bat
[meta-ip.bat]:                 https://github.com/zerikc/router/blob/main/meta-ip.bat
[сетями Telegram]:             https://core.telegram.org/resources/cidr.txt
[анонсами AS32934 в RIPEstat]: https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS32934

**Настройка и проверка [маршрутов DNS]**

1. Откройте «Маршрутизация» → «Маршруты DNS». Создайте список и вставьте домены
   по одному в строке, без `*.`, затем сохраните. Поддомены учитываются автоматически.
2. Создайте правило для списка и включите его, выбрав подключённый интерфейс.
   Если при отключении туннеля трафик должен блокироваться, включите «Эксклюзивный маршрут».
3. Проверьте, что правило действует в политике доступа тестового клиента,
   а клиент использует роутер как DNS-сервер. Собственный DoH или DoT в браузере или ОС
   может обойти правило.
4. Временно добавьте в список домен сервиса проверки IP и очистите DNS-кеш клиента.
   Убедитесь, что сервис показывает адрес нужного подключения, а второй сервис вне списка —
   адрес обычного подключения. Удалите тестовую запись и проверьте целевой сервис.

Скопированные списки не обновляются автоматически. При обновлении замените содержимое
списка целиком и повторите проверку. Для статических маршрутов отдельно проверьте,
какие старые сети больше не нужны.

[маршрутов DNS]: https://support.keenetic.com/hero/kn-1013/en/51150-dns-based-routes.html

### Автоматизация и базы GeoSite/GeoIP для Keenetic

| Сценарий                                           | Решение                 | Требования и ограничения                                                                                                                                                                         |
| -------------------------------------------------- | ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Загружать готовые TXT и BAT по расписанию          | [gokeenapi]             | Бинарный файл или Docker на отдельном хосте, YAML и встроенный планировщик. До включения расписания проверьте повторный импорт и удаление устаревших записей на тестовой группе                     |
| Получать категории V2Fly напрямую в «Маршруты DNS» | [keenetic-geosite-sync] | Entware и Node.js. Раскрывает `include:`, пропускает `keyword:` и `regexp:`, делит большие списки. Сначала проверьте выбранные группы с `dryRun`                                               |
| Использовать базы Xray для доменов и сетей стран   | [HydraRoute Neo]        | Entware и Xtables-addons. Укажите файлы `geosite.dat` и `geoip.dat`. Правила `Full` также охватывают поддомены                                                                                    |

[gokeenapi]:             https://github.com/Noksa/gokeenapi
[keenetic-geosite-sync]: https://github.com/yangirov/keenetic-geosite-sync
[HydraRoute Neo]:        https://github.com/Ground-Zerro/HydraRoute/blob/main/Neo/README.md

Для статических маршрутов отдельного сервиса достаточно его IP-сетей.
Категории GeoIP по странам нужны, только если маршрут выбирается по географии адреса.

### Shadowrocket и 3x-ui

| Проект                | Назначение                                              |
| --------------------- | ------------------------------------------------------- |
| [Master-Yoba]         | Преобразование SRS RunetFreedom в RULE-SET Shadowrocket |
| [Surge Geosite]       | Альтернативные RULE-SET для проверки в Shadowrocket     |
| [XTLS/Xray-rules-dat] | Базы Xray с региональными категориями РФ                |
| [RunetFreedom]        | Базы DAT для 3x-ui и файлы SRS для [Master-Yoba]        |
| [P3TERX/GeoLite.mmdb] | Зеркало баз MaxMind GeoLite2 для Shadowrocket           |

[Surge Geosite]:       https://github.com/xxxbrian/Surge-Geosite
[Master-Yoba]:         https://github.com/Master-Yoba/shadowrocket-rules
[XTLS/Xray-rules-dat]: https://github.com/XTLS/Xray-rules-dat
[RunetFreedom]:        https://github.com/runetfreedom/russia-v2ray-rules-dat
[P3TERX/GeoLite.mmdb]: https://github.com/P3TERX/GeoLite.mmdb

**Откуда берутся доменные правила Shadowrocket**

1. [Сборка RunetFreedom] в `russia-blocked-geosite` объединяет данные [V2Fly DLC],
   `russia-domains-list` и списки блокировок в `geosite.dat`. Для IP-сетей
   `russia-blocked-geoip` выпускает отдельный `geoip.dat`.
2. В `russia-v2ray-rules-dat` [преобразование DAT в SRS] выполняет `geodat2srs`.
   Сборка публикует обе исходные базы и SRS по категориям, например [geosite-category-ru.srs].
3. [Сборка Master-Yoba] берёт SRS из ветки `release`. [Конвертер Master-Yoba]
   декомпилирует их в JSON через sing-box и записывает RULE-SET. Например, `domain`
   становится `DOMAIN`, а `domain_suffix` — `DOMAIN-SUFFIX`.
   Категории блокировок и мобильные списки приходят отдельными файлами.

[Surge Geosite] преобразует категории [V2Fly DLC] в RULE-SET без RunetFreedom и Master-Yoba.
[Сборка Surge Geosite] раскрывает включения в исходниках выпуска V2Fly.
Для `category-ru` доступен [RULE-SET Surge Geosite].
В режиме `balanced` (по умолчанию) часть регулярных выражений упрощается, а часть пропускается.

[преобразование DAT в SRS]:  https://github.com/runetfreedom/russia-v2ray-rules-dat/blob/main/.github/workflows/build.yml
[geosite-category-ru.srs]:   https://github.com/runetfreedom/russia-v2ray-rules-dat/blob/release/sing-box/rule-set-geosite/geosite-category-ru.srs
[сборка Master-Yoba]:        https://github.com/Master-Yoba/shadowrocket-rules/blob/main/.github/workflows/build.yml
[Конвертер Master-Yoba]:     https://github.com/Master-Yoba/shadowrocket-rules/blob/main/parse.py
[готовый список]:            https://github.com/Master-Yoba/shadowrocket-rules/blob/release/rules-geosite/geosite-category-ru.list
[Сборка Surge Geosite]:      https://github.com/xxxbrian/Surge-Geosite/blob/next/docs/architecture.md
[RULE-SET Surge Geosite]:    https://surge.bojin.co/geosite/category-ru

**Какие базы читает Xray**

| Поставка                  | Файлы в каталоге ресурсов Xray   | Откуда берутся данные                               |
| ------------------------- | -------------------------------- | --------------------------------------------------- |
| [Xray-core]               | `geoip.dat`, `geosite.dat`       | XTLS GeoIP Lite и GeoSite Standard                  |
| [Сборка релиза 3x-ui]     | `geoip.dat`, `geosite.dat`       | [Loyalsoldier DAT] заменяет обе базы из архива Xray |
| [Обновление RU в x-ui.sh] | `geoip_RU.dat`, `geosite_RU.dat` | [RunetFreedom], отдельно от основных баз            |

[Xray-core] сохраняет `geoip-lite.dat` под именем `geoip.dat`.
При обновлении RU `x-ui.sh` скачивает `geosite.dat` и `geoip.dat` и добавляет `_RU` к именам
локальных файлов. Основные базы при этом остаются на месте.

Если вы используете категории XTLS в 3x-ui, проверьте, что загружены именно базы
[XTLS/Xray-rules-dat]. Обновление основных файлов через `x-ui.sh` снова загрузит Loyalsoldier.
В XTLS GeoIP Lite `geoip:ru` — псевдоним `geoip:in-ru`. Для географии всех стран нужна версия Full.

Для отдельного файла RunetFreedom используйте [синтаксис Xray]:
`ext:geosite_RU.dat:ru-blocked` для доменов или `ext:geoip_RU.dat:ru-blocked` для IP.
Обычное правило `geosite:ru-blocked` ищет категорию только в основном `geosite.dat`.

[Xray-core]:               https://github.com/XTLS/Xray-core/blob/main/.github/workflows/scheduled-assets-update.yml
[Сборка релиза 3x-ui]:     https://github.com/MHSanaei/3x-ui/blob/main/.github/workflows/release.yml
[Обновление RU в x-ui.sh]: https://github.com/MHSanaei/3x-ui/blob/main/x-ui.sh
[синтаксис Xray]:          https://xtls.github.io/en/config/routing.html

**Проверка выпусков DAT на 21.12.2026**

Сверены `geosite.dat` и `geoip.dat` из выпусков [Loyalsoldier 202612202206] и
[RunetFreedom 202612211102], а также `geosite.dat`, `geosite-expand.dat` и `geoip-lite.dat`
из [XTLS 20261219210220]. Контрольные суммы SHA-256 всех семи файлов совпали
с опубликованными в выпусках.

Во всех трёх основных `geosite.dat` есть `category-ru`, `google-deepmind` и `anthropic`.
В `geosite.dat` Loyalsoldier нет `ru-blocked` и `blocked-in-ru`.
В базах RunetFreedom и XTLS подтверждены категории из таблицы раздела 2.
У XTLS `blocked-in-ru-expand` есть только в `geosite-expand.dat`.

[Loyalsoldier 202612202206]: https://github.com/Loyalsoldier/v2ray-rules-dat/releases/tag/202612202206
[RunetFreedom 202612211102]: https://github.com/runetfreedom/russia-v2ray-rules-dat/releases/tag/202612211102
[XTLS 20261219210220]:       https://github.com/XTLS/Xray-rules-dat/releases/tag/20261219210220

**Настройка GeoLite2 в Shadowrocket**

Откройте «Настройки» → «База данных GeoLite2», укажите URL для нужных полей,
обновите базы и включите автоматическое обновление.

| Поле    | URL                                                                         | Когда нужно                                      |
| ------- | --------------------------------------------------------------------------- | ------------------------------------------------ |
| Country | `https://github.com/P3TERX/GeoLite.mmdb/raw/download/GeoLite2-Country.mmdb` | Для правил по стране, например `GEOIP,RU,DIRECT` |
| ASN     | `https://github.com/P3TERX/GeoLite.mmdb/raw/download/GeoLite2-ASN.mmdb`     | Только для правил по номеру автономной системы   |

**Почему P3TERX для `GEOIP,RU,DIRECT`?**

[P3TERX] публикует исходную базу MaxMind без изменений. В `Country-without-asn.mmdb`
от [Loyalsoldier] добавлены дополнительные данные по сетям Китая.

При проверке 20.12.2026 обе базы по-разному классифицировали `145.14.88.0/24`
и `182.112.224.0/23`: P3TERX относит их к RU, Loyalsoldier — к CN.
Выбор P3TERX сохраняет классификацию MaxMind. Более высокая точность геолокации по РФ не подтверждена.

Для `GEOIP,RU,DIRECT` достаточно поля Country. В Shadowrocket применяется первое совпавшее правило,
поэтому правила сервисов, которые должны всегда идти через прокси, разместите выше `GEOIP,RU,DIRECT`.
MaxMind и IPinfo Lite могут относить один и тот же IP-адрес к разным странам,
поэтому маршруты в Shadowrocket и Xray могут различаться.

[P3TERX]:       https://github.com/P3TERX/GeoLite.mmdb/blob/main/.github/workflows/GeoLite.yml
[Loyalsoldier]: https://github.com/Loyalsoldier/geoip

## 4. Пример: Google DeepMind и Claude

На примере двух сервисов видно, как категории V2Fly доходят до Shadowrocket и Xray.
Для KeeneticOS показаны отдельные источники TXT.

```mermaid
---
config:
  flowchart:
    nodeSpacing: 12
    rankSpacing: 32
    padding: 6
---
flowchart TD
    subgraph DLC["Категории сервисов"]
        direction TB
        V["V2Fly DLC<br/>google-deepmind<br/>anthropic"]
        V --> R["RunetFreedom<br/>DAT и SRS"] --> M["Master-Yoba<br/>RULE-SET"] --> SR["Shadowrocket"]
        V --> S["Surge Geosite<br/>RULE-SET"] -.-> SR
        V --> L["Loyalsoldier<br/>релиз 3x-ui"] --> D["geosite.dat"] --> UI["Xray в 3x-ui"]
        V --> X["XTLS<br/>замена"] -.-> D
        R -.-> RU["geosite_RU.dat"] -.-> UI
    end

    subgraph TXT["zerikc/router"]
        direction TB
        A["Архив 01-ai.txt"] --> C["claude.txt"]
        A --> G["google.txt"]
        I["itdoginfo<br/>google_ai.lst"] --> G
        C & G --> KE["KeeneticOS<br/>Маршруты DNS"]
    end
    DLC ~~~ TXT

    classDef provider fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef data fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef client fill:#fef3c7,stroke:#d97706,color:#78350f
    class V,A,I provider
    class R,M,S,L,D,X,RU,C,G data
    class SR,UI,KE client
```

| Платформа       | Google DeepMind            | Claude                   |
| --------------- | -------------------------- | ------------------------ |
| Категории V2Fly | [V2Fly][v2fly-deepmind]    | [V2Fly][v2fly-claude]    |
| Master-Yoba     | [RULE-SET][my-deepmind]    | [RULE-SET][my-claude]    |
| Surge Geosite   | [RULE-SET][surge-deepmind] | [RULE-SET][surge-claude] |
| Keenetic        | [google.txt]               | [claude.txt]             |
| 3x-ui           | `geosite:google-deepmind`  | `geosite:anthropic`      |

В отдельной базе RunetFreedom те же категории доступны через
`ext:geosite_RU.dat:google-deepmind` и `ext:geosite_RU.dat:anthropic`.

[v2fly-deepmind]: https://github.com/v2fly/domain-list-community/blob/master/data/google-deepmind
[v2fly-claude]:   https://github.com/v2fly/domain-list-community/blob/master/data/anthropic
[my-deepmind]:    https://raw.githubusercontent.com/Master-Yoba/shadowrocket-rules/release/rules-geosite/geosite-google-deepmind.list
[my-claude]:      https://raw.githubusercontent.com/Master-Yoba/shadowrocket-rules/release/rules-geosite/geosite-anthropic.list
[surge-deepmind]: https://surge.bojin.co/geosite/google-deepmind
[surge-claude]:   https://surge.bojin.co/geosite/anthropic
[google.txt]:     https://github.com/zerikc/router/blob/main/lists/ai/google.txt
[claude.txt]:     https://github.com/zerikc/router/blob/main/lists/ai/claude.txt

Для Shadowrocket показаны два варианта: сборка Master-Yoba через RunetFreedom и альтернативный
Surge Geosite. Совместимость правил Surge Geosite с клиентом нужно проверить на устройстве.
Списки zerikc отличаются от категорий V2Fly: для `google.txt` в каталоге указаны `legacy`
и [google_ai.lst] от itdoginfo, для `claude.txt` — только `legacy`.
Все четыре домена из `claude.txt` и 25 из 27 доменов `google.txt` есть в [архивном 01-ai.txt].
Ещё два домена, `geller-pa.googleapis.com` и `speechs3proto2-pa.googleapis.com`, есть в
`google_ai.lst`. Первоисточник записей `legacy` неизвестен.

При сверке в `google.txt` не было `gemini.gstatic.com`, а в `claude.txt` — `claude.app`.
Если эти домены нужны, проверьте актуальные файлы и при необходимости добавьте отдельный список
с тем же маршрутом.

[архивном 01-ai.txt]: https://github.com/zerikc/router/blob/4ca29f6d095a2a2e206dce6a60c5bc94a0ddc6da/01-ai.txt
[google_ai.lst]: https://github.com/itdoginfo/allow-domains/blob/e89e5a8957989faefadd37df303f44b669716d52/Services/google_ai.lst

Исходные файлы V2Fly нельзя вставлять в Keenetic как готовый TXT: в них есть комментарии,
атрибуты и правила вида `full:ai.google.dev`. Если удалить `full:`, Keenetic включит и поддомены.
Для примеров 3x-ui проверьте, что обе категории есть в установленном `geosite.dat`.

## 5. Дополнительные проекты

| Проект                                                          | Зачем                                                                 |
| --------------------------------------------------------------- | --------------------------------------------------------------------- |
| [Blackmatrix7](https://github.com/blackmatrix7/ios_rule_script) | Независимые списки правил для разных клиентов — можно сверить состав  |
| [itdoginfo/allow-domains]                                       | Сверка списков для доступа из РФ и из-за рубежа                       |
| [MetaCubeX](https://github.com/MetaCubeX/meta-rules-dat)        | Правила и базы для Clash, Mihomo и других клиентов                    |
| [Маршрутизатор]                                                 | Визуальный просмотр категорий geosite                                 |

У [itdoginfo/allow-domains] список `Russia/inside-raw.lst` предназначен для пользователей в РФ,
а `Russia/outside-raw.lst` — для доступа к российским сервисам из-за рубежа.
Используйте их, чтобы искать пропуски с учётом страны выхода.

[itdoginfo/allow-domains]: https://github.com/itdoginfo/allow-domains
[Маршрутизатор]:           https://routeruls.site/geosite/

## 6. Что выбрать: минимальный набор

Если не хотите разбираться во всех поставщиках, этого набора достаточно для типовых задач.

| Задача                               | Выбор                                     |
| ------------------------------------ | ----------------------------------------- |
| Базовые доменные категории сервисов  | **V2Fly**                                 |
| Shadowrocket, `category-ru`          | **RunetFreedom → Master-Yoba**            |
| Shadowrocket GeoIP                   | **MaxMind GeoLite2 Country через P3TERX** |
| Shadowrocket ASN (при необходимости) | **MaxMind GeoLite2 ASN через P3TERX**     |
| Keenetic, домены                     | **zerikc/router → Маршруты DNS**          |
| Keenetic, IP-сети сервисов           | **zerikc/router → импорт BAT**            |
| 3x-ui, базы из релиза панели         | **Loyalsoldier**                          |
| Xray, доменные категории РФ от XTLS  | **XTLS GeoSite Standard**                 |
| Xray, география IP для РФ от XTLS    | **IPinfo Lite через XTLS GeoIP Lite**     |
| Проверка покрытия доменов            | **Netify**                                |

Списки на разных платформах отличаются по составу, времени обновления и обработке поддоменов.
Совместимость Surge Geosite с Shadowrocket и автоматическое обновление списков на KeeneticOS
проверяйте на устройствах.

---

<p align="center">Made with ❤️</p>
