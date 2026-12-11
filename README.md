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

## Latest list — 2026-12-11 21:20 UTC

New packages created between 2026-12-11 20:19 UTC and 2026-12-11 21:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-11T21-20-16-645086Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-11 20:25:57 | [uams-web/aether-digital-governance](https://www.nuget.org/packages/uams-web%2Faether-digital-governance) | v0.1.0 | UAMS Web Services; Josh Daugh… | Content policy search for Statamic editors. |
| 2026-12-11 20:39:24 | [taknone/asyncio](https://www.nuget.org/packages/taknone%2Fasyncio) | v0.1.0 | Tak None | A high-performance async framework for PHP supporting Swoole and Revolt loops |
| 2026-12-11 20:39:54 | [sypets/calendarize-protect-past-events](https://www.nuget.org/packages/sypets%2Fcalendarize-protect-past-events) | v1.0.0 | Sybille Peters | Make it possible to exclude displayed past events from cleanup |
| 2026-12-11 20:43:26 | [trypoint/skeleton](https://www.nuget.org/packages/trypoint%2Fskeleton) | v0.1.0-alpha.1 |  | A Point Framework application starter |
| 2026-12-11 20:45:53 | [sorge-it/pest-plugin-browser-cdp](https://www.nuget.org/packages/sorge-it%2Fpest-plugin-browser-cdp) | v0.1.0 | Stefan Sorge | Runs Pest browser tests without Node or Playwright: PHP drives Chrome or Chromi… |
| 2026-12-11 20:46:23 | [adems/pasar](https://www.nuget.org/packages/adems%2Fpasar) | 1.0.0 | Ade M Saragih | Pasar AdeMS: merchant, cabang, pembuat, produk, dan catatan harga bersama untuk… |
| 2026-12-11 21:10:00 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.89.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
