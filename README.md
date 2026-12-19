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

## Latest list — 2026-12-19 20:22 UTC

New packages created between 2026-12-19 19:21 UTC and 2026-12-19 20:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-19T20-22-51-682404Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-19 19:36:36 | [dept-of-scrapyard-robotics/gps](https://www.nuget.org/packages/dept-of-scrapyard-robotics%2Fgps) | 0.12.0 | Angel Gonzalez | Read any NMEA 0183 GPS receiver over a serial port with scrapyard-io: checked s… |
| 2026-12-19 19:54:45 | [z3l/priceapiru-client](https://www.nuget.org/packages/z3l%2Fpriceapiru-client) | v1.0.0 | z3l | Клиент PriceAPI (priceapi.ru): цена, наличие и характеристики товара по ссылке;… |
| 2026-12-19 19:55:56 | [pricebee/pricebee-php](https://www.nuget.org/packages/pricebee%2Fpricebee-php) | v1.0.0 |  | PHP client for the PriceBee Shop API: site search, market prices and webhooks |
| 2026-12-19 20:03:28 | [abdulmoueed6alvi/minisearch](https://www.nuget.org/packages/abdulmoueed6alvi%2Fminisearch) | v0.1.0 | Abdul Moueed Alvi | Tiny in-memory full-text search for PHP with prefix search, fuzzy match, boosti… |
| 2026-12-19 20:04:56 | [abdulmoueed6alvi/jsondiffpatch](https://www.nuget.org/packages/abdulmoueed6alvi%2Fjsondiffpatch) | v0.1.0 | Abdul Moueed Alvi | Diff and patch JSON in PHP with array move detection. Deltas are compatible wit… |
| 2026-12-19 20:11:27 | [bitpalprogateway-lab/bitpal-php](https://www.nuget.org/packages/bitpalprogateway-lab%2Fbitpal-php) | v1.0.1 |  | Official BitPal PHP SDK for USDT, Toman-to-USDT and card-to-card payments |
| 2026-12-19 20:17:45 | [karelialabs/statamic-scheduled-changes](https://www.nuget.org/packages/karelialabs%2Fstatamic-scheduled-changes) | v1.0.0 | Karelia Labs | Scheduled changes for Statamic entries. Edit a published entry, choose when the… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
