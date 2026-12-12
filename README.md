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

## Latest list — 2026-12-12 00:20 UTC

New packages created between 2026-12-11 23:19 UTC and 2026-12-12 00:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-12T00-20-01-28943Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-11 23:31:20 | [hotwyl/secure-request](https://www.nuget.org/packages/hotwyl%2Fsecure-request) | v1.0.0 | hotwyl | Biblioteca PHP para sanitização de requisições/formulários e proteção contra XS… |
| 2026-12-11 23:47:21 | [klxm/pdf](https://www.nuget.org/packages/klxm%2Fpdf) | 1.0.0-beta.1 | Thomas Skerbis; KLXM Crossmed… | PDF documents from HTML for REDAXO 6 with dompdf – thin, secure by default, SVG… |
| 2026-12-12 00:02:19 | [shoplygg/shoply-php](https://www.nuget.org/packages/shoplygg%2Fshoply-php) | v0.13.8 |  | Shoply's API from your own server: every route as a method, safe retries, pages… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
