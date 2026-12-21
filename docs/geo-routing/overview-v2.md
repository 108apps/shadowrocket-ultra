# Откуда берутся списки доменов и IP-сетей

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
> Пунктиром показаны дополнительные базы для 3x-ui.

- **Xray в 3x-ui** получает обе базы от Loyalsoldier вместе с релизом панели.
  Базы RunetFreedom для РФ можно подключить отдельно.
- **В Shadowrocket** можно подключить правила Master-Yoba для доменов РФ.
  Их основа — категория `category-ru` из V2Fly, которую RunetFreedom хранит отдельно
  от списков блокировок. Для определения страны по IP можно загрузить базу MaxMind
  GeoLite2 Country с зеркала P3TERX.
- **В KeeneticOS** списки zerikc импортируют вручную. Часть доменов Google
  взята у itdoginfo. Для IP-сетей последний подтверждённый источник — zerikc.

[Настройка клиентов, категории РФ и источники данных](geo-routing.md)
