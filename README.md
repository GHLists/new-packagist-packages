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

## Latest list — 2026-11-30 23:19 UTC

New packages created between 2026-11-30 22:21 UTC and 2026-11-30 23:19 UTC.

[Full CSV](data/new-packagist-packages-2026-11-30T23-19-59-403221Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-30 22:22:36 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.63.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |
| 2026-11-30 22:55:18 | [easyweek/craft-booking](https://www.nuget.org/packages/easyweek%2Fcraft-booking) | 1.0.0 | EasyWeek | Online appointment booking for Craft CMS with EasyWeek: a floating Book now but… |
| 2026-11-30 23:08:17 | [blokbay/prestashop-payment](https://www.nuget.org/packages/blokbay%2Fprestashop-payment) | v1.2.0 | Blokbay | Blokbay crypto payments for PrestaShop: USDT, USDC, ETH, BTC and SOL paid strai… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
