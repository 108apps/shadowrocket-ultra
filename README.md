# Shadowrocket Ultra

[English](#english) · [Русский](#русский)

## English

Shadowrocket Ultra contains 108apps profiles for DNS and traffic routing in Shadowrocket. The project examines how a domain name is resolved, which rule matches a connection, and which route the application selects.

### Profiles

- [Production](build/108apps-geo-prod.conf) uses `DIRECT` for `.ru`, `.рф`, `.su`, Russian domain lists, selected IP check services, and `GEOIP,RU`. The `habr.com` exception uses `PROXY`.
- [Develop](src/108apps-geo-develop.conf) uses the same routing rules with different DNS settings.
- [Blocked](src/108apps-geo-blocked.conf) uses `REJECT` for the same zones, Russian domain lists, and `GEOIP,RU`. The rules for `habr.com` and IP check services are commented out, as is `include = sr_ru_extended.conf`.

All three profiles check `REJECT.list` first in `[Rule]`. The first match wins. If no earlier rule matches, `FINAL,PROXY` sends the connection through the selected proxy. Configure the proxy separately.

### Testing a local copy

1. For Production and Develop, import [sr_ru_extended.conf](build/sr_ru_extended.conf) separately under that exact filename. It adds `DIRECT` rules for individual domains and Xiaomi services.
2. Import the chosen profile and disable automatic updates for the test copy. All three profiles point `update-url` to `108apps/zeklop-shadowrocket-configs`, so an update can overwrite local changes.
3. In Config mode, check a domain covered by a specific rule and one that reaches `FINAL,PROXY`. Record the DNS result, matched rule and selected route separately.

See [connection checks](docs/browserleaks-readme.md) and [routing notes and diagrams](docs/geo-routing/geo-routing.md) (in Russian).

The [Control D modules](src/modules/) are experimental. The [reference configurations](src/reference/) are for comparison.

### Research scope

- **Traffic classification and routing.** Examine domain matching, rule order, and the default action when no rule matches.
- **DNS and connectivity.** Trace how a DNS response affects subsequent connection attempts and distinguish name resolution failures from routing problems.
- **Configuration compatibility.** Compare how applications and versions interpret the same rule. For reproducible tests, record the software version, relevant configuration, and expected and observed behavior.

### Legal notice

The project publishes declarative rules and technical documentation for research, education, and network administration. It does not offer network access services or subscriptions. References to third-party software and rule sets identify components relevant to compatibility testing and imply no endorsement or affiliation.

Run tests only on systems you administer or have permission to test. Observe applicable law and respect third-party rights. The legal assessment of a publication or a particular use depends on the actual content and circumstances, irrespective of its stated purpose.

The materials are provided “as is.” To the extent permitted by applicable law, the authors give no warranty of accuracy, compatibility, or fitness for a particular purpose.

### Licensing

The project uses the [MIT License](LICENSE). Third-party configurations, rule sets and documentation remain subject to their own terms.

## Русский

Shadowrocket Ultra содержит профили 108apps для настройки DNS и маршрутизации трафика в Shadowrocket. В центре внимания три вопроса: как разрешается доменное имя, какое правило срабатывает для соединения и какой маршрут выбирает приложение.

### Профили

- [Production](build/108apps-geo-prod.conf) использует `DIRECT` для зон `.ru`, `.рф`, `.su`, списков российских доменов, отдельных сервисов проверки IP и правила `GEOIP,RU`. Для `habr.com` задано исключение `PROXY`.
- [Develop](src/108apps-geo-develop.conf) использует те же правила маршрутизации с другими настройками DNS.
- [Blocked](src/108apps-geo-blocked.conf) использует `REJECT` для тех же зон, списков российских доменов и правила `GEOIP,RU`. Правила для `habr.com` и сервисов проверки IP, а также строка `include = sr_ru_extended.conf` закомментированы.

Во всех трёх профилях первым в секции `[Rule]` проверяется список `REJECT.list`. Срабатывает первое совпадение. Если ни одно из предыдущих правил не подошло, `FINAL,PROXY` направляет соединение через выбранный прокси. Настройте его отдельно.

### Проверка локальной копии

1. Для Production и Develop отдельно импортируйте [sr_ru_extended.conf](build/sr_ru_extended.conf) под этим же именем. Файл добавляет правила `DIRECT` для отдельных доменов и сервисов Xiaomi.
2. Импортируйте выбранный профиль и отключите автообновление тестовой копии. Во всех трёх профилях `update-url` указывает на репозиторий `108apps/zeklop-shadowrocket-configs`, поэтому обновление может перезаписать локальные изменения.
3. В режиме Config проверьте домен, для которого задано отдельное правило, и домен, для которого срабатывает `FINAL,PROXY`. Запишите отдельно результат DNS-запроса, сработавшее правило и выбранный маршрут.

См. [проверки соединения](docs/browserleaks-readme.md) и [заметки и схемы маршрутизации](docs/geo-routing/geo-routing.md).

[Модули Control D](src/modules/) экспериментальные. [Справочные конфигурации](src/reference/) предназначены для сравнения.

### Направления исследований

- **Классификация трафика и маршрутизация.** Как приложение сопоставляет доменные имена с правилами, в каком порядке проверяет правила и какое действие выполняет, если ни одно из них не подошло.
- **DNS и диагностика соединений.** Как ответ DNS влияет на последующие попытки соединения и как отличить ошибку разрешения имени от проблемы с маршрутизацией.
- **Совместимость конфигураций.** Как разные приложения и их версии интерпретируют одно и то же правило. Чтобы проверку можно было повторить, фиксируют версию программы, существенные параметры конфигурации, ожидаемый и фактический результат.

### Правовое уведомление

Проект публикует декларативные правила и техническую документацию для исследований, обучения и администрирования сетей. Проект не предлагает услуги сетевого доступа или подписки на такие услуги. Сторонние программы и наборы правил упоминаются для проверки совместимости. Такое упоминание само по себе не означает одобрения или наличия партнёрских отношений.

Проводите испытания только на системах, которые вы администрируете или на тестирование которых у вас есть разрешение. Соблюдайте применимое законодательство и права третьих лиц. При правовой оценке публикации или конкретного способа её использования учитываются фактическое содержание и обстоятельства независимо от заявленной цели.

Материалы предоставляются «как есть». В пределах, допускаемых применимым законодательством, авторы не гарантируют их точность, совместимость или пригодность для конкретной цели.

### Лицензирование

Проект распространяется по [лицензии MIT](LICENSE). Для сторонних конфигураций, наборов правил и документации действуют их собственные условия.
