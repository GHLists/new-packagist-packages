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

## Latest list — 2026-11-29 13:22 UTC

New packages created between 2026-11-29 12:20 UTC and 2026-11-29 13:22 UTC.

[Full CSV](data/new-packagist-packages-2026-11-29T13-22-04-923011Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-29 12:40:52 | [klobanov/webman-cycle-orm](https://www.nuget.org/packages/klobanov%2Fwebman-cycle-orm) | v1.0.0 | Lobanov Kirill | Cycle ORM integration for webman: coroutine-safe Database/ORM, versioned migrat… |
| 2026-11-29 12:54:15 | [kuiper/kuiper](https://www.nuget.org/packages/kuiper%2Fkuiper) | v0.9.0 | Ye Wenbin | The Kuiper PHP framework |
| 2026-11-29 13:01:43 | [whappy/whappy-php](https://www.nuget.org/packages/whappy%2Fwhappy-php) | v0.1.0 |  | SDK PHP oficial para a API pública do Whappy (WhatsApp). |
| 2026-11-29 13:04:42 | [tapp/tapp-filament-starter-kit](https://www.nuget.org/packages/tapp%2Ftapp-filament-starter-kit) | v1.0.0 |  | Opinionated Laravel 13 and Filament 5 starter kit from Tapp Network. |
| 2026-11-29 13:06:14 | [php-http/guzzle8-adapter](https://www.nuget.org/packages/php-http%2Fguzzle8-adapter) | 1.0.0 | Tobias Nyholm | Guzzle 8 HTTP Adapter |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
