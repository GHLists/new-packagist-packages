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

## Latest list — 2026-12-23 11:21 UTC

New packages created between 2026-12-23 10:21 UTC and 2026-12-23 11:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-23T11-21-37-35623Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-23 10:32:28 | [phinor/chart](https://www.nuget.org/packages/phinor%2Fchart) | v0.1.0 |  | Draws line, area, bar, combination, variable-width bar and scatter charts as SV… |
| 2026-12-23 10:38:30 | [think-digital-agency/contao-auto-backup](https://www.nuget.org/packages/think-digital-agency%2Fcontao-auto-backup) | v1.0.0 | Think Digital Agency | Contao Auto Backup — creates a daily database backup without any configuration,… |
| 2026-12-23 10:40:04 | [markocupic/zugferd](https://www.nuget.org/packages/markocupic%2Fzugferd) | 1.0.0 | Marko Cupic | A lightweight and standards-compliant EN16931 (ZUGFeRD / Factur-X) invoice gene… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
