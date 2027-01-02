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

## Latest list — 2027-01-02 07:21 UTC

New packages created between 2027-01-02 06:20 UTC and 2027-01-02 07:21 UTC.

[Full CSV](data/new-packagist-packages-2027-01-02T07-21-59-166682Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2027-01-02 06:42:00 | [amenalseady11/laravel-pdf-generator](https://www.nuget.org/packages/amenalseady11%2Flaravel-pdf-generator) | v1.0.0 | Ameen Naji | HTML to PDF for Laravel and PHP with native Arabic and RTL support, 17 built-in… |
| 2027-01-02 06:46:58 | [absensindo/laravel-sdk](https://www.nuget.org/packages/absensindo%2Flaravel-sdk) | v1.0.0 | Absensindo | Laravel integration for Absensindo RFID attendance devices. |
| 2027-01-02 07:00:19 | [alekth85/laravel-tdd-lens](https://www.nuget.org/packages/alekth85%2Flaravel-tdd-lens) | v0.1.0 | alekth85 | Trace SQL in Laravel feature tests, detect repeated queries and missing ownersh… |
| 2027-01-02 07:18:38 | [jovian/topside-harfbuzz](https://www.nuget.org/packages/jovian%2Ftopside-harfbuzz) | 0.12.0 | Angel Gonzalez | Text set by HarfBuzz for Venusian Topside, drawn by the graphics card (A Venusi… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
