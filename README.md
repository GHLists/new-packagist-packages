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

## Latest list — 2026-12-02 08:19 UTC

New packages created between 2026-12-02 07:19 UTC and 2026-12-02 08:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-02T08-19-40-431002Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-02 07:48:48 | [findort/findort](https://www.nuget.org/packages/findort%2Ffindort) | v1.0.0 | Kramer Multimedia Solutions | Geocoding and address search on OpenStreetMap. Tiny client for the Findort API. |
| 2026-12-02 07:50:43 | [meetmage/module-semantic-search](https://www.nuget.org/packages/meetmage%2Fmodule-semantic-search) | v1.0.0 | Meet Shekhat | Free AI semantic search for Magento 2: hybrid keyword + vector search on your o… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
