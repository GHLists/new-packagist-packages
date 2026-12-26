# New Packagist packages

Hourly lists of packages newly created on
[Packagist.org](https://packagist.org/), the default package registry for
[Composer](https://getcomposer.org/). New packages are discovered through
Packagist's [metadata changes feed](
https://packagist.org/metadata/changes.json), which lists every package
updated since a cursor timestamp; because the feed does not distinguish new
packages from updates, each touched package is checked against its p2
metadata, whose earliest version release date decides whether the package was
created inside the window.
A GitHub Actions workflow runs every hour, fetches the packages created since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-packagist-packages-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-26 18:20 UTC

New packages created between 2026-12-26 17:20 UTC and 2026-12-26 18:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-26T18-20-14-320395Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-26 17:22:35 | [rishah/rishah](https://www.nuget.org/packages/rishah%2Frishah) | v1.0.1 | Rishah ApS | PHP-klient til Rishah: send og modtag e-fakturaer gennem NemHandel og Peppol fr… |
| 2026-12-26 17:29:31 | [andreybolonin/ext-ortools](https://www.nuget.org/packages/andreybolonin%2Fext-ortools) | v0.5.0 |  | Native PHP bindings for Google OR-Tools CP-SAT scheduling |
| 2026-12-26 17:33:40 | [saucebase/changelog](https://www.nuget.org/packages/saucebase%2Fchangelog) | v0.1.0 | Saucebase | Laravel changelog module for Saucebase: a public page that shows users what shi… |
| 2026-12-26 17:36:54 | [lyknjharod-oss/videogrid-ai](https://www.nuget.org/packages/lyknjharod-oss%2Fvideogrid-ai) | v0.1.0 | Lyknj Harod | Video target-bitrate calculator, container preset validator, and upfront multi-… |
| 2026-12-26 17:38:18 | [lyknjharod-oss/vidogrid-studio](https://www.nuget.org/packages/lyknjharod-oss%2Fvidogrid-studio) | v0.1.0 | Lyknj Harod | Shot-duration clamping, 6-ratio viewport geometry, and upfront credit reservati… |
| 2026-12-26 18:09:59 | [nexterday/moodle-pluginproof](https://www.nuget.org/packages/nexterday%2Fmoodle-pluginproof) | v0.1.0 |  | Security scanner for Moodle plugins: access checks, XSS, SQL injection, groups,… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
