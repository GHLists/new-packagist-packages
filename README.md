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

## Latest list — 2026-12-01 18:22 UTC

New packages created between 2026-12-01 17:22 UTC and 2026-12-01 18:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-01T18-22-53-685272Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-01 17:38:18 | [snipershady/iplocationnet](https://www.nuget.org/packages/snipershady%2Fiplocationnet) | v1.0.0 | Stefano Perrini | Typed, dependency-light PHP client for the IPLocation.net API v2 (IP geolocatio… |
| 2026-12-01 17:40:25 | [zdenekgebauer/heureka-cz-feed](https://www.nuget.org/packages/zdenekgebauer%2Fheureka-cz-feed) | 1.0.0 | Zdenek Gebauer | Create product XML feed for Heureka.cz |
| 2026-12-01 17:48:01 | [tualo/votemanager-data-check](https://www.nuget.org/packages/tualo%2Fvotemanager-data-check) | 1.0.1 |  | Datencheck für das tualo-CMS |
| 2026-12-01 17:54:02 | [converter-studio/craft-converter-studio](https://www.nuget.org/packages/converter-studio%2Fcraft-converter-studio) | 1.0.0 | Converter Studio | Converts iPhone photos (HEIC), camera RAW photos, videos, office documents and… |
| 2026-12-01 17:54:02 | [converter-studio/typo3-converter-studio](https://www.nuget.org/packages/converter-studio%2Ftypo3-converter-studio) | 1.0.1 | Converter Studio | Converts HEIC and camera RAW photos to JPEG on upload, iPhone videos to MP4 and… |
| 2026-12-01 18:13:18 | [yu-dev/nova-poshta-api](https://www.nuget.org/packages/yu-dev%2Fnova-poshta-api) | v1.0.0 | Yuriy Akishin | PHP library for the Nova Poshta API: cities, branches and parcel lockers, stree… |
| 2026-12-01 18:15:14 | [pepperfm/framework-dev](https://www.nuget.org/packages/pepperfm%2Fframework-dev) | v0.2.13 |  | Framework development harness |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
