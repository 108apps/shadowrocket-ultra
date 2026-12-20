# Shadowrocket Ultra Repository Guidelines

## Project Structure

- `build/` contains the production profile `108apps-geo-prod.conf` and its companion `sr_ru_extended.conf`.
  Change these files only when the published behavior should change.
- `src/108apps-geo-develop.conf` uses the production routing rules with different DNS settings.
  Start experiments here.
- `src/108apps-geo-blocked.conf` uses `REJECT` instead of `DIRECT` for Russian domain zones,
  Russian domain lists and `GEOIP,RU`. Its `include` is commented out.
- `src/modules/` holds experimental Control D modules.
  Use `src/reference/` for comparison with upstream configurations and modules.
- `docs/geo-routing/geo-routing.md` covers Shadowrocket, KeeneticOS and 3x-ui / Xray.
  Keep its Mermaid diagrams in sync with `sources.mmd` and `services.mmd` in the same directory.
  See `docs/browserleaks-readme.md` for manual connection checks.
- Keep the English and Russian sections of `README.md` in sync when changing profile behavior or file paths.

## Local Development and Checks

The repository has no build step, local server, formatter, or linter.
Run these commands from the repository root.

- `diff -u build/108apps-geo-prod.conf src/108apps-geo-develop.conf`
  compares production and development settings.
- `diff -u src/108apps-geo-develop.conf src/108apps-geo-blocked.conf`
  shows the DNS, include and routing differences between the two variants.
  Exit code 1 is expected for both comparisons when the profiles differ.
- `git diff --check HEAD` checks staged and unstaged changes to tracked files for whitespace errors.

## Configuration Style

Use lowercase, hyphenated filenames for new 108apps profiles, such as `108apps-geo-develop.conf`.
Keep section headers, settings, and rules flush left.
Use `key = value` for settings and comma-separated fields without spaces for rules,
as in `DOMAIN-SUFFIX,habr.com,PROXY`.

Shadowrocket uses the first matching rule.
Keep exceptions above broader rules and `FINAL,PROXY` last in each main profile’s `[Rule]` section.
Keep `sr_ru_extended.conf` free of a `FINAL` rule.
Preserve source attribution and the language of existing comments.
Keep personal resolver IDs and credentials out of tracked files.

## Manual Testing

There is no automated test suite or coverage threshold.
Test only on systems you administer or have permission to test.

1. For production and develop, import `build/sr_ru_extended.conf` into Shadowrocket
   under the exact filename `sr_ru_extended.conf`.
2. Import the edited main profile and disable automatic updates for the test copy.
   All three profiles use an external `update-url` in `108apps/zeklop-shadowrocket-configs`
   that can replace local edits.
3. In Config mode, check a domain covered by the change and one that reaches the fallback.
   Record DNS results, the matched rule, and the selected route separately.
   For `GEOIP,RU` checks, record the Country database source and version.

## Commits and Pull Requests

Follow recent commits with a short English imperative subject, such as
`Document geo-routing sources and client configurations`.
Keep each commit focused on one change.

In the pull request, identify affected profiles, explain the intended behavior,
and report the client version, relevant settings, and expected versus observed results.
Link related issues when applicable.
