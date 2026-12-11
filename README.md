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

## Latest list — 2026-12-11 10:21 UTC

New packages created between 2026-12-11 09:20 UTC and 2026-12-11 10:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-11T10-21-06-240781Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-11 09:34:28 | [n5s/wp-observability](https://www.nuget.org/packages/n5s%2Fwp-observability) | 0.1.0 | Nicolas Lemoine | OpenTelemetry traces, metrics and logs for WordPress, sent to any OTLP backend. |
| 2026-12-11 09:34:37 | [datamoll/provider-sdk](https://www.nuget.org/packages/datamoll%2Fprovider-sdk) | v0.4.1 | Datamoll | Official Datamoll Provider API SDK for PHP backends. |
| 2026-12-11 09:57:43 | [corecommerce/phpstan-openmage](https://www.nuget.org/packages/corecommerce%2Fphpstan-openmage) | v1.0.0 | Marco Kriechbaumer | PHPStan rules for OpenMage / Magento 1 modules: N+1 load() detection, removed c… |
| 2026-12-11 10:00:31 | [nonini/linux-health](https://www.nuget.org/packages/nonini%2Flinux-health) | v0.3.0 | Thomas Gelf | Random collection of Linux-related health counters |
| 2026-12-11 10:05:45 | [teris-dev/rechtstexte-bundle-for-erecht24](https://www.nuget.org/packages/teris-dev%2Frechtstexte-bundle-for-erecht24) | v1.0.0 |  | Unofficial, independent Symfony bundle for automatic push & pull of eRecht24 le… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
