# Маршрутизация по доменам и IP-адресам

Для **KeeneticOS 5.2.2** основной вариант — готовые списки и штатный веб-интерфейс.
Обновление ручное.
Собственные скрипты, Entware и отдельный сервер не требуются.

## 1. Общая схема зависимостей

У каждого правила есть цепочка: первоисточник → производная сборка или зеркало → готовый файл → клиент.
Источник правды находится только в начале цепочки: исправлять данные и искать причину расхождения
нужно в первоисточнике или в сборке, а зеркала и готовые файлы для клиента лишь повторяют уже собранное.

На схеме синие блоки со звездой ★ — источники правды, зелёные с ↻ — производные сборки и зеркала,
жёлтые — клиенты. Источники разделены на иностранные, основные российские и дополнительные российские.
Сплошные стрелки показывают основные поставки, пунктир — необязательные или дополнительные.
Истина движется сверху вниз: от первоисточников через сборки к клиентам.

```mermaid
flowchart TD
    subgraph FOREIGN["Иностранные источники"]
        V["★ V2Fly DLC<br/>домены сервисов и зоны РФ"]
        MM["★ MaxMind GeoLite2<br/>страны и ASN IP"]
        IPI["★ IPinfo Lite<br/>география IP"]
    end

    subgraph RUMAIN["Российские источники — основные"]
        RDL["★ russia-domains-list<br/>домены только из РФ"]
        AF["★ AntiFilter / Re:filter<br/>блокировки и IP-сети РФ"]
    end

    subgraph RUADD["Российские источники — дополнительные"]
        HX["★ hxehex<br/>мобильные сети РФ"]
        AFC["★ AntiFilter Community<br/>списки сообщества"]
    end

    subgraph BUILDS["Производные сборки и зеркала"]
        XT["↻ XTLS<br/>geosite и geoip.dat"]
        RF["↻ RunetFreedom<br/>DAT и SRS"]
        LS["↻ Loyalsoldier<br/>geoip и DAT"]
        MY["↻ Master-Yoba<br/>RULE-SET"]
        SG["↻ Surge Geosite<br/>RULE-SET"]
        P3["↻ P3TERX<br/>зеркало GeoLite2"]
        ZR["↻ zerikc/router<br/>готовые TXT и BAT"]
    end

    subgraph CLIENTS["Клиенты"]
        X3["Xray в 3x-ui"]
        SR["Shadowrocket"]
        KN["KeeneticOS 5.2.2"]
    end

    V --> XT
    V --> RF
    V --> LS
    V --> SG
    MM --> LS
    MM --> P3
    IPI --> XT
    RDL --> XT
    RDL --> RF
    AF --> XT
    AF --> RF
    HX --> RF
    HX --> MY
    AFC --> XT
    AFC --> RF
    LS --> RF
    RF --> MY
    MY --> SR
    P3 --> SR
    SG -.-> SR
    ZR --> KN
    LS --> X3
    XT -.-> X3
    RF -.-> X3

    FOREIGN ~~~ RUMAIN
    RUMAIN ~~~ RUADD
    RUADD ~~~ BUILDS
    BUILDS ~~~ CLIENTS

    classDef source fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#172554
    classDef build fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef client fill:#fef3c7,stroke:#d97706,color:#78350f
    class V,RDL,AF,IPI,MM,HX,AFC source
    class XT,RF,LS,MY,SG,P3,ZR build
    class X3,SR,KN client
    style FOREIGN fill:#eff6ff,stroke:#93c5fd,color:#1e3a8a
    style RUMAIN fill:#eff6ff,stroke:#93c5fd,color:#1e3a8a
    style RUADD fill:#eff6ff,stroke:#93c5fd,color:#1e3a8a
    style BUILDS fill:#f0fdf4,stroke:#86efac,color:#14532d
    style CLIENTS fill:#f8fafc,stroke:#cbd5e1,color:#334155
```

Пунктирные ветки — необязательные варианты: Surge Geosite для Shadowrocket,
базы XTLS или отдельные DAT RunetFreedom для Xray.
Для Keenetic готовые TXT и BAT публикует `zerikc/router`;
первоисточники каждого списка указаны в его каталоге.
Подробные цепочки поставщиков и форматов для каждого клиента — ниже.

**Подробно по клиентам.**
Сверху вниз — поставщик, формат данных и клиент.
Пунктиром показаны источники, которые нужно выбрать отдельно.
Для Shadowrocket показаны список доменов и база геолокации IP,
для Keenetic — ручной импорт, для 3x-ui — релиз проекта и варианты замены или дополнения баз.
Первоисточники для этих поставщиков перечислены в таблице раздела 2.

```mermaid
flowchart TD
    subgraph SRG["Shadowrocket"]
        direction TB
        MY["Master-Yoba"] --> CAT["category-ru<br/>RULE-SET"] --> SR["Shadowrocket"]
        P["P3TERX"] -.-> MM["MaxMind GeoLite2<br/>Country · MMDB"] --> SR
    end

    subgraph KG["KeeneticOS 5.2.2"]
        direction TB
        Z["zerikc/router"] --> TXT["TXT<br/>Домены"] --> K["KeeneticOS 5.2.2"]
        Z --> BAT["BAT<br/>Подсети IPv4"] --> K
    end

    subgraph XG["Xray в 3x-ui"]
        direction TB
        L["Loyalsoldier"] --> DAT["geoip.dat<br/>geosite.dat"] --> X["Xray в 3x-ui"]
        T["XTLS"] -.-> DAT
        R["RunetFreedom"] -.-> RU["geoip_RU.dat<br/>geosite_RU.dat"] --> X
    end

    classDef provider fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef data fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef client fill:#fef3c7,stroke:#d97706,color:#78350f
    class MY,P,Z,L,T,R provider
    class CAT,MM,TXT,BAT,DAT,RU data
    class SR,K,X client
```

**Проверка от 21.12.2026.**
Сверены сборки поставщиков.
На конкретном устройстве проверяйте URL обновления, имя файла и его версию.
Для проверки базы DAT сравните её SHA-256 с контрольной суммой файла из того же выпуска поставщика.

## 2. Источники данных

### Кто кому поставляет данные

| Источник              | Что поставляет                                   | Кто использует                                  |
| --------------------- | ------------------------------------------------ | ----------------------------------------------- |
| [V2Fly DLC]           | Домены сервисов и [category-ru]                  | XTLS, RunetFreedom, Loyalsoldier, Surge Geosite |
| [russia-domains-list] | Домены для доступа с российского IP              | XTLS и RunetFreedom                             |
| [IPinfo Lite]         | География IP-адресов                             | XTLS                                            |
| [MaxMind]             | GeoLite2 Country и ASN                           | P3TERX и [Loyalsoldier/geoip]                   |
| [Loyalsoldier/geoip]  | GeoIP на основе GeoLite2 с изменениями           | [Loyalsoldier DAT] и [GeoIP RunetFreedom]       |
| [RunetFreedom]        | Базы DAT и правила sing-box в формате SRS        | 3x-ui (отдельные DAT) и [Master-Yoba] (SRS)     |
| [hxehex]              | Мобильные списки доступных доменов и подсетей РФ | Master-Yoba (домены) и RunetFreedom (подсети)   |
| [Netify]              | Сведения о доменах сервисов                      | Ручная проверка покрытия                        |

[V2Fly DLC]:            https://github.com/v2fly/domain-list-community
[category-ru]:          https://github.com/v2fly/domain-list-community/blob/master/data/category-ru
[russia-domains-list]:  https://github.com/runetfreedom/russia-domains-list/blob/main/ru-available-only-inside
[IPinfo Lite]:          https://ipinfo.io/lite
[MaxMind]:              https://www.maxmind.com/
[Loyalsoldier/geoip]:   https://github.com/Loyalsoldier/geoip/blob/master/config.json
[Loyalsoldier DAT]:     https://github.com/Loyalsoldier/v2ray-rules-dat/blob/master/.github/workflows/run.yml
[GeoIP RunetFreedom]:   https://github.com/runetfreedom/russia-blocked-geoip/blob/main/config.json
[hxehex]:               https://github.com/hxehex/russia-mobile-internet-whitelist
[Netify]:               https://www.netify.ai/

### Откуда берутся списки блокировок РФ

[AntiFilter] публикует данные реестра РКН и IP-адреса, полученные при разрешении доменов.
[AntiFilter Community] собирает предложения участников отдельно.
[Re:filter] [фильтрует домены AntiFilter], проверяет доступность
и [объединяет результат] со списком своего сообщества и [измерениями OONI] из РФ.

```mermaid
flowchart TD
    R["Реестр РКН"] --> A["AntiFilter<br/>domains.lst"]
    A --> F["Re:filter<br/>Фильтрация и проверки"]
    F --> D["Re:filter<br/>domains_all.lst"]
    O["Измерения OONI<br/>из РФ"] --> D
    C["Сообщество Re:filter<br/>community.lst"] --> D

    classDef source fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef data fill:#dcfce7,stroke:#16a34a,color:#14532d
    class R,O,C source
    class A,F,D data
```

Совпадение домена в AntiFilter и Re:filter может иметь один источник.
В `domains_all.lst` уже входит `community.lst` проекта Re:filter.
Там встречаются и сервисы, которые сами ограничивают доступ с российских IP.
[Аномалия OONI] сама по себе не доказывает блокировку у конкретного оператора.

[AntiFilter]:                  https://antifilter.download/
[AntiFilter Community]:        https://community.antifilter.download/
[Re:filter]:                   https://github.com/1andrevich/Re-filter-lists
[фильтрует домены AntiFilter]: https://github.com/1andrevich/Re-filter-lists/blob/main/src/step1-download-and-word-filter.py
[объединяет результат]:        https://github.com/1andrevich/Re-filter-lists/blob/main/src/step%205%20ooni%20list/domain_sum.py
[измерениями OONI]:            https://github.com/1andrevich/Re-filter-lists/blob/main/src/step%205%20ooni%20list/ooni_list.py
[Аномалия OONI]:               https://ooni.org/nettest/web-connectivity/

### Какие категории РФ попадают в базы

У RunetFreedom `geosite:ru-blocked` и `geoip:ru-blocked` используют разные источники.

| База    | Данные                                          | XTLS                   | RunetFreedom               |
| ------- | ----------------------------------------------- | ---------------------- | -------------------------- |
| GeoSite | Домены российских сервисов и зон V2Fly          | `category-ru`          | `category-ru`              |
| GeoSite | Доступ с российского IP по russia-domains-list  | `available-only-in-ru` | `ru-available-only-inside` |
| GeoSite | Объединение двух предыдущих категорий           | `located-in-ru`        | —                          |
| GeoSite | AntiFilter Community и Re:filter, домены        | `blocked-in-ru`        | `ru-blocked`               |
| GeoSite | Те же домены плюс полный список AntiFilter      | `blocked-in-ru-expand` | `ru-blocked-all`           |
| GeoIP   | Сети РФ по геолокации                           | `in-ru` (IPinfo Lite)  | `ru` (через Loyalsoldier)  |
| GeoIP   | IP и подсети AntiFilter, дополнительные сети    | `blacklist-ru`         | `ru-blocked`               |
| GeoIP   | IP и подсети AntiFilter Community               | `blacklist-ru`         | `ru-blocked-community`     |
| GeoIP   | Подсети Re:filter из `ipsum.lst`                | `blacklist-ru`         | `re-filter`                |
| GeoIP   | Мобильные подсети hxehex из `cidrwhitelist.txt` | —                      | `ru-whitelist`             |

- **Российские домены.** [category-ru] включает доменные зоны и списки сервисов V2Fly.
  В [russia-domains-list] к категории V2Fly `category-gov-ru` добавлены отдельные домены,
  в том числе `rzd.ru` и `yandex.ru`.
  Для Яндекса автор указывает частые CAPTCHA.
  Принадлежность домена к списку не гарантирует, что он недоступен из-за рубежа.
- **Блокировки доменов.** [Сборка XTLS] отдельно загружает
  и `domains_all.lst`, и `community.lst` проекта Re:filter.
  [Сборка RunetFreedom] использует `domains_all.lst`.
  В XTLS категория `blocked-in-ru-expand` доступна в [расширенной базе] `geosite-expand.dat`.
- **GeoIP.** [XTLS] объединяет `ipresolve.lst` и `subnet.lst` от AntiFilter,
  `community.lst` от AntiFilter Community и `ipsum.lst` от Re:filter, добавляя префиксы Telegram.
  [GeoIP RunetFreedom] хранит списки раздельно
  и добавляет префиксы Telegram в обе категории AntiFilter.
  [Re:filter собирает IP] из результатов DNS, списков сообщества и сетей отдельных сервисов.
  Один IP может обслуживать несколько доменов.
- **Мобильные сети.** [Сборка Master-Yoba] отдельно преобразует `whitelist.txt` от hxehex
  в `geosite-ru-mobile-whitelist.list`.
  Доступность зависит от оператора и региона.

[Сборка XTLS]:           https://github.com/XTLS/Xray-rules-dat/blob/geosite/scripts/bash/download-list-ru.sh
[Сборка RunetFreedom]:   https://github.com/runetfreedom/russia-blocked-geosite/blob/main/.github/workflows/build.yml
[расширенной базе]:      https://github.com/XTLS/Xray-rules-dat/blob/geosite/README_ru-RU.md
[XTLS]:                  https://github.com/XTLS/Xray-rules-dat/blob/geoip/config-geoip-in.json
[Re:filter собирает IP]: https://github.com/1andrevich/Re-filter-lists/blob/main/.github/workflows/build.yml

## 3. Готовые решения

### Keenetic без Entware

| Задача                                             | Готовое решение                   | Как применить                                                                                                      |
| -------------------------------------------------- | --------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Подключить отдельный сервис                        | [Каталог zerikc/router]           | Скопировать содержимое TXT для нужного сервиса                                                                     |
| Направить подключения по IP, например для Telegram | [Готовые BAT для Telegram и Meta] | Импортировать BAT через «Маршрутизация» → «Загрузить из файла» и выбрать интерфейс. Не запускать BAT на компьютере |

[Каталог zerikc/router]:           https://github.com/zerikc/router/blob/main/lists/README.md
[Готовые BAT для Telegram и Meta]: https://github.com/zerikc/router

В [каталоге zerikc/router][Каталог zerikc/router] указаны источники каждого TXT.
Пометка `legacy` означает, что записи сохранены из старых списков без повторной проверки.
Автор сверял BAT с [сетями Telegram] и [анонсами AS32934 в RIPEstat] для Meta.
Оба BAT содержат только IPv4.
Для IPv6 нужны отдельные маршруты.

[сетями Telegram]:             https://core.telegram.org/resources/cidr.txt
[анонсами AS32934 в RIPEstat]: https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS32934

**Настройка и проверка [маршрутов DNS]**

1. Открыть «Маршрутизация» → «Маршруты DNS».
   Создать список, вставить по одному домену в строке без `*.` и сохранить.
   Поддомены учитываются автоматически.
2. Создать и включить правило для списка, выбрать подключённый интерфейс.
   Если при отключении туннеля трафик должен блокироваться,
   включить «Эксклюзивный маршрут».
3. Убедиться, что правило действует в политике доступа тестового клиента
   и клиент использует роутер как DNS-сервер.
   Собственный DoH или DoT в браузере или ОС может обойти правило.
4. Временно добавить в список домен сервиса проверки IP и очистить DNS-кеш клиента.
   Убедиться, что сервис показывает адрес нужного подключения,
   а второй сервис вне списка — адрес обычного подключения.
   Удалить тестовую запись и проверить целевой сервис.

Скопированные списки не обновляются вслед за источником.
При обновлении заменить содержимое списка целиком и повторить проверку.
Для статических маршрутов отдельно проверить, какие старые сети больше не нужны.

[маршрутов DNS]: https://support.keenetic.com/hero/kn-1013/en/51150-dns-based-routes.html

### Автоматизация и базы GeoSite/GeoIP для Keenetic

| Сценарий                                           | Решение                 | Требования и ограничения                                                                                                                                                        |
| -------------------------------------------------- | ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Загружать готовые TXT и BAT по расписанию          | [gokeenapi]             | Бинарный файл или Docker на отдельном хосте, YAML и встроенный планировщик. До включения расписания проверить повторный импорт и удаление устаревших записей на тестовой группе |
| Получать категории V2Fly напрямую в «Маршруты DNS» | [keenetic-geosite-sync] | Entware и Node.js. Раскрывает `include:`, пропускает `keyword:` и `regexp:`, делит большие списки. Сначала проверить выбранные группы с `dryRun`                                |
| Использовать базы Xray для доменов и сетей стран   | [HydraRoute Neo]        | Entware и Xtables-addons. Указать файлы `geosite.dat` и `geoip.dat`. Правила `Full` также охватывают поддомены                                                                  |

[gokeenapi]:             https://github.com/Noksa/gokeenapi
[keenetic-geosite-sync]: https://github.com/yangirov/keenetic-geosite-sync
[HydraRoute Neo]:        https://github.com/Ground-Zerro/HydraRoute/blob/main/Neo/README.md

Для статических маршрутов отдельного сервиса достаточно его IP-сетей.
Категории GeoIP по странам нужны только при выборе маршрута по географии адреса.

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

Цепочка поставки — [category-ru] V2Fly → [GeoSite RunetFreedom][Сборка RunetFreedom]
→ [преобразование DAT в SRS] → [сборка Master-Yoba] → [готовый список].
Категории блокировок и мобильные списки приходят отдельными файлами.

[Surge Geosite] преобразует категории [V2Fly DLC] в RULE-SET.
В режиме `balanced` по умолчанию он упрощает часть регулярных выражений и пропускает другие.

[преобразование DAT в SRS]:  https://github.com/runetfreedom/russia-v2ray-rules-dat/blob/main/.github/workflows/build.yml
[сборка Master-Yoba]:        https://github.com/Master-Yoba/shadowrocket-rules/blob/main/.github/workflows/build.yml
[готовый список]:            https://github.com/Master-Yoba/shadowrocket-rules/blob/release/rules-geosite/geosite-category-ru.list

**Какие базы читает Xray**

| Поставка                  | Файлы в каталоге ресурсов Xray   | Откуда берутся данные                               |
| ------------------------- | -------------------------------- | --------------------------------------------------- |
| [Xray-core]               | `geoip.dat`, `geosite.dat`       | XTLS GeoIP Lite и GeoSite Standard                  |
| [Сборка релиза 3x-ui]     | `geoip.dat`, `geosite.dat`       | [Loyalsoldier DAT] заменяет обе базы из архива Xray |
| [Обновление RU в x-ui.sh] | `geoip_RU.dat`, `geosite_RU.dat` | [RunetFreedom], отдельно от основных баз            |

Для категорий XTLS в 3x-ui проверьте, что загружены именно базы [XTLS/Xray-rules-dat].
Обновление основных файлов через `x-ui.sh` снова загрузит Loyalsoldier.
В XTLS GeoIP Lite `geoip:ru` — псевдоним `geoip:in-ru`.
Для географии всех стран нужна версия Full.

Если выбран отдельный файл RunetFreedom, используйте [синтаксис Xray]
`ext:geosite_RU.dat:ru-blocked` для доменов или `ext:geoip_RU.dat:ru-blocked` для IP.
Обычное правило `geosite:ru-blocked` ищет категорию в основном `geosite.dat`.

[Xray-core]:               https://github.com/XTLS/Xray-core/blob/main/.github/workflows/scheduled-assets-update.yml
[Сборка релиза 3x-ui]:     https://github.com/MHSanaei/3x-ui/blob/main/.github/workflows/release.yml
[Обновление RU в x-ui.sh]: https://github.com/MHSanaei/3x-ui/blob/main/x-ui.sh
[синтаксис Xray]:          https://xtls.github.io/en/config/routing.html

**Настройка GeoLite2 в Shadowrocket**

В разделе «Настройки» → «База данных GeoLite2» указать URL для нужных полей,
обновить базы и включить автоматическое обновление.

| Поле    | URL                                                                         | Когда нужно                                      |
| ------- | --------------------------------------------------------------------------- | ------------------------------------------------ |
| Country | `https://github.com/P3TERX/GeoLite.mmdb/raw/download/GeoLite2-Country.mmdb` | Для правил по стране, например `GEOIP,RU,DIRECT` |
| ASN     | `https://github.com/P3TERX/GeoLite.mmdb/raw/download/GeoLite2-ASN.mmdb`     | Только для правил по номеру автономной системы   |

**Почему P3TERX для `GEOIP,RU,DIRECT`?**

[P3TERX] публикует исходную базу MaxMind без изменений.<br>
В `Country-without-asn.mmdb` от [Loyalsoldier] есть дополнительные данные по сетям Китая.<br>

При проверке 20.12.2026 обе базы по-разному классифицировали `145.14.88.0/24`
и `182.112.224.0/23` — RU у P3TERX и CN у Loyalsoldier.<br>
Выбор P3TERX сохраняет классификацию MaxMind.<br>
Более высокая точность геолокации по РФ не подтверждена.

Для `GEOIP,RU,DIRECT` достаточно Country.
Shadowrocket применяет первое совпавшее правило.
Если отдельные сервисы должны всегда идти через прокси,
разместить их правила выше `GEOIP,RU,DIRECT`.<br>
MaxMind и IPinfo Lite могут относить один и тот же IP-адрес к разным странам,
поэтому маршруты в Shadowrocket и Xray могут различаться.

[P3TERX]:       https://github.com/P3TERX/GeoLite.mmdb/blob/main/.github/workflows/GeoLite.yml
[Loyalsoldier]: https://github.com/Loyalsoldier/geoip

## 4. Пример на Google DeepMind и Claude

```mermaid
flowchart TD
    V["V2Fly DLC<br/>google-deepmind<br/>anthropic"]
    V --> R["RunetFreedom<br/>SRS"] --> M["Master-Yoba<br/>RULE-SET"] --> SR["Shadowrocket"]
    V --> S["Surge Geosite<br/>RULE-SET"] -.-> SR
    V --> X["XTLS<br/>geosite.dat"] --> UI["Xray в 3x-ui"]
    Z["zerikc/router"] --> T["google.txt<br/>claude.txt"] --> KE["Keenetic<br/>Маршруты DNS"]

    classDef provider fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef data fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef client fill:#fef3c7,stroke:#d97706,color:#78350f
    class V,Z provider
    class R,M,S,X,T data
    class SR,UI,KE client
```

| Платформа       | Google DeepMind            | Claude                   |
| --------------- | -------------------------- | ------------------------ |
| Категории V2Fly | [V2Fly][v2fly-deepmind]    | [V2Fly][v2fly-claude]    |
| Master-Yoba     | [RULE-SET][my-deepmind]    | [RULE-SET][my-claude]    |
| Surge Geosite   | [RULE-SET][surge-deepmind] | [RULE-SET][surge-claude] |
| Keenetic        | [google.txt]               | [claude.txt]             |
| 3x-ui           | `geosite:google-deepmind`  | `geosite:anthropic`      |

[v2fly-deepmind]: https://github.com/v2fly/domain-list-community/blob/master/data/google-deepmind
[v2fly-claude]:   https://github.com/v2fly/domain-list-community/blob/master/data/anthropic
[my-deepmind]:    https://raw.githubusercontent.com/Master-Yoba/shadowrocket-rules/release/rules-geosite/geosite-google-deepmind.list
[my-claude]:      https://raw.githubusercontent.com/Master-Yoba/shadowrocket-rules/release/rules-geosite/geosite-anthropic.list
[surge-deepmind]: https://surge.bojin.co/geosite/google-deepmind
[surge-claude]:   https://surge.bojin.co/geosite/anthropic
[google.txt]:     https://github.com/zerikc/router/blob/main/lists/ai/google.txt
[claude.txt]:     https://github.com/zerikc/router/blob/main/lists/ai/claude.txt

Для Shadowrocket показаны два варианта подключения этих сервисов.
Совместимость правил Surge Geosite с клиентом нужно проверить на устройстве.
Списки zerikc отличаются от категорий V2Fly.
Для `google.txt` в каталоге указаны `legacy` и [google_ai.lst] от itdoginfo,
для `claude.txt` — только `legacy`.
При сверке в `google.txt` отсутствовал `gemini.gstatic.com`, а в `claude.txt` — `claude.app`.
Если нужны эти домены, проверить актуальные файлы
и при необходимости добавить отдельный список с тем же маршрутом.

[google_ai.lst]: https://github.com/itdoginfo/allow-domains/blob/e89e5a8957989faefadd37df303f44b669716d52/Services/google_ai.lst

Исходные файлы V2Fly нельзя вставлять в Keenetic как готовый TXT.
Они содержат комментарии, атрибуты и правила вроде `full:ai.google.dev`.
После удаления `full:` Keenetic включит и поддомены.
Для примеров 3x-ui проверьте наличие обеих категорий в установленном `geosite.dat`.

## 5. Дополнительные проекты

| Проект                       | Причина                                            |
| ---------------------------- | -------------------------------------------------- |
| Blackmatrix7                 | Дополнительная независимая классификация сервисов  |
| [itdoginfo/allow-domains]    | Сверка списков для доступа из РФ и из-за рубежа    |
| MetaCubeX                    | Преимущественно другая клиентская экосистема       |
| [Маршрутизатор]              | Удобен для визуального просмотра категорий         |

У [itdoginfo/allow-domains] список `Russia/inside-raw.lst` предназначен для пользователей в РФ,
а `Russia/outside-raw.lst` — для доступа к российским сервисам из-за рубежа.
Используйте их для поиска пропусков с учётом страны выхода.

[itdoginfo/allow-domains]: https://github.com/itdoginfo/allow-domains
[Маршрутизатор]:           https://routeruls.site/geosite/

## 6. Итоговый минимальный стек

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

Списки разных платформ могут отличаться по составу, времени обновления и обработке поддоменов.
Совместимость Surge Geosite с Shadowrocket и автоматическое обновление списков
на KeeneticOS 5.2.2 требуют проверки на устройствах.

---

<p align="center">Made with ❤️</p>
