## @108apps / Shadowrocket Ultra

This repository contains Shadowrocket routing rules, DNS settings, and technical documentation
for network research and administration.<br>
It does not provide network access services or subscriptions.

The documentation in [`docs/`][docs] is the source of truth for this repository.
Document changes there first, then update profiles, rule lists and other files to match.
If they disagree, follow the documentation.

— [geo-routing.md][geo-routing] domain and IP routing guide.<br>
— [browserleaks-readme.md][browserleaks] IP address and routing checks for Shadowrocket.

[geo-routing]:  docs/geo-routing/geo-routing.md
[browserleaks]: docs/browserleaks-readme.md

The production profile uses the first matching rule
to route connections directly, forward them through a user-configured proxy, or reject them.<br>
Unmatched connections use the proxy (`FINAL,PROXY`).

— [108apps-geo-prod.conf][profile] production profile.<br>
— [108apps-extended.conf][extension] extended profile, import separately.

[docs]:      docs/
[profile]:   https://raw.githubusercontent.com/108apps/shadowrocket-ultra/refs/heads/main/build/108apps-geo-prod.conf
[extension]: https://raw.githubusercontent.com/108apps/shadowrocket-ultra/refs/heads/main/build/108apps-extended.conf

— `src/108apps-develop-next.conf` experimental configuration, may be unstable.

### Sources

The production profile is based on work by
[misha-tgshv][misha-configs] and [zeklop][zeklop-configs].

[misha-configs]:  https://github.com/misha-tgshv/shadowrocket-configuration-file
[zeklop-configs]: https://github.com/zeklop/shadowrocket-configs

### Legal information

<details>

<summary>Правовая информация</summary>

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

Проект распространяется по [лицензии MIT][license].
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

The project uses the [MIT License][license].
Third-party configurations, rule sets and documentation remain subject to their own terms.

</details>

[license]: LICENSE

---

<p align="center">Made with ❤️</p>
