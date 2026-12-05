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

## Latest list — 2026-12-05 11:20 UTC

New packages created between 2026-12-05 10:20 UTC and 2026-12-05 11:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-05T11-20-44-249622Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-05 10:25:56 | [jszd2022/filament-infolist-secret-entry](https://www.nuget.org/packages/jszd2022%2Ffilament-infolist-secret-entry) | v1.0.0 | János-Széll Dávid | A Filament infolist entry for masking, revealing, and copying secrets. |
| 2026-12-05 10:33:26 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.76.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |
| 2026-12-05 10:55:43 | [voidagency/amp-library](https://www.nuget.org/packages/voidagency%2Famp-library) | 2.2.0 | Sidharth Kshatriya | A set of useful classes and utilities to convert html to AMP html (See https://… |
| 2026-12-05 10:58:28 | [adachsoft/uhc-sdk](https://www.nuget.org/packages/adachsoft%2Fuhc-sdk) | v0.1.0 | Arkadiusz Adach | Typed PHP SDK (PSR-18) for the UHC (Universal Host Controller) HTTP API, genera… |
| 2026-12-05 11:15:53 | [tearoom1/kirby-double-opt-in](https://www.nuget.org/packages/tearoom1%2Fkirby-double-opt-in) | 0.4.1 | Mathis Koblin | Newsletter signup with double opt-in for Kirby: visitors choose their lists, th… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
