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

## Latest list — 2026-12-21 21:21 UTC

New packages created between 2026-12-21 20:19 UTC and 2026-12-21 21:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-21T21-21-07-930217Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-21 20:44:10 | [sunnysideup/security-basics](https://www.nuget.org/packages/sunnysideup%2Fsecurity-basics) | 1.0.0 | Nicolaas Thiemen Francken | Sensible security defaults for Silverstripe: password strength, forced SSL, str… |
| 2026-12-21 21:11:33 | [wilycode/mapper](https://www.nuget.org/packages/wilycode%2Fmapper) | v0.1.0 | Simon Piter | Reusable mapper classes for converting arrays and objects into typed PHP DTOs. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
