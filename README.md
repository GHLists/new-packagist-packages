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

## Latest list — 2026-12-27 13:22 UTC

New packages created between 2026-12-27 12:19 UTC and 2026-12-27 13:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-27T13-22-08-102936Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-27 12:41:41 | [aodihis/craft-pipeline](https://www.nuget.org/packages/aodihis%2Fcraft-pipeline) | 1.0.0-beta.1 | aodihis | A lightweight workflow automation plugin for Craft CMS 6: a trigger, then an or… |
| 2026-12-27 12:47:29 | [spirket/laravel-card-to-card](https://www.nuget.org/packages/spirket%2Flaravel-card-to-card) | v0.2.1 | Morteza Negahi | Card to card payments for Laravel that confirm themselves from the bank's depos… |
| 2026-12-27 12:55:57 | [emargareten/nightwatch-database](https://www.nuget.org/packages/emargareten%2Fnightwatch-database) | v0.1.0 |  | Store Laravel Nightwatch data in your own database, without an agent process |
| 2026-12-27 13:08:24 | [quansitech/qscmf-addon-guard](https://www.nuget.org/packages/quansitech%2Fqscmf-addon-guard) | v1.0.0 | tiderjian | Block qscmf addon controller execution for uninstalled or disabled addons |
| 2026-12-27 13:11:08 | [wpdew/json-builder-class](https://www.nuget.org/packages/wpdew%2Fjson-builder-class) | 1.0.0 |  | JSON landing constructor with admin auth, template save and FTP upload |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
