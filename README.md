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

## Latest list — 2026-12-01 05:20 UTC

New packages created between 2026-12-01 04:22 UTC and 2026-12-01 05:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-01T05-20-58-138277Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-01 04:37:47 | [mahesh-kerai/support-assistant](https://www.nuget.org/packages/mahesh-kerai%2Fsupport-assistant) | v1.0.0 |  | Reusable, documentation-grounded AI customer support for Laravel applications. |
| 2026-12-01 04:42:00 | [wikigods/laravel-assertions](https://www.nuget.org/packages/wikigods%2Flaravel-assertions) | v1.0.0 | wikigods | Aserciones nativas de PHPUnit para Laravel: rutas, modelos, relaciones Eloquent… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
