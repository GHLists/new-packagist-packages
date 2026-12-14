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

## Latest list — 2026-12-14 08:20 UTC

New packages created between 2026-12-14 07:21 UTC and 2026-12-14 08:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-14T08-20-22-908452Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-14 07:30:40 | [tcgunel/yengec](https://www.nuget.org/packages/tcgunel%2Fyengec) | v0.1.0 | Tolga Can Günel | PHP client for the Yengeç Developer API (yengec.co): products, stock, orders, c… |
| 2026-12-14 07:32:34 | [beeralex/beeralex.apiship](https://www.nuget.org/packages/beeralex%2Fbeeralex.apiship) | v1.0.0 | Alexandr Belotsitsko | My apiship integration Bitrix module |
| 2026-12-14 07:34:12 | [rupirate/embassy](https://www.nuget.org/packages/rupirate%2Fembassy) | v0.5.0 |  | Serve Laravel pages to humans and AI agents from one source: Inertia/Blade/Live… |
| 2026-12-14 07:39:24 | [klsoft/yii3-swoole](https://www.nuget.org/packages/klsoft%2Fyii3-swoole) | 1.0.0 |  | The package provides the Swoole HTTP server for the Yii3 application |
| 2026-12-14 07:56:22 | [digiemp/laravel-boost-command-code](https://www.nuget.org/packages/digiemp%2Flaravel-boost-command-code) | v1.0.0 |  | Command Code agent for Laravel Boost. |
| 2026-12-14 08:05:18 | [coolsam/filament-chatter](https://www.nuget.org/packages/coolsam%2Ffilament-chatter) | v1.0.0 | Sam Maosa | Odoo-style chatter for Filament: messages, notes, followers, field tracking, ac… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
