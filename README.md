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

## Latest list — 2026-12-09 10:21 UTC

New packages created between 2026-12-09 09:21 UTC and 2026-12-09 10:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-09T10-21-23-184032Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-09 09:28:14 | [voyanara/yandex-disk](https://www.nuget.org/packages/voyanara%2Fyandex-disk) | v1.0.2 | Voyanara | Яндекс Диск для PHP 8.4+: SDK REST API, диск Laravel Storage::disk('yandex') и… |
| 2026-12-09 09:30:41 | [wispr/queue](https://www.nuget.org/packages/wispr%2Fqueue) | v0.1.0-alpha |  | A small job queue for Wispr: store a job, pull it, run it, and survive a crash. |
| 2026-12-09 09:30:44 | [wispr/api](https://www.nuget.org/packages/wispr%2Fapi) | v0.1.0-alpha |  | A stateless JSON API skeleton: routes, validation, no session, no CSRF. |
| 2026-12-09 09:30:46 | [wispr/blog](https://www.nuget.org/packages/wispr%2Fblog) | v0.1.0-alpha.1 |  | A small publishing app on wispr/database: migrations, a repository, HTML pages. |
| 2026-12-09 09:57:17 | [adachsoft/web-traffic-json](https://www.nuget.org/packages/adachsoft%2Fweb-traffic-json) | v0.1.0 | Arkadiusz Adach | JSON and JSON Lines storage adapters for the AdachSoft web traffic library. |
| 2026-12-09 10:01:58 | [teneo/teneo-mautic](https://www.nuget.org/packages/teneo%2Fteneo-mautic) | v0.1.0 |  | Teneo (teneo.be, Belgian SMTP relay) as a named email transport for Mautic 5, 6… |
| 2026-12-09 10:18:11 | [tcgunel/omniship-kargonomi](https://www.nuget.org/packages/tcgunel%2Fomniship-kargonomi) | v0.0.1 |  | Kargonomi carrier aggregator for Omniship shipping library |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
