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

## Latest list — 2026-12-25 19:20 UTC

New packages created between 2026-12-25 18:21 UTC and 2026-12-25 19:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-25T19-20-00-786244Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-25 18:23:11 | [vanchisto/php-testing](https://www.nuget.org/packages/vanchisto%2Fphp-testing) | 1.0.0 | Ivan Chistyakov | Vanchisto PHP Testing |
| 2026-12-25 18:46:24 | [uams-web/aether-scholarly](https://www.nuget.org/packages/uams-web%2Faether-scholarly) | v0.1.0 | UAMS Web Services; Josh Daugh… | A Statamic add-on that aggregates research publications and routes them to veri… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
