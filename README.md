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

## Latest list — 2026-12-06 10:19 UTC

New packages created between 2026-12-06 09:19 UTC and 2026-12-06 10:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-06T10-19-21-107857Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-06 09:34:59 | [ekumanov/flarum-ext-side-threads](https://www.nuget.org/packages/ekumanov%2Fflarum-ext-side-threads) | v1.0.2 | ekumanov | Moves a member's replies into side threads, so the members who ignore them see… |
| 2026-12-06 09:45:04 | [yangweijie/laravel-zero-ffmpeg](https://www.nuget.org/packages/yangweijie%2Flaravel-zero-ffmpeg) | v9.1.0 | yangweijie | FFMpeg for Laravel Zero: transcode, HLS, DASH, frames, waveforms and more, tune… |
| 2026-12-06 10:00:55 | [openstudio/cms-bundle](https://www.nuget.org/packages/openstudio%2Fcms-bundle) | 1.0.0-alpha.2 |  | All-in-one CMS for Symfony applications: page tree, pages written from a brief… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
