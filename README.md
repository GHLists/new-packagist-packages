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

## Latest list — 2026-12-01 08:21 UTC

New packages created between 2026-12-01 07:19 UTC and 2026-12-01 08:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-01T08-21-56-039873Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-01 07:35:14 | [infrangible/m2-ai-visibility](https://www.nuget.org/packages/infrangible%2Fm2-ai-visibility) | 1.0.0 | Andreas Knollmann | Makes the shop visible to AI assistants and AI search: llms.txt, Markdown versi… |
| 2026-12-01 07:39:55 | [msstc4php/phpstan-rules](https://www.nuget.org/packages/msstc4php%2Fphpstan-rules) | v0.1.0 |  | PHPStan rules and disallowed-calls defaults for Symfony bundles with a hexagona… |
| 2026-12-01 07:41:01 | [pepperfm/sloyka-console](https://www.nuget.org/packages/pepperfm%2Fsloyka-console) | v0.1.0 |  | Sloyka application CLI |
| 2026-12-01 07:44:42 | [hesb/hyperf-plus](https://www.nuget.org/packages/hesb%2Fhyperf-plus) | v1.0.0 | tc | php hyperf plus |
| 2026-12-01 07:56:44 | [carlin/laravel-resumable](https://www.nuget.org/packages/carlin%2Flaravel-resumable) | v1.0.0 | carlin | Lightweight resumable checkpoint package for Laravel 8-13 — read last recovery… |
| 2026-12-01 08:00:02 | [roseblade/silverstripe-opening-hours](https://www.nuget.org/packages/roseblade%2Fsilverstripe-opening-hours) | 1.0.0 | Roseblade Media | Regular opening hours and special hours (holidays, Christmas closures) for Silv… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
