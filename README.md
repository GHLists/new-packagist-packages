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

## Latest list — 2026-12-26 23:21 UTC

New packages created between 2026-12-26 22:22 UTC and 2026-12-26 23:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-26T23-21-57-883285Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-26 22:31:52 | [matheu46/moodle-local_h5pthemer](https://www.nuget.org/packages/matheu46%2Fmoodle-local_h5pthemer) | v0.6.2 | Matheus Mathias | Moodle local plugin for customizing visual themes, color palettes, density, and… |
| 2026-12-26 22:33:32 | [bannercanner/bannercanner-php](https://www.nuget.org/packages/bannercanner%2Fbannercanner-php) | v0.1.0 |  | Generate images from Banner Canner templates. |
| 2026-12-26 22:34:19 | [dynamikasolucoesweb/laravel-seguranca](https://www.nuget.org/packages/dynamikasolucoesweb%2Flaravel-seguranca) | v1.0.0 | Dynamika Soluções Web | Proteções comuns para sistemas Laravel: envio único de formulários, cabeçalhos… |
| 2026-12-26 22:47:26 | [mjkhajeh/layered-cache](https://www.nuget.org/packages/mjkhajeh%2Flayered-cache) | v1.0.0 | MohammadJafar Khajeh | File-backed PHP cache with a PSR-16 adapter, optional Redis and Memcached store… |
| 2026-12-26 22:54:30 | [schorsch3000/acmephp](https://www.nuget.org/packages/schorsch3000%2Facmephp) | 0.1.0.74 | Dirk Heilig | PHP port of the ACME cross-assembler for 6502 and related CPUs, usable as a lib… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
