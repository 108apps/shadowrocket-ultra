## @108apps / Shadowrocket Ultra

This repository contains Shadowrocket routing rules, DNS settings, and technical documentation
for network research and administration.<br>
It does not provide network access services or subscriptions.

The production profile uses the first matching rule
to route connections directly, forward them through a user-configured proxy, or reject them.<br>
Unmatched connections use the proxy (`FINAL,PROXY`).

— [108apps-geo-prod.conf][profile] production profile.<br>
— [108apps-extended.conf][extension] extended profile, import separately.

[profile]: https://raw.githubusercontent.com/108apps/shadowrocket-ultra/refs/heads/main/build/108apps-geo-prod.conf
[extension]: https://raw.githubusercontent.com/108apps/shadowrocket-ultra/refs/heads/main/build/108apps-extended.conf

### Experimental

These experimental configurations may be unstable.<br>
— 108apps-geo-develop.conf uses [Master-Yoba category-ru](https://raw.githubusercontent.com/Master-Yoba/shadowrocket-rules/release/rules-geosite/geosite-category-ru.list) and [domains-ru-extra.list](build/rules/domains-ru-extra.list) for direct routing, with a proxy override for `habr.com`.
It uses [domains-ipchecker-ru.list](build/rules/domains-ipchecker-ru.list) for selected Russian app endpoints and blocks ads and trackers using [domains-trackers.list](build/rules/domains-trackers.list).<br>
— 108apps-geo-nogoogle.conf uses the production routing rules with DNS settings that omit Google resolvers.<br>
— (draft)108apps-geo-blocked.conf (unstable) rejects Russian domain zones, Russian domain lists and `GEOIP,RU` instead of routing them directly.

### Sources

The production profile is based on work by
[misha-tgshv][misha-configs] and [zeklop][zeklop-configs].

[misha-configs]: https://github.com/misha-tgshv/shadowrocket-configuration-file
[zeklop-configs]: https://github.com/zeklop/shadowrocket-configs

### Legal information

<details>

<summary>Правовая информация — RU</summary>

#### Правовое уведомление

Проект публикует декларативные правила и техническую документацию
для исследований, обучения и администрирования сетей.
Проект не предлагает услуги сетевого доступа или подписки на такие услуги.
Сторонние программы и наборы правил упоминаются для проверки совместимости.
Такое упоминание само по себе не означает одобрения или наличия партнёрских отношений.

Проводите испытания только на системах, которые вы администрируете
или на тестирование которых у вас есть разрешение.
Соблюдайте применимое законодательство и права третьих лиц.
При правовой оценке публикации или конкретного способа её использования
учитываются фактическое содержание и обстоятельства независимо от заявленной цели.

Материалы предоставляются «как есть».
В пределах, допускаемых применимым законодательством, авторы не гарантируют
их точность, совместимость или пригодность для конкретной цели.

### Лицензирование

Проект распространяется по [лицензии MIT](LICENSE).
Для сторонних конфигураций, наборов правил и документации действуют их собственные условия.

</details>

<br>

<details>
<summary>Legal information — EN</summary>

### Legal notice

The project publishes declarative rules and technical documentation
for research, education, and network administration.
It does not offer network access services or subscriptions.
References to third-party software and rule sets identify components
relevant to compatibility testing and imply no endorsement or affiliation.

Run tests only on systems you administer or have permission to test.
Observe applicable law and respect third-party rights.
The legal assessment of a publication or a particular use depends on the actual content
and circumstances, irrespective of its stated purpose.

The materials are provided “as is.”
To the extent permitted by applicable law, the authors give no warranty of accuracy,
compatibility, or fitness for a particular purpose.

### Licensing

The project uses the [MIT License](LICENSE).
Third-party configurations, rule sets and documentation remain subject to their own terms.

</details>

---

<p align="center">Made with ❤️</p>
