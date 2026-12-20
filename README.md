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

## Latest list — 2026-12-20 13:22 UTC

New packages created between 2026-12-20 12:23 UTC and 2026-12-20 13:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-20T13-22-40-460866Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-20 12:30:52 | [gondas33/evita-amenzi-php](https://www.nuget.org/packages/gondas33%2Fevita-amenzi-php) | v1.0.0 | Evita Amenzi | PHP client for the Evita Amenzi API: Romanian vehicle data by plate number (VIN… |
| 2026-12-20 12:36:16 | [clesson-de/silverstripe-data-retention](https://www.nuget.org/packages/clesson-de%2Fsilverstripe-data-retention) | 0.1.0 | Kai Feldmaier | Delete Silverstripe CMS records automatically once their retention period has e… |
| 2026-12-20 12:45:47 | [agencetwogether/datepicker-inline](https://www.nuget.org/packages/agencetwogether%2Fdatepicker-inline) | v1.0.0 | Agence Twogether | Inline date, time and date-time picker field for Filament forms. |
| 2026-12-20 12:48:28 | [machinjiri/airtel-service](https://www.nuget.org/packages/machinjiri%2Fairtel-service) | v1.0.0 | Precious Lyson; Mlangeni Group | Airtel Service Library for Machinjiri Framework. |
| 2026-12-20 13:16:53 | [survos/image-analysis](https://www.nuget.org/packages/survos%2Fimage-analysis) | 2.47.39 |  | OpenCV image measurements, classification, QR and ArUco geometry, straightening… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
