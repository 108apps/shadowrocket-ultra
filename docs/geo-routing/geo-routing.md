# Маршрутизация по доменам и IP-адресам

> **TL;DR**
>
> **GeoSite** группирует домены, **GeoIP** — IP-сети. Маршрут задают правила клиента.
>
> - **[Shadowrocket](#shadowrocket)** — список Master-Yoba для доменов РФ и GeoLite2 Country
>   с зеркала P3TERX для определения страны по IP.
> - **[KeeneticOS](#keeneticos)** — ручной импорт из zerikc/router. TXT для доменов, BAT для сетей IPv4.
> - **[Xray в 3x-ui](#xray-в-3x-ui)** — базы Loyalsoldier входят в релиз панели.
>   Базы RunetFreedom для РФ можно подключить отдельно.

```mermaid
---
config:
  flowchart:
    nodeSpacing: 20
    rankSpacing: 54
    padding: 8
---
flowchart TD
    V["V2Fly<br/>Домены"]
    M["MaxMind<br/>GeoLite2"]
    B["AntiFilter и Re:filter<br/>Блокировки в РФ"]
    I["itdoginfo<br/>Домены Google"]

    M --> L["Loyalsoldier"]
    V --> L
    V --->|GeoSite| R["RunetFreedom"]
    B ---> R
    L ---->|Релиз панели| UI
    L -->|GeoIP| R
    I ---> Z["zerikc/router<br/>Домены и сети"]

    R -.->|Базы для РФ| UI
    R -->|category-ru| MY["Master-Yoba"]
    MY -->|Домены РФ| SR
    M ----> P["P3TERX<br/>Зеркало"]
    P -->|Страна по IP| SR
    Z --->|Ручной импорт| K

    UI(["Xray в 3x-ui"])
    SR(["Shadowrocket"])
    K(["KeeneticOS"])

    classDef site fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef ip fill:#ccfbf1,stroke:#0d9488,color:#134e4a
    classDef both fill:#ede9fe,stroke:#8b5cf6,color:#3b0764
    classDef client fill:#fef3c7,stroke:#d97706,color:#78350f,stroke-width:2px
    class V,MY,I site
    class M,P ip
    class L,R,Z,B both
    class SR,UI,K client

    linkStyle 0,5,10,11 stroke:#0d9488,stroke-width:2px
    linkStyle 1,2,6,8,9 stroke:#3b82f6,stroke-width:2px
    linkStyle 3,4,7,12 stroke:#9463e8,stroke-width:2px
```

> **Легенда**
>
> 🔵 **GeoSite** — домены.<br>
> 🟢 **GeoIP** — IP-сети.<br>
> 🟣 Оба типа данных.<br>
> 🟠 Конечные потребители.
>
> Сплошные стрелки показывают основные пути, пунктир — дополнительные варианты.

[Категории РФ](#категории-рф) · [Google DeepMind и Claude](#google-deepmind-и-claude) · [Источники данных](#источники-данных)

<details>
<summary>Как работают правила и чем отличаются форматы файлов</summary>

Клиент проверяет домен или IP-адрес назначения по спискам и выбирает действие.
Он может отправить трафик напрямую (`DIRECT`), через прокси (`PROXY`) или заблокировать его (`REJECT`).
В Shadowrocket срабатывает первое совпавшее правило.

| Обозначение                | Что это                                                           | Где встречается              |
| -------------------------- | ----------------------------------------------------------------- | ---------------------------- |
| `geosite.dat` / GeoSite    | Домены, разбитые по категориям                                    | Xray и 3x-ui                 |
| `geoip.dat` / GeoIP        | IP-сети, разбитые по категориям                                   | Xray и 3x-ui                 |
| SRS                        | Бинарные правила для sing-box; из них Master-Yoba собирает RULE-SET | RunetFreedom и Master-Yoba   |
| RULE-SET                   | Текстовые правила Shadowrocket                                    | Master-Yoba, Surge Geosite   |
| MMDB                       | База GeoLite2 для определения страны или ASN по IP-адресу         | Shadowrocket                 |
| TXT / BAT                  | Списки доменов и IP-сетей для ручного импорта                     | KeeneticOS                   |

</details>

## Shadowrocket

**Домены.** [Список Master-Yoba][готовый список] `geosite-category-ru.list` содержит
домены из [категории V2Fly][category-ru], в том числе за пределами зоны `.ru`.
При подключении списка через `RULE-SET` укажите действие для совпавших доменов.

**IP-сети.** Для правил `GEOIP` по стране нужна база GeoLite2 Country.
Её можно загрузить с [зеркала P3TERX][P3TERX/GeoLite.mmdb].

Shadowrocket применяет первое совпавшее правило. Размещайте исключения для отдельных
сервисов выше общих правил по доменам и странам.

<details>
<summary>Как настроить GeoLite2 и чем отличаются базы P3TERX и Loyalsoldier</summary>

Откройте «Настройки» → «База данных GeoLite2», укажите URL для нужных полей,
обновите базы и включите автоматическое обновление.

- **Country** — для правил по стране, например `GEOIP,RU,DIRECT`.<br>
  `https://github.com/P3TERX/GeoLite.mmdb/raw/download/GeoLite2-Country.mmdb`
- **ASN** — только для правил по номеру автономной системы.<br>
  `https://github.com/P3TERX/GeoLite.mmdb/raw/download/GeoLite2-ASN.mmdb`

[P3TERX] публикует исходную базу MaxMind без изменений. В `Country-without-asn.mmdb`
от [Loyalsoldier] добавлены дополнительные данные по сетям Китая.

При проверке 20.12.2026 обе базы по-разному классифицировали `145.14.88.0/24`
и `182.112.224.0/23`: P3TERX относит их к RU, Loyalsoldier — к CN.
Выбор P3TERX сохраняет классификацию MaxMind. Более высокая точность геолокации по РФ не подтверждена.

MaxMind и IPinfo Lite могут относить один и тот же IP-адрес к разным странам,
поэтому маршруты в Shadowrocket и Xray могут различаться.

</details>

[P3TERX]:       https://github.com/P3TERX/GeoLite.mmdb/blob/main/.github/workflows/GeoLite.yml
[Loyalsoldier]: https://github.com/Loyalsoldier/geoip

<details>
<summary>Как category-ru попадает из V2Fly в Shadowrocket</summary>

В [category-ru] V2Fly есть `include:tld-ru`, `include:yandex` и отдельные домены, например `ru.com`.

1. [Сборка RunetFreedom] в `russia-blocked-geosite` объединяет данные [V2Fly DLC],
   `russia-domains-list` и списки блокировок в `geosite.dat`. Для IP-сетей
   `russia-blocked-geoip` выпускает отдельный `geoip.dat`.
2. В `russia-v2ray-rules-dat` [преобразование DAT в SRS] выполняет `geodat2srs`.
   Сборка публикует обе исходные базы и SRS по категориям, например [geosite-category-ru.srs].
3. [Сборка Master-Yoba] берёт SRS из ветки `release`. [Конвертер Master-Yoba]
   декомпилирует их в JSON через sing-box и записывает RULE-SET. Например, `domain`
   становится `DOMAIN`, а `domain_suffix` — `DOMAIN-SUFFIX`.
   Категории блокировок и мобильные списки приходят отдельными файлами.

Если в [списке зон][tld-ru] появилась новая зона, проверьте её в `category-ru` у каждого
сборщика. Изменение может попасть и в `located-in-ru` у XTLS. Состав `geoip.dat`
и мобильного списка `geosite-ru-mobile-whitelist.list` от этой категории не зависит.

[Surge Geosite] преобразует категории [V2Fly DLC] в RULE-SET без RunetFreedom и Master-Yoba.
[Сборка Surge Geosite] раскрывает включения в исходниках выпуска V2Fly.
Для `category-ru` доступен [RULE-SET Surge Geosite].
В режиме `balanced` (по умолчанию) часть регулярных выражений упрощается, а часть пропускается.

Совместимость правил Surge Geosite с Shadowrocket нужно проверить на устройстве.

</details>

[Surge Geosite]:       https://github.com/xxxbrian/Surge-Geosite
[Master-Yoba]:         https://github.com/Master-Yoba/shadowrocket-rules
[XTLS/Xray-rules-dat]: https://github.com/XTLS/Xray-rules-dat
[RunetFreedom]:        https://github.com/runetfreedom/russia-v2ray-rules-dat
[P3TERX/GeoLite.mmdb]: https://github.com/P3TERX/GeoLite.mmdb

[преобразование DAT в SRS]:  https://github.com/runetfreedom/russia-v2ray-rules-dat/blob/main/.github/workflows/build.yml
[geosite-category-ru.srs]:   https://github.com/runetfreedom/russia-v2ray-rules-dat/blob/release/sing-box/rule-set-geosite/geosite-category-ru.srs
[сборка Master-Yoba]:        https://github.com/Master-Yoba/shadowrocket-rules/blob/main/.github/workflows/build.yml
[Конвертер Master-Yoba]:     https://github.com/Master-Yoba/shadowrocket-rules/blob/main/parse.py
[готовый список]:            https://github.com/Master-Yoba/shadowrocket-rules/blob/release/rules-geosite/geosite-category-ru.list
[Сборка Surge Geosite]:      https://github.com/xxxbrian/Surge-Geosite/blob/next/docs/architecture.md
[RULE-SET Surge Geosite]:    https://surge.bojin.co/geosite/category-ru

## KeeneticOS

Готовые списки [zerikc/router][Готовые BAT для Telegram и Meta] можно импортировать
через веб-интерфейс без Entware. Обновлять их придётся вручную.

- **Домены.** Скопируйте содержимое TXT из [каталога zerikc/router][Каталог zerikc/router]
  в «Маршрутизация» → «Маршруты DNS». Создайте правило для списка и выберите интерфейс.
- **IP-сети.** Импортируйте [telegram-ip.bat] или [meta-ip.bat] через «Маршрутизация» →
  «Загрузить из файла» и выберите интерфейс. **Не запускайте BAT на компьютере.**
  Оба файла содержат только IPv4. Для IPv6 нужны отдельные маршруты.

[Каталог zerikc/router]:           https://github.com/zerikc/router/blob/main/lists/README.md
[Готовые BAT для Telegram и Meta]: https://github.com/zerikc/router

<details>
<summary>Как настроить и проверить маршруты DNS</summary>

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

[Инструкция Keenetic по настройке маршрутов DNS][маршрутов DNS]

</details>

[маршрутов DNS]: https://support.keenetic.com/hero/kn-1013/en/51150-dns-based-routes.html

<details>
<summary>Откуда взяты домены и как проверены сети Telegram и Meta</summary>

В [каталоге zerikc/router][Каталог zerikc/router] у каждого TXT указан источник.
Пометка `legacy` означает, что записи перенесены из старых списков без повторной проверки.

Для BAT последний подтверждённый источник — zerikc/router.
Автор сверил [telegram-ip.bat] с [сетями Telegram], а [meta-ip.bat] — с объединёнными
[анонсами AS32934 в RIPEstat] за 24 ноября — 8 декабря 2026 года.
Исходные файлы BAT при этой проверке не менялись.
При повторной сверке 21.12.2026 покрытие IPv4 в обоих BAT совпало с данными Telegram
и RIPEstat (анонсы за 7–21 декабря) после объединения смежных подсетей.

</details>

[telegram-ip.bat]:             https://github.com/zerikc/router/blob/main/telegram-ip.bat
[meta-ip.bat]:                 https://github.com/zerikc/router/blob/main/meta-ip.bat
[сетями Telegram]:             https://core.telegram.org/resources/cidr.txt
[анонсами AS32934 в RIPEstat]: https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS32934

<details>
<summary>Как автоматизировать обновление или использовать базы Xray</summary>

| Сценарий                                           | Решение                 | Требования и ограничения                                                                                                                                                                         |
| -------------------------------------------------- | ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Загружать готовые TXT и BAT по расписанию          | [gokeenapi]             | Бинарный файл или Docker на отдельном хосте, YAML и встроенный планировщик. До включения расписания проверьте повторный импорт и удаление устаревших записей на тестовой группе                     |
| Получать категории V2Fly напрямую в «Маршруты DNS» | [keenetic-geosite-sync] | Entware и Node.js. Раскрывает `include:`, пропускает `keyword:` и `regexp:`, делит большие списки. Сначала проверьте выбранные группы с `dryRun`                                               |
| Использовать базы Xray для доменов и сетей стран   | [HydraRoute Neo]        | Entware и Xtables-addons. Укажите файлы `geosite.dat` и `geoip.dat`. Правила `Full` также охватывают поддомены                                                                                    |

Для статических маршрутов отдельного сервиса достаточно его IP-сетей.
Категории GeoIP по странам нужны, только если маршрут выбирается по географии адреса.

</details>

[gokeenapi]:             https://github.com/Noksa/gokeenapi
[keenetic-geosite-sync]: https://github.com/yangirov/keenetic-geosite-sync
[HydraRoute Neo]:        https://github.com/Ground-Zerro/HydraRoute/blob/main/Neo/README.md

## Xray в 3x-ui

**Основные базы** из [релиза 3x-ui][Сборка релиза 3x-ui] собирает [Loyalsoldier][Loyalsoldier DAT].
Правила `geosite:` и `geoip:` читают эти базы. [Обновление RU в x-ui.sh] добавляет
отдельные файлы [RunetFreedom] с суффиксом `_RU`. Для доступа к ним нужен префикс `ext:`.

```mermaid
---
config:
  flowchart:
    nodeSpacing: 20
    rankSpacing: 40
    padding: 8
---
flowchart TD
    L["Loyalsoldier<br/>Релиз 3x-ui"] --> D["Основные базы<br/>geosite.dat<br/>geoip.dat"]
    X["XTLS<br/>Замена баз"] -.-> D
    R["RunetFreedom<br/>Обновление RU"] -.-> A["Отдельные базы<br/>geosite_RU.dat<br/>geoip_RU.dat"]

    D -->|geosite: и geoip:| UI(["Xray в 3x-ui"])
    A -.->|ext:| UI

    classDef both fill:#ede9fe,stroke:#8b5cf6,color:#3b0764
    classDef client fill:#fef3c7,stroke:#d97706,color:#78350f,stroke-width:2px
    class L,X,R,D,A both
    class UI client

    linkStyle default stroke:#9463e8,stroke-width:2px
```

Так выглядит [синтаксис Xray] для категории `ru-blocked` из отдельных баз RunetFreedom.

- **Домены** — `ext:geosite_RU.dat:ru-blocked`.
- **IP-сети** — `ext:geoip_RU.dat:ru-blocked`.

Обычное правило `geosite:ru-blocked` ищет категорию только в основном `geosite.dat`.
В проверенном выпуске Loyalsoldier этой категории нет.

<details>
<summary>Чем отличаются базы Xray-core, 3x-ui и XTLS</summary>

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

</details>

[Xray-core]:               https://github.com/XTLS/Xray-core/blob/main/.github/workflows/scheduled-assets-update.yml
[Сборка релиза 3x-ui]:     https://github.com/MHSanaei/3x-ui/blob/main/.github/workflows/release.yml
[Обновление RU в x-ui.sh]: https://github.com/MHSanaei/3x-ui/blob/main/x-ui.sh
[синтаксис Xray]:          https://xtls.github.io/en/config/routing.html

<details>
<summary>Проверка семи файлов DAT от 21.12.2026</summary>

Сверены `geosite.dat` и `geoip.dat` из выпусков [Loyalsoldier 202612202206] и
[RunetFreedom 202612211102], а также `geosite.dat`, `geosite-expand.dat` и `geoip-lite.dat`
из [XTLS 20261219210220]. Контрольные суммы SHA-256 всех семи файлов совпали
с опубликованными в выпусках.

Во всех трёх основных `geosite.dat` есть `category-ru`, `google-deepmind` и `anthropic`.
В `geosite.dat` Loyalsoldier нет `ru-blocked` и `blocked-in-ru`.
В базах RunetFreedom и XTLS подтверждены категории из раздела [«Категории РФ»](#категории-рф).
У XTLS `blocked-in-ru-expand` есть только в `geosite-expand.dat`.

</details>

[Loyalsoldier 202612202206]: https://github.com/Loyalsoldier/v2ray-rules-dat/releases/tag/202612202206
[RunetFreedom 202612211102]: https://github.com/runetfreedom/russia-v2ray-rules-dat/releases/tag/202612211102
[XTLS 20261219210220]:       https://github.com/XTLS/Xray-rules-dat/releases/tag/20261219210220

## Категории РФ

`category-ru` объединяет российские домены и зоны. Для списков блокировок
у RunetFreedom есть отдельные категории `geosite:ru-blocked` и `geoip:ru-blocked`.
У них разные источники. Один IP может обслуживать несколько доменов.

### Откуда берутся домены для списков блокировок

Re:filter объединяет отфильтрованные домены AntiFilter, измерения OONI и предложения
своего сообщества. XTLS и RunetFreedom добавляют к результату список AntiFilter Community.

```mermaid
---
config:
  flowchart:
    nodeSpacing: 36
    rankSpacing: 60
    padding: 8
---
flowchart TD
    A["AntiFilter<br/>Реестр РКН"] -->|Фильтрация| F["Re:filter<br/>domains_all.lst"]
    O["OONI<br/>Замеры из РФ"] --> F
    C["Сообщество<br/>Re:filter"] --> F

    F --> R["RunetFreedom<br/>ru-blocked"]
    F --> X["XTLS<br/>blocked-in-ru"]
    AC["AntiFilter<br/>Community"] --> R
    AC --> X
    C -->|community.lst| X

    classDef site fill:#dbeafe,stroke:#2563eb,color:#172554
    class A,F,O,C,AC,R,X site

    linkStyle default stroke:#3b82f6,stroke-width:2px
```

<details>
<summary>Как Re:filter проверяет домены и где пересекаются списки</summary>

[AntiFilter] публикует данные реестра РКН и IP-адреса, полученные при разрешении доменов.
[Re:filter] [фильтрует домены AntiFilter], [проверяет доступность и содержимое страниц]
и сохраняет домены в `domains.lst`, а результаты DNS — в `ip.lst`.
Затем [объединяет результат] фильтрации доменов со списком своего сообщества
и [измерениями OONI] из РФ.
[AntiFilter Community] собирает предложения участников отдельно.

- Совпадение домена в AntiFilter и Re:filter может объясняться общим источником.
- В `domains_all.lst` уже входит `community.lst` проекта Re:filter.
- В `domains_all.lst` встречаются сервисы, которые сами ограничивают доступ с российских IP.
- [Аномалия OONI] сама по себе не доказывает блокировку у конкретного оператора.

</details>

[AntiFilter]:                  https://antifilter.download/
[AntiFilter Community]:        https://community.antifilter.download/
[Re:filter]:                   https://github.com/1andrevich/Re-filter-lists
[фильтрует домены AntiFilter]: https://github.com/1andrevich/Re-filter-lists/blob/main/src/step1-download-and-word-filter.py
[проверяет доступность и содержимое страниц]: https://github.com/1andrevich/Re-filter-lists/blob/main/.github/workflows/main.yml
[объединяет результат]:        https://github.com/1andrevich/Re-filter-lists/blob/main/src/step%205%20ooni%20list/domain_sum.py
[измерениями OONI]:            https://github.com/1andrevich/Re-filter-lists/blob/main/src/step%205%20ooni%20list/ooni_list.py
[Аномалия OONI]:               https://ooni.org/nettest/web-connectivity/

<details>
<summary>Сравнение категорий GeoSite и GeoIP в XTLS и RunetFreedom</summary>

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

</details>

<details>
<summary>Как устроены мобильные списки hxehex</summary>

Домены и подсети проходят разными путями. При изменении `whitelist.txt` у [hxehex]
достаточно проверить `geosite-ru-mobile-whitelist.list`. Этот путь не проходит через DAT.

- **Домены.** [Сборка Master-Yoba] преобразует `whitelist.txt`
  в [geosite-ru-mobile-whitelist.list] с правилами `DOMAIN-SUFFIX`.
- **IP-сети.** Подсети из `cidrwhitelist.txt` попадают в `geoip.dat` RunetFreedom как `ru-whitelist`,
  затем через [geoip-ru-whitelist.srs] — в [geoip-ru-whitelist.list] с правилами `IP-CIDR`.

Доступность зависит от оператора и региона.

</details>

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

## Google DeepMind и Claude

Для Shadowrocket и Xray можно взять одни и те же категории V2Fly.
Для KeeneticOS zerikc собирает свои списки. Часть доменов Google взята у itdoginfo.

```mermaid
---
config:
  flowchart:
    nodeSpacing: 20
    rankSpacing: 40
    padding: 8
---
flowchart TD
    V["V2Fly<br/>google-deepmind<br/>anthropic"]
    A["Архив zerikc<br/>Оба сервиса"]
    I["itdoginfo<br/>Только Google"]

    V --> R["RunetFreedom"]
    V --> L["Loyalsoldier"]
    R --> M["Master-Yoba"]
    A --> Z["zerikc/router"]
    I --> Z

    M -->|RULE-SET| SR(["Shadowrocket"])
    L --->|GeoSite| UI(["Xray в 3x-ui"])
    R -.->|База для РФ| UI
    Z --->|TXT| K(["KeeneticOS"])

    classDef site fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef client fill:#fef3c7,stroke:#d97706,color:#78350f,stroke-width:2px
    class V,A,I,R,L,M,Z site
    class SR,UI,K client

    linkStyle default stroke:#3b82f6,stroke-width:2px
```

| Платформа       | Google DeepMind            | Claude                   |
| --------------- | -------------------------- | ------------------------ |
| Категории V2Fly | [V2Fly][v2fly-deepmind]    | [V2Fly][v2fly-claude]    |
| Master-Yoba     | [RULE-SET][my-deepmind]    | [RULE-SET][my-claude]    |
| Surge Geosite   | [RULE-SET][surge-deepmind] | [RULE-SET][surge-claude] |
| Keenetic        | [google.txt]               | [claude.txt]             |

В Xray выбирайте запись в зависимости от того, где лежит категория.

- **Основная база** — `geosite:google-deepmind` и `geosite:anthropic`.
- **RunetFreedom** — `ext:geosite_RU.dat:google-deepmind` и `ext:geosite_RU.dat:anthropic`.

При сверке в `google.txt` не было `gemini.gstatic.com`, а в `claude.txt` — `claude.app`.
Если эти домены нужны, проверьте актуальные файлы и при необходимости добавьте отдельный список
с тем же маршрутом.

[v2fly-deepmind]: https://github.com/v2fly/domain-list-community/blob/master/data/google-deepmind
[v2fly-claude]:   https://github.com/v2fly/domain-list-community/blob/master/data/anthropic
[my-deepmind]:    https://raw.githubusercontent.com/Master-Yoba/shadowrocket-rules/release/rules-geosite/geosite-google-deepmind.list
[my-claude]:      https://raw.githubusercontent.com/Master-Yoba/shadowrocket-rules/release/rules-geosite/geosite-anthropic.list
[surge-deepmind]: https://surge.bojin.co/geosite/google-deepmind
[surge-claude]:   https://surge.bojin.co/geosite/anthropic
[google.txt]:     https://github.com/zerikc/router/blob/main/lists/ai/google.txt
[claude.txt]:     https://github.com/zerikc/router/blob/main/lists/ai/claude.txt

<details>
<summary>Как сверить домены и учесть различия форматов</summary>

Для Shadowrocket показаны два варианта: сборка Master-Yoba через RunetFreedom и альтернативный
Surge Geosite. Совместимость правил Surge Geosite с клиентом нужно проверить на устройстве.

Списки zerikc отличаются от категорий V2Fly: для `google.txt` в каталоге указаны `legacy`
и [google_ai.lst] от itdoginfo, для `claude.txt` — только `legacy`.
Все четыре домена из `claude.txt` и 25 из 27 доменов `google.txt` есть в [архивном 01-ai.txt].
Ещё два домена, `geller-pa.googleapis.com` и `speechs3proto2-pa.googleapis.com`, есть в
`google_ai.lst`. Первоисточник записей `legacy` неизвестен.

Исходные файлы V2Fly нельзя вставлять в Keenetic как готовый TXT: в них есть комментарии,
атрибуты и правила вида `full:ai.google.dev`. Если удалить `full:`, Keenetic включит и поддомены.
Для примеров 3x-ui проверьте, что обе категории есть в установленном `geosite.dat`.

</details>

[архивном 01-ai.txt]: https://github.com/zerikc/router/blob/4ca29f6d095a2a2e206dce6a60c5bc94a0ddc6da/01-ai.txt
[google_ai.lst]: https://github.com/itdoginfo/allow-domains/blob/e89e5a8957989faefadd37df303f44b669716d52/Services/google_ai.lst

## Источники данных

> Проверено 21.12.2026. Поставщики обновляют списки самостоятельно, поэтому на устройстве
> проверяйте URL обновления, имя файла и версию. Для проверки базы DAT сравните её SHA-256
> с контрольной суммой из того же выпуска поставщика.

<details>
<summary>Кто кому поставляет данные</summary>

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

[Loyalsoldier/geoip] читает CSV GeoLite2 Country, заменяет набор `cn` и собирает `geoip.dat`.
[Loyalsoldier DAT] копирует этот файл без пересборки, а `geosite.dat` собирает из данных
V2Fly с дополнениями. [GeoIP RunetFreedom] использует тот же `geoip.dat` как основу
и добавляет свои категории. В [GeoIP XTLS] источник сетей РФ для `in-ru` — IPinfo Lite.

</details>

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

[GeoIP XTLS]: https://github.com/XTLS/Xray-rules-dat/blob/geoip/README_ru-RU.md

<details>
<summary>Где ещё проверить состав списков</summary>

| Проект                                                          | Зачем                                                                 |
| --------------------------------------------------------------- | --------------------------------------------------------------------- |
| [Blackmatrix7](https://github.com/blackmatrix7/ios_rule_script) | Независимые списки правил для разных клиентов — можно сверить состав  |
| [itdoginfo/allow-domains]                                       | Сверка списков для доступа из РФ и из-за рубежа                       |
| [MetaCubeX](https://github.com/MetaCubeX/meta-rules-dat)        | Правила и базы для Clash, Mihomo и других клиентов                    |
| [Маршрутизатор]                                                 | Визуальный просмотр категорий geosite                                 |

У [itdoginfo/allow-domains] список `Russia/inside-raw.lst` предназначен для пользователей в РФ,
а `Russia/outside-raw.lst` — для доступа к российским сервисам из-за рубежа.
Используйте их, чтобы искать пропуски с учётом страны выхода.

</details>

[itdoginfo/allow-domains]: https://github.com/itdoginfo/allow-domains
[Маршрутизатор]:           https://routeruls.site/geosite/

---

<p align="center">Made with ❤️</p>
