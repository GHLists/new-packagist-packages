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

## Latest list — 2026-12-31 06:21 UTC

New packages created between 2026-12-31 05:22 UTC and 2026-12-31 06:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-31T06-21-37-515451Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-31 05:30:45 | [blockberg/media](https://www.nuget.org/packages/blockberg%2Fmedia) | v1.0.0 | Yang | A free file manager and media library for any PHP app. Works with any editor, o… |
| 2026-12-31 05:30:47 | [blockberg/media-laravel](https://www.nuget.org/packages/blockberg%2Fmedia-laravel) | v1.0.0 | Yang | Blockberg Media for Laravel: the file manager behind your own sign-in, gates, s… |
| 2026-12-31 05:30:48 | [blockberg/media-symfony](https://www.nuget.org/packages/blockberg%2Fmedia-symfony) | v1.0.0 | Yang | Blockberg Media for Symfony: the file manager behind your own firewall, voters,… |
| 2026-12-31 05:30:49 | [blockberg/media-yii3](https://www.nuget.org/packages/blockberg%2Fmedia-yii3) | v1.0.0 | Yang | Blockberg Media for Yii3: the file manager behind your own user, permissions, s… |
| 2026-12-31 05:55:10 | [abdullahrather/dbsnag](https://www.nuget.org/packages/abdullahrather%2Fdbsnag) | v0.4.0 | Abdullah Rather | Makes a test copy of a MySQL database with made-up people: finds the personal d… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
