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

## Latest list — 2026-12-25 08:19 UTC

New packages created between 2026-12-25 07:20 UTC and 2026-12-25 08:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-25T08-19-47-126688Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-25 07:31:56 | [esanweb/sentinel-php](https://www.nuget.org/packages/esanweb%2Fsentinel-php) | v1.1.0 |  | Sentinel exception reporting for PHP, Laravel and Symfony |
| 2026-12-25 08:05:10 | [rasuvaeff/webhooks-testing](https://www.nuget.org/packages/rasuvaeff%2Fwebhooks-testing) | v0.1.0 | Victor Razuvaev | Framework-agnostic contract checks for rasuvaeff/webhooks storages |
| 2026-12-25 08:08:51 | [rasuvaeff/webhooks-pdo](https://www.nuget.org/packages/rasuvaeff%2Fwebhooks-pdo) | v0.1.0 | Victor Razuvaev | PDO storages for rasuvaeff/webhooks: deliveries and nonces on SQLite, MySQL, Ma… |
| 2026-12-25 08:13:59 | [danielverse/disclosure-ledger](https://www.nuget.org/packages/danielverse%2Fdisclosure-ledger) | v1.0.0 | Chenghan Yang | Hash-chained AI-content disclosure records for PHP: record who disclosed what,… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
