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

## Latest list — 2026-11-30 21:20 UTC

New packages created between 2026-11-30 20:21 UTC and 2026-11-30 21:20 UTC.

[Full CSV](data/new-packagist-packages-2026-11-30T21-20-49-191771Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-30 20:24:06 | [brewless/filament](https://www.nuget.org/packages/brewless%2Ffilament) | v0.2.0 | Coding Agency | Publish Filament records to the Brewless edge when they are saved, with actions… |
| 2026-11-30 20:31:59 | [mena-ehab/laravel-inertia-toolkit](https://www.nuget.org/packages/mena-ehab%2Flaravel-inertia-toolkit) | v1.1.0 | Mena Ehab | A collection of reusable tools, generators, components, and hooks for faster La… |
| 2026-11-30 20:36:11 | [siberfx/laravel-log-bus](https://www.nuget.org/packages/siberfx%2Flaravel-log-bus) | 1.1.0 | Selim Görmüş (siberfx) | Store every Laravel log record in a database (MongoDB, SQLite, Elasticsearch, O… |
| 2026-11-30 20:36:17 | [c975l/genealogy-bundle](https://www.nuget.org/packages/c975l%2Fgenealogy-bundle) | v1.0.0 | Laurent Marquet; 975L Communi… | Symfony bundle for a family tree on the c975L core — the GEDCOM exported by the… |
| 2026-11-30 20:40:40 | [infrangible/m2-catalog-product-badge](https://www.nuget.org/packages/infrangible%2Fm2-catalog-product-badge) | 1.0.0 | Andreas Knollmann | Shows New, Sale and Sold Out badges on the product images of product lists and… |
| 2026-11-30 20:42:11 | [turkeryildirim/laravel-api-specs](https://www.nuget.org/packages/turkeryildirim%2Flaravel-api-specs) | v0.1.0 | Türker Yıldırım | Auto-generate OpenAPI 3.1, AsyncAPI 3.1 and Postman specs from Laravel projects |
| 2026-11-30 20:45:10 | [vidovo/pixel-php](https://www.nuget.org/packages/vidovo%2Fpixel-php) | v0.2.0 |  | Send conversions, refunds and cancellations from your server to the Vidovo pixe… |
| 2026-11-30 20:46:30 | [owner888/php-mysql](https://www.nuget.org/packages/owner888%2Fphp-mysql) | v1.0.0 | owner888 | Pure-PHP asynchronous MySQL client (caching_sha2_password, prepared statements,… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
