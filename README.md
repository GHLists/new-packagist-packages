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

## Latest list — 2026-11-29 10:18 UTC

New packages created between 2026-11-29 09:21 UTC and 2026-11-29 10:18 UTC.

[Full CSV](data/new-packagist-packages-2026-11-29T10-18-44-811639Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-29 09:35:11 | [infonyte/magento-search](https://www.nuget.org/packages/infonyte%2Fmagento-search) | 3.0.1 |  | Semantic search for Magento 2 powered by the Infonyte search API |
| 2026-11-29 09:35:37 | [infonyte/magento-search-elasticsuite](https://www.nuget.org/packages/infonyte%2Fmagento-search-elasticsuite) | 3.0.1 |  | Smile ElasticSuite integration of the Infonyte semantic search for Magento 2 |
| 2026-11-29 09:59:06 | [meismem/ethio-kit](https://www.nuget.org/packages/meismem%2Fethio-kit) | v0.6.2 | meismeM | Zero-dependency Ethiopian developer and creator kit for PHP (Calendar, Ge'ez Nu… |
| 2026-11-29 10:12:21 | [markhutsefluts/phpmailer-diagnose](https://www.nuget.org/packages/markhutsefluts%2Fphpmailer-diagnose) | v1.0.0 | markhutsefluts | Step-by-step SMTP diagnostics for PHPMailer: DNS, connection, TLS certificate,… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
