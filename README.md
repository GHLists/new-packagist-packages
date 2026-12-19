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

## Latest list — 2026-12-19 11:22 UTC

New packages created between 2026-12-19 10:19 UTC and 2026-12-19 11:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-19T11-22-35-488679Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-19 10:21:08 | [capell-app/filament-peek](https://www.nuget.org/packages/capell-app%2Ffilament-peek) | v1.0.61.1 | Capell Team | Adds a Preview changes button to the Capell Page editor so editors see unsaved… |
| 2026-12-19 10:21:08 | [capell-app/layout-builder](https://www.nuget.org/packages/capell-app%2Flayout-builder) | v1.0.64.1 | Capell Team | Compose Capell pages from reusable widgets in shared layouts, edited in place o… |
| 2026-12-19 10:32:17 | [invaise/invaise-php](https://www.nuget.org/packages/invaise%2Finvaise-php) | v0.1.0 | StackPros B.V. | Official invAIse SDK for PHP and Laravel: hosted checkout, licence keys, webhoo… |
| 2026-12-19 10:41:54 | [saucebase/get-started](https://www.nuget.org/packages/saucebase%2Fget-started) | v0.1.0 | Saucebase | A setup guide for a new Saucebase app: a launcher on every page that opens a li… |
| 2026-12-19 10:54:17 | [jszd2022/laravel-cookie-consent](https://www.nuget.org/packages/jszd2022%2Flaravel-cookie-consent) | v1.0.1 | János-Széll Dávid | Register, configure and ask for cookies consent in a EU-compliant way. |
| 2026-12-19 11:14:52 | [cormak/video](https://www.nuget.org/packages/cormak%2Fvideo) | v1.0.1 |  | Official Cormak AI Video Generation SDK for PHP with credit quotes, asynchronou… |
| 2026-12-19 11:15:00 | [cormak/3d](https://www.nuget.org/packages/cormak%2F3d) | v1.0.1 |  | Official Cormak AI 3D Model Generation SDK for PHP with credit quotes, asynchro… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
