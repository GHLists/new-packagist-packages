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

## Latest list — 2026-12-08 11:19 UTC

New packages created between 2026-12-08 10:19 UTC and 2026-12-08 11:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-08T11-19-10-903611Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-08 10:24:57 | [sloukapetr/fio-laravel-package](https://www.nuget.org/packages/sloukapetr%2Ffio-laravel-package) | 1.0.0 |  | Laravel package for the Fio banka API (transactions, official statements) and t… |
| 2026-12-08 10:24:58 | [sloukapetr/bank-statements-laravel-package](https://www.nuget.org/packages/sloukapetr%2Fbank-statements-laravel-package) | 1.0.0 |  | Czech bank statement parsers (GPC/ABO, CAMT.053, MT940) for sloukapetr/bank-cor… |
| 2026-12-08 10:32:15 | [agiledrop/moodle-local_bulk_roles_importer](https://www.nuget.org/packages/agiledrop%2Fmoodle-local_bulk_roles_importer) | v1.1.0 | Agiledrop ltd. | Import Moodle roles from XML presets and sync role definitions from a Git repos… |
| 2026-12-08 10:42:01 | [golpilolz/csv-om](https://www.nuget.org/packages/golpilolz%2Fcsv-om) | v0.1.0 | Golpilolz and other contribut… | Object manager for CSV files |
| 2026-12-08 10:58:04 | [raidlist/php](https://www.nuget.org/packages/raidlist%2Fphp) | v1.0.1 |  | Raidlist vote integration for plain PHP: signed tickets, vote frame, verified p… |
| 2026-12-08 10:58:13 | [raidlist/laravel](https://www.nuget.org/packages/raidlist%2Flaravel) | v1.0.1 |  | Raidlist voting for Laravel: vote frame Blade component, verified pingbacks as… |
| 2026-12-08 11:16:46 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.88.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
