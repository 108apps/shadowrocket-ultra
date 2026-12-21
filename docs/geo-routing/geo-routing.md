# Маршрутизация по доменам и IP-адресам

Для **KeeneticOS 5.2.2** основной вариант — готовые списки и штатный веб-интерфейс.
Обновление ручное.
Собственные скрипты, Entware и отдельный сервер не требуются.

## 1. Общая схема зависимостей

```mermaid
flowchart TD
    subgraph SOURCE["① Источники данных"]
        V["V2Fly DLC<br/>Домены сервисов"]
        I["IPinfo Lite<br/>Геолокация IP"]
        M["MaxMind GeoLite2"]
        D["RunetFreedom<br/>russia-domains-list"]
        A["AntiFilter"]
        C["AntiFilter Community"]
        F["Re:filter"]
        Z["zerikc/router"]
    end

    subgraph BUILD["② Подготовка правил"]
        X["XTLS / Xray-rules-dat"]
        S["Surge Geosite"]
        R["RunetFreedom<br/>russia-v2ray-rules-dat"]
        MY["Master-Yoba<br/>shadowrocket-rules"]
        P["Зеркало P3TERX/GeoLite.mmdb"]
    end

    subgraph CLIENTS["③ Потребители"]
        SR["Shadowrocket"]
        KE["KeeneticOS 5.2.2"]
        UI["3x-ui / Xray"]
    end

    V --> X
    I --> X
    D --> X
    A --> X
    C --> X
    F --> X

    V --> R
    D --> R
    A --> R
    C --> R
    F --> R

    V --> S
    M --> P

    S -->|"RULE-SET"| SR
    R --> MY
    MY -.->|"RULE-SET, опционально"| SR
    P -->|"Country и ASN (MMDB)"| SR
    Z -->|"Готовые TXT и BAT"| KE
    X -->|"geoip.dat / geosite.dat"| UI

    style V fill:#dbeafe,stroke:#2563eb,color:#172554
    style M fill:#dbeafe,stroke:#2563eb,color:#172554
    style I fill:#dbeafe,stroke:#2563eb,color:#172554
    style D fill:#dbeafe,stroke:#2563eb,color:#172554
    style A fill:#dbeafe,stroke:#2563eb,color:#172554
    style C fill:#dbeafe,stroke:#2563eb,color:#172554
    style F fill:#dbeafe,stroke:#2563eb,color:#172554
    style Z fill:#dbeafe,stroke:#2563eb,color:#172554
    style X fill:#dcfce7,stroke:#16a34a,color:#14532d
    style R fill:#dcfce7,stroke:#16a34a,color:#14532d
    style MY fill:#dcfce7,stroke:#16a34a,color:#14532d
    style SR fill:#fef3c7,stroke:#d97706,color:#78350f
    style KE fill:#fef3c7,stroke:#d97706,color:#78350f
    style UI fill:#fef3c7,stroke:#d97706,color:#78350f
```

## 2. Источники данных

| Источник               | За что отвечает                             | Статус         |
| ---------------------- | ------------------------------------------- | -------------- |
| [V2Fly DLC]            | Домены сервисов                             | 🟢 Основной    |
| [IPinfo Lite]          | География IP-адресов для Xray               | 🟢 Основной    |
| [russia-domains-list]  | Домены для доступа из РФ                    | 🟢 Через XTLS  |
| [AntiFilter]           | Блокировки РФ                               | 🟢 Через XTLS  |
| [AntiFilter Community] | Блокировки РФ по данным сообщества          | 🟢 Через XTLS  |
| [Re:filter]            | Блокировки РФ                               | 🟢 Через XTLS  |
| [Netify]               | Проверка покрытия доменов                   | 🔵 Контрольный |
| [MaxMind]              | География IP-адресов и ASN для Shadowrocket | 🟢 Основной    |

[V2Fly DLC]:            https://github.com/v2fly/domain-list-community
[IPinfo Lite]:          https://ipinfo.io/
[russia-domains-list]:  https://github.com/runetfreedom/russia-domains-list
[AntiFilter]:           https://antifilter.download/
[AntiFilter Community]: https://community.antifilter.download/
[Re:filter]:            https://github.com/1andrevich/Re-filter-lists
[Netify]:               https://www.netify.ai/
[MaxMind]:              https://www.maxmind.com/

XTLS использует список `ru-available-only-inside` из [russia-domains-list]
для категории `geosite:available-only-in-ru`.
XTLS и [RunetFreedom] получают списки блокировок напрямую
из AntiFilter, AntiFilter Community и Re:filter.

## 3. Готовые решения

### Keenetic без Entware

| Задача                                             | Готовое решение                   | Как применить                                                                                                      |
| -------------------------------------------------- | --------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Подключить отдельный сервис                        | [Каталог zerikc/router]           | Скопировать содержимое TXT для нужного сервиса                                                                     |
| Направить подключения по IP, например для Telegram | [Готовые BAT для Telegram и Meta] | Импортировать BAT через «Маршрутизация» → «Загрузить из файла» и выбрать интерфейс. Не запускать BAT на компьютере |

[Каталог zerikc/router]:           https://github.com/zerikc/router/blob/main/lists/README.md
[Готовые BAT для Telegram и Meta]: https://github.com/zerikc/router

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

| Проект                | Назначение                                                |
| --------------------- | --------------------------------------------------------- |
| [Surge Geosite]       | Доменные RULE-SET для Shadowrocket                        |
| [XTLS/Xray-rules-dat] | Готовые базы `geoip.dat` и `geosite.dat` для 3x-ui / Xray |
| [RunetFreedom]        | Сборка GeoSite и GeoIP для [Master-Yoba]                  |
| [P3TERX/GeoLite.mmdb] | Зеркало баз MaxMind GeoLite2 для Shadowrocket             |

[Surge Geosite]:       https://github.com/xxxbrian/Surge-Geosite
[XTLS/Xray-rules-dat]: https://github.com/XTLS/Xray-rules-dat
[RunetFreedom]:        https://github.com/runetfreedom/russia-v2ray-rules-dat
[P3TERX/GeoLite.mmdb]: https://github.com/P3TERX/GeoLite.mmdb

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
Если отдельные сервисы должны всегда идти через прокси,
разместить их правила выше `GEOIP,RU,DIRECT`.<br>
MaxMind и IPinfo Lite могут относить один и тот же IP-адрес к разным странам,
поэтому маршруты в Shadowrocket и Xray могут различаться.

[P3TERX]:       https://github.com/P3TERX/GeoLite.mmdb/blob/main/.github/workflows/GeoLite.yml
[Loyalsoldier]: https://github.com/Loyalsoldier/geoip

## 4. Пример на Google DeepMind и Claude

```mermaid
flowchart TD
    V["V2Fly/domain-list-community"]

    D["google-deepmind"]
    C["anthropic"]

    V --> D
    V --> C

    D --> S["Surge Geosite"]
    C --> S

    Z["zerikc/router"] --> T["google.txt и claude.txt"]

    D --> X["XTLS / geosite.dat"]
    C --> X

    S --> SR["Shadowrocket<br/>RULE-SET"]
    T --> KE["Keenetic<br/>Маршруты DNS"]
    X --> UI["3x-ui<br/>geosite:category"]

    style V fill:#dcfce7,stroke:#16a34a,color:#14532d
    style Z fill:#dcfce7,stroke:#16a34a,color:#14532d
    style SR fill:#dbeafe,stroke:#2563eb,color:#172554
    style KE fill:#dbeafe,stroke:#2563eb,color:#172554
    style UI fill:#dbeafe,stroke:#2563eb,color:#172554
```

| Платформа       | Google DeepMind            | Claude                   |
| --------------- | -------------------------- | ------------------------ |
| Категории V2Fly | [V2Fly][v2fly-deepmind]    | [V2Fly][v2fly-claude]    |
| Shadowrocket    | [RULE-SET][surge-deepmind] | [RULE-SET][surge-claude] |
| Keenetic        | [google.txt]               | [claude.txt]             |
| 3x-ui           | `geosite:google-deepmind`  | `geosite:anthropic`      |

[v2fly-deepmind]: https://github.com/v2fly/domain-list-community/blob/master/data/google-deepmind
[v2fly-claude]:   https://github.com/v2fly/domain-list-community/blob/master/data/anthropic
[surge-deepmind]: https://surge.bojin.co/geosite/google-deepmind
[surge-claude]:   https://surge.bojin.co/geosite/anthropic
[google.txt]:     https://github.com/zerikc/router/blob/main/lists/ai/google.txt
[claude.txt]:     https://github.com/zerikc/router/blob/main/lists/ai/claude.txt

Списки zerikc отличаются от категорий V2Fly.
При сверке в `google.txt` отсутствовал `gemini.gstatic.com`, а в `claude.txt` — `claude.app`.
Если нужны эти домены, проверить актуальные файлы
и при необходимости добавить отдельный список с тем же маршрутом.

Исходные файлы V2Fly нельзя вставлять в Keenetic как готовый TXT.
Они содержат комментарии, атрибуты и правила вроде `full:ai.google.dev`.
После удаления `full:` Keenetic включит и поддомены.
Для примеров 3x-ui требуется база `geosite.dat` от XTLS.

## 5. Дополнительные проекты

| Проект                       | Причина                                            |
| ---------------------------- | -------------------------------------------------- |
| Blackmatrix7                 | Дополнительная независимая классификация сервисов  |
| Loyalsoldier/v2ray-rules-dat | Дублирует роль XTLS                                |
| MetaCubeX                    | Преимущественно другая клиентская экосистема       |
| [Master-Yoba]                | Дополнительная цепочка преобразования RunetFreedom |
| [Маршрутизатор]              | Удобен для визуального просмотра категорий         |

[Master-Yoba]:   https://github.com/Master-Yoba/shadowrocket-rules
[Маршрутизатор]: https://routeruls.site/geosite/

## 6. Итоговый минимальный стек

| Задача                                    | Выбор                                     |
| ----------------------------------------- | ----------------------------------------- |
| Источник GeoSite для Xray и Surge Geosite | **V2Fly**                                 |
| Региональные данные РФ                    | **XTLS** с `russia-domains-list`          |
| Shadowrocket GeoSite                      | **Surge Geosite**                         |
| Shadowrocket GeoIP                        | **MaxMind GeoLite2 Country через P3TERX** |
| Shadowrocket ASN (при необходимости)      | **MaxMind GeoLite2 ASN через P3TERX**     |
| Keenetic, домены                          | **zerikc/router → Маршруты DNS**          |
| Keenetic, IP-сети сервисов                | **zerikc/router → импорт BAT**            |
| 3x-ui GeoSite                             | **XTLS**                                  |
| 3x-ui GeoIP                               | **IPinfo Lite через XTLS**                |
| Проверка покрытия доменов                 | **Netify**                                |

Списки разных платформ могут отличаться по составу, времени обновления и обработке поддоменов.
Совместимость Surge Geosite с Shadowrocket и автоматическое обновление списков
на KeeneticOS 5.2.2 требуют проверки на устройствах.

---

<p align="center">Made with ❤️</p>
