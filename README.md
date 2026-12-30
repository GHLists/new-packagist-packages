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

## Latest list — 2026-12-30 13:20 UTC

New packages created between 2026-12-30 12:19 UTC and 2026-12-30 13:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-30T13-20-21-418898Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-30 12:22:06 | [raulfraile/idatha](https://www.nuget.org/packages/raulfraile%2Fidatha) | v0.1.1 | Raul Fraile | Data structures for PHP: sets, maps, stacks, queues, sorted collections, tries… |
| 2026-12-30 12:23:48 | [code20/laravel-cart](https://www.nuget.org/packages/code20%2Flaravel-cart) | v1.0.0 | Johannes Ramothale | Headless api-first Payment-agnostic shopping cart for Laravel with session, coo… |
| 2026-12-30 12:36:24 | [alex-patterson-webdev/viofo-client](https://www.nuget.org/packages/alex-patterson-webdev%2Fviofo-client) | 0.3.0 | Alex Patterson | Unofficial PHP client for VIOFO dash cams |
| 2026-12-30 12:37:18 | [jcodigital/jcore-portti](https://www.nuget.org/packages/jcodigital%2Fjcore-portti) | v0.3.4 | J&Co Digital Oy | A portal block for use in campaigns and other temporary or changing content. |
| 2026-12-30 12:39:43 | [ellnix/phema](https://www.nuget.org/packages/ellnix%2Fphema) | v0.1.0 | ellnix | Dump the current database structure into one PHP file written with Laravel's sc… |
| 2026-12-30 12:41:41 | [storykode/krubot](https://www.nuget.org/packages/storykode%2Fkrubot) | 0.9.3-RC.9 | DoKtor K. | The Ultimate Laravel DX for building Quantum-Scale bot architectures, Async-Cor… |
| 2026-12-30 12:45:34 | [infrangible/m2-order-auto-invoice](https://www.nuget.org/packages/infrangible%2Fm2-order-auto-invoice) | 1.0.0 | Andreas Knollmann | Creates invoices and shipments of orders automatically, with rules for every pa… |
| 2026-12-30 12:50:50 | [mel/modular-installer](https://www.nuget.org/packages/mel%2Fmodular-installer) | v0.2.0 | Rommel Ramos | A Laravel package for building modular monolith applications with Artisan comma… |
| 2026-12-30 12:56:10 | [h2bit/s3-sync](https://www.nuget.org/packages/h2bit%2Fs3-sync) | v0.1.0 |  | Synchronize Laravel media storage to an external S3-compatible object store. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
