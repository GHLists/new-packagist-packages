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

## Latest list — 2027-01-02 03:20 UTC

New packages created between 2027-01-02 02:21 UTC and 2027-01-02 03:20 UTC.

[Full CSV](data/new-packagist-packages-2027-01-02T03-20-10-134623Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2027-01-02 02:25:40 | [al-falaq/geomagnetic-kernel](https://www.nuget.org/packages/al-falaq%2Fgeomagnetic-kernel) | v1.0.0 | Al-Falaq maintainers | Pure-PHP WGS84 geodesy and Schmidt semi-normalized spherical-harmonic primitive… |
| 2027-01-02 02:29:11 | [al-falaq/magnetic-wmm2025](https://www.nuget.org/packages/al-falaq%2Fmagnetic-wmm2025) | v1.0.0 | Al-Falaq maintainers | Reference WMM2025 geomagnetic model provider for al-falaq: pinned coefficients… |
| 2027-01-02 02:48:46 | [vinny/spv](https://www.nuget.org/packages/vinny%2Fspv) | v0.1.0 | Vinny | CLI pre-validator for phpBB styles. |
| 2027-01-02 02:51:21 | [survos/espocrm-bundle](https://www.nuget.org/packages/survos%2Fespocrm-bundle) | 2.47.68 |  | EspoCRM for Symfony: a REST client on Symfony HttpClient, with email drafts, fo… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
