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

## Latest list — 2026-12-18 01:21 UTC

New packages created between 2026-12-18 00:19 UTC and 2026-12-18 01:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-18T01-21-17-347277Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-18 00:30:01 | [gouveatech/mvc](https://www.nuget.org/packages/gouveatech%2Fmvc) | v0.1.0 | Angelo Gouvea | PHP MVC and trusted-template rendering infrastructure for the GouveaTech Framew… |
| 2026-12-18 01:00:08 | [bangsamu/lan-route](https://www.nuget.org/packages/bangsamu%2Flan-route) | v1.0.0 | infomediaku.com | Request HTTP antar server satu LAN lewat IP lokal (master_apps.app_local_ip), j… |
| 2026-12-18 01:03:36 | [grupo-biz/bizway-messages-magento](https://www.nuget.org/packages/grupo-biz%2Fbizway-messages-magento) | 1.0.0 |  | WhatsApp order notifications for Magento 2, sent through the Bizway Mensagens A… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
