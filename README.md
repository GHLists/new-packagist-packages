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

## Latest list — 2026-12-21 01:20 UTC

New packages created between 2026-12-21 00:19 UTC and 2026-12-21 01:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-21T01-20-07-363185Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-21 01:05:13 | [webso-online/arca-sdk](https://www.nuget.org/packages/webso-online%2Farca-sdk) | v0.1.1 | Webso | SDK PHP para la integración con los servicios web de ARCA (Argentina). |
| 2026-12-21 01:08:04 | [dougc/nightride](https://www.nuget.org/packages/dougc%2Fnightride) | v0.5.0 | Doug C | Night Ride: a bolder skin for Roundcube, built on Elastic. Navy folder rail, am… |
| 2026-12-21 01:10:47 | [b4n1/b4n1-server](https://www.nuget.org/packages/b4n1%2Fb4n1-server) | v0.1.0 | Bani Montoya | b4n1-server SDK for PHP - HTTP client and process control for an application se… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
