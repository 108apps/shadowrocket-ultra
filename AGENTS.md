# Repository Guidelines

## Project Structure

- `src/` contains the `108apps-geo-develop.conf` and `108apps-geo-blocked.conf` Shadowrocket profiles.
  Start experiments here.
- `src/modules/` holds experimental Control D modules.
  Use `src/reference/` for comparison with upstream configurations.
- `build/` contains the published production profile and its companion `sr_ru_extended.conf`.
  Change these files only when the published behavior should change.
- `docs/geo-routing/` contains routing notes and Mermaid diagrams.
  See `docs/browserleaks-readme.md` for manual connection checks.

## Local Development and Checks

The repository has no build step, local server, formatter, or linter.
Run these commands from the repository root.

- `diff -u build/108apps-geo-prod.conf src/108apps-geo-develop.conf`
  compares production and development settings.
  Exit code 1 means the profiles differ.
- `git diff --check HEAD` checks staged and unstaged changes to tracked files for whitespace errors.

## Configuration Style

Use lowercase, hyphenated filenames such as `108apps-geo-develop.conf`.
Keep section headers, settings, and rules flush left.
Use `key = value` for settings and comma-separated fields without spaces for rules,
as in `DOMAIN-SUFFIX,habr.com,PROXY`.

Shadowrocket uses the first matching rule.
Keep exceptions above broader rules and `FINAL,PROXY` last in the main profile’s `[Rule]` section.
Preserve source attribution and the language of existing comments.
Keep personal resolver IDs and credentials out of tracked files.

## Manual Testing

There is no automated test suite or coverage threshold.
Test only on systems you administer or have permission to test.

1. Import the edited profile into Shadowrocket.
   If it includes `sr_ru_extended.conf`, import that file separately under the exact filename.
2. Disable automatic updates for the test copy
   so the external `update-url` cannot replace local edits.
3. In Config mode, check a domain covered by the change and one that reaches the fallback.
   Record DNS results, the matched rule, and the selected route separately.

## Commits and Pull Requests

Follow recent commits with a short English imperative subject, such as
`Document geo-routing sources and client configurations`.
Keep each commit focused on one change.

In the pull request, identify affected profiles, explain the intended behavior,
and report the client version, relevant settings, and expected versus observed results.
Link related issues when applicable.
