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

## Latest list — 2026-12-15 22:21 UTC

New packages created between 2026-12-15 21:22 UTC and 2026-12-15 22:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-15T22-21-51-557506Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-15 21:28:27 | [zeusi/bulkhead](https://www.nuget.org/packages/zeusi%2Fbulkhead) | 0.1.0 | Antonio Turdo | A bulkhead for PHP with support for multiple strategies: slots per resource, a… |
| 2026-12-15 21:52:18 | [kenarsuleyman/cashier-core](https://www.nuget.org/packages/kenarsuleyman%2Fcashier-core) | v0.1.1 | Suleyman Kenar | Gateway-agnostic payment and subscription billing engine for Laravel, with a La… |
| 2026-12-15 21:52:25 | [kenarsuleyman/cashier-iyzico](https://www.nuget.org/packages/kenarsuleyman%2Fcashier-iyzico) | v0.1.0 | Suleyman Kenar | iyzico payment gateway driver for cashier-core (Laravel Cashier-style subscript… |
| 2026-12-15 21:52:33 | [kenarsuleyman/cashier-sipay](https://www.nuget.org/packages/kenarsuleyman%2Fcashier-sipay) | v0.1.0 | Suleyman Kenar | Sipay payment gateway driver for cashier-core (Laravel Cashier-style subscripti… |
| 2026-12-15 21:52:41 | [kenarsuleyman/cashier-garanti](https://www.nuget.org/packages/kenarsuleyman%2Fcashier-garanti) | v0.1.0 | Suleyman Kenar | Garanti BBVA (Kart Saklama + Switch) payment gateway driver for cashier-core (L… |
| 2026-12-15 21:52:58 | [kenarsuleyman/cashier-qnbpay](https://www.nuget.org/packages/kenarsuleyman%2Fcashier-qnbpay) | v0.1.0 | Suleyman Kenar | QNBpay payment gateway driver for cashier-core (Laravel Cashier-style subscript… |
| 2026-12-15 22:02:29 | [tsilvas1712/larabug-lens](https://www.nuget.org/packages/tsilvas1712%2Flarabug-lens) | v0.1.3 |  | Envia dumps do Laravel para a extensão Larabug Lens no VS Code. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
