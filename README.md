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

## Latest list — 2026-12-20 08:21 UTC

New packages created between 2026-12-20 07:22 UTC and 2026-12-20 08:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-20T08-21-27-442759Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-20 07:45:33 | [oikaze/oikaze](https://www.nuget.org/packages/oikaze%2Foikaze) | v1.0.0 | Oikaze Project | Oikaze — a Yii2-like PHP framework with PSR compliance, Tailwind, middleware, a… |
| 2026-12-20 07:57:41 | [eii/laravel-document-vault](https://www.nuget.org/packages/eii%2Flaravel-document-vault) | v1.1.0 |  | Secure document archiving, immutable revisions, encryption and share links for… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
