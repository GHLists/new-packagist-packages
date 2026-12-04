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

## Latest list — 2026-12-04 03:19 UTC

New packages created between 2026-12-04 02:20 UTC and 2026-12-04 03:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-04T03-19-44-464023Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-04 02:39:23 | [oe2i/groy-package](https://www.nuget.org/packages/oe2i%2Fgroy-package) | v1.0.0 | Anthony Osawere; oe2i | Opinionated Laravel 13 package starter kit. |
| 2026-12-04 02:50:44 | [mavsan/orchid-attach2](https://www.nuget.org/packages/mavsan%2Forchid-attach2) | v1.0.0 | Maksim Klimenko | Attach2 field for Orchid Platform: multi-file attachments with deferred deletio… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
