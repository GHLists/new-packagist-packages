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

## Latest list — 2026-12-01 13:21 UTC

New packages created between 2026-12-01 12:20 UTC and 2026-12-01 13:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-01T13-21-49-924934Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-01 12:44:34 | [nedarta/omnipay-makecommerce](https://www.nuget.org/packages/nedarta%2Fomnipay-makecommerce) | v2.0.2 | Edgars Karlsons; Stanislav Pr… | MakeCommerce (Maksekeskus) gateway for the Omnipay payment processing library |
| 2026-12-01 12:56:25 | [mailset-app/php](https://www.nuget.org/packages/mailset-app%2Fphp) | v0.7.0 |  | Mailset's official PHP SDK: send mail from your own domains, verify webhooks, a… |
| 2026-12-01 13:01:42 | [easyweek/contao-booking-bundle](https://www.nuget.org/packages/easyweek%2Fcontao-booking-bundle) | 1.0.0 | EasyWeek | EasyWeek online booking for Contao: a floating Book now button on every page an… |
| 2026-12-01 13:07:50 | [romanfedorskij/class-discovery](https://www.nuget.org/packages/romanfedorskij%2Fclass-discovery) | v1.0.0-alpha.1 | Roman Fedorskij | Composer-aware PHP class discovery with typed listener targets and deterministi… |
| 2026-12-01 13:10:56 | [renatomaldonado/laravel-manticore-sync](https://www.nuget.org/packages/renatomaldonado%2Flaravel-manticore-sync) | v1.0.0 | renato maldonado | Keep Manticore Search indexes in sync with your Eloquent models - observer + qu… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
