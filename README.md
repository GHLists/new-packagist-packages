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

## Latest list — 2026-12-12 23:19 UTC

New packages created between 2026-12-12 22:21 UTC and 2026-12-12 23:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-12T23-19-21-166934Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-12 22:27:11 | [tourertravel/partner-php](https://www.nuget.org/packages/tourertravel%2Fpartner-php) | v0.1.0 |  | PHP client for the Tourer Travel Partner API (HMAC-SHA256 signed requests, webh… |
| 2026-12-12 23:07:58 | [ang3/php-etl-engine](https://www.nuget.org/packages/ang3%2Fphp-etl-engine) | v0.1.0 | Joanis ROUANET | Configuration-driven ETL engine normalizing data row by row, with a constant me… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
