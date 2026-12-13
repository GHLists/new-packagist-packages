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

## Latest list — 2026-12-13 14:21 UTC

New packages created between 2026-12-13 13:22 UTC and 2026-12-13 14:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-13T14-21-42-779308Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-13 13:26:32 | [ganadev/file-manager](https://www.nuget.org/packages/ganadev%2Ffile-manager) | v1.0.1 |  | Multifunctional file manager for Laravel (media, documents, code, trash, audit). |
| 2026-12-13 14:07:15 | [katcha/katcha-php](https://www.nuget.org/packages/katcha%2Fkatcha-php) | v1.0.0 | Mohammad Abbasi | PHP library for Katcha |
| 2026-12-13 14:07:18 | [katcha/katcha-laravel](https://www.nuget.org/packages/katcha%2Fkatcha-laravel) | v1.0.0 | Mohammad Abbasi | Laravel Package for the Katcha |
| 2026-12-13 14:14:00 | [nuka9510/ffp](https://www.nuget.org/packages/nuka9510%2Fffp) | v2.0.5 |  | FrankenPHP 워커 모드 및 MVC 아키텍처를 지원하는 PHP 프레임워크 |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
