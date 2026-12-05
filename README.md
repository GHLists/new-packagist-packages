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

## Latest list — 2026-12-05 10:20 UTC

New packages created between 2026-12-05 09:22 UTC and 2026-12-05 10:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-05T10-20-43-634962Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-05 09:48:21 | [monstm/starkit-laravel](https://www.nuget.org/packages/monstm%2Fstarkit-laravel) | 1.0.0 |  | Starkit admin dashboard template for Laravel applications. |
| 2026-12-05 10:15:26 | [tearoom1/kirby-altcha](https://www.nuget.org/packages/tearoom1%2Fkirby-altcha) | 0.1.0 | Mathis Koblin | Self-hosted ALTCHA spam protection for Kirby forms: proof of work instead of pu… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
