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

## Latest list — 2026-12-23 22:20 UTC

New packages created between 2026-12-23 21:20 UTC and 2026-12-23 22:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-23T22-20-12-291999Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-23 21:37:20 | [adachsoft/draftboard-bundle](https://www.nuget.org/packages/adachsoft%2Fdraftboard-bundle) | v0.1.0 | Arkadiusz Adach | A Symfony bundle that exposes Draftboard graph operations over HTTP. |
| 2026-12-23 21:55:13 | [heptapod/php-runtime-health-check](https://www.nuget.org/packages/heptapod%2Fphp-runtime-health-check) | v0.1.0 | Heptapod | Laravel Health checks that warn when PHP-FPM runs out of workers or OPcache is… |
| 2026-12-23 21:56:49 | [skeeks/cms-ai-client](https://www.nuget.org/packages/skeeks%2Fcms-ai-client) | 1.0.0 |  | SkeekS AI chat of a client on a separate SkeekS CMS site, and the chat window s… |
| 2026-12-23 22:00:38 | [dashifen/cache](https://www.nuget.org/packages/dashifen%2Fcache) | 1.0.0 | David Dashifen Kees | A rudimentary caching mechanism that stores expensive-to-compute information in… |
| 2026-12-23 22:11:14 | [markocupic/contao-row-wizard-date-picker](https://www.nuget.org/packages/markocupic%2Fcontao-row-wizard-date-picker) | 1.0.0 | Marko Cupic | Adds a date and time picker to the text columns of the Contao row wizard (rgxp… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
