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

## Latest list — 2026-12-25 18:21 UTC

New packages created between 2026-12-25 17:20 UTC and 2026-12-25 18:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-25T18-21-52-630356Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-25 17:22:02 | [uams-web/aether-multisite-identities](https://www.nuget.org/packages/uams-web%2Faether-multisite-identities) | v0.1.0 | UAMS Web Services; Josh Daugh… | Per-site identity globals, multisite tree helpers and logo tags for UAMS multis… |
| 2026-12-25 17:36:07 | [phalcon/crest-skeleton-cli](https://www.nuget.org/packages/phalcon%2Fcrest-skeleton-cli) | v2.1.0 |  | A Phalcon CLI project, made by crest new. |
| 2026-12-25 18:01:19 | [imamx95/creno-calendar](https://www.nuget.org/packages/imamx95%2Fcreno-calendar) | v0.1.0 | Imam MAASSOU | Month, week and day calendar for Symfony UX: drag and drop, no build step, no J… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
