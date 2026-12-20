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

## Latest list — 2026-12-20 00:21 UTC

New packages created between 2026-12-19 23:23 UTC and 2026-12-20 00:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-20T00-21-49-377779Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-19 23:28:23 | [dougc/elastic_preview_pane_off](https://www.nuget.org/packages/dougc%2Felastic_preview_pane_off) | v1.0.1 | Doug C | Adds a "Show preview pane" option to Roundcube's Elastic skin, so users can use… |
| 2026-12-19 23:29:47 | [psr-components/all](https://www.nuget.org/packages/psr-components%2Fall) | 0.11.0 |  | Every psr-components package in one install: PSR implementations for PHP 8.5. |
| 2026-12-19 23:29:47 | [psr-components/container](https://www.nuget.org/packages/psr-components%2Fcontainer) | 0.11.0 |  | A PSR-11 autowiring container for PHP 8.5 with scopes, native lazy objects, an… |
| 2026-12-19 23:29:47 | [psr-components/http-handlers](https://www.nuget.org/packages/psr-components%2Fhttp-handlers) | 0.11.0 |  | A PSR-15 middleware pipeline with lazy container-resolved middleware, a respons… |
| 2026-12-19 23:29:47 | [psr-components/link](https://www.nuget.org/packages/psr-components%2Flink) | 0.11.0 |  | PSR-13 links with an RFC 8288 Link header parser and writer for PHP 8.5. |
| 2026-12-19 23:32:51 | [karelialabs/statamic-translation-export](https://www.nuget.org/packages/karelialabs%2Fstatamic-translation-export) | v1.0.0 | Karelia Labs | Send Statamic multisite content to a translation agency and bring it back. Expo… |
| 2026-12-19 23:36:21 | [smilecore/app](https://www.nuget.org/packages/smilecore%2Fapp) | 1.0.0-rc |  | SmileCore application starter: CRUD, REST API, queue, and notification examples. |
| 2026-12-20 00:09:06 | [astrodienst/swisseph3](https://www.nuget.org/packages/astrodienst%2Fswisseph3) | v3.2.0 | Astrodienst AG | PHP extension for the Swiss Ephemeris 3 C library of Astrodienst: planets, hous… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
