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

## Latest list — 2026-12-04 17:18 UTC

New packages created between 2026-12-04 16:20 UTC and 2026-12-04 17:18 UTC.

[Full CSV](data/new-packagist-packages-2026-12-04T17-18-51-632543Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-04 16:21:17 | [ivan-devprat/print_log](https://www.nuget.org/packages/ivan-devprat%2Fprint_log) | v1.0.1 | Ivan Devprat | print_log(): log any variable to the PHP error log, with optional type info, fo… |
| 2026-12-04 16:35:23 | [fringebyte/laravel-bangla](https://www.nuget.org/packages/fringebyte%2Flaravel-bangla) | v1.0.1 | Md. Azizul Haque Sohel | Bangla for PHP & Laravel: Taka in lakh/crore (৳ ১৯,৬৪,০০০), amount in words (আট… |
| 2026-12-04 17:08:56 | [adachsoft/open-api-spec-loader](https://www.nuget.org/packages/adachsoft%2Fopen-api-spec-loader) | v0.1.0 | Arkadiusz Adach | Loads OpenAPI specifications from files or HTTP URLs using PSR-18 and parses th… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
