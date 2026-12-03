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

## Latest list — 2026-12-03 09:22 UTC

New packages created between 2026-12-03 08:23 UTC and 2026-12-03 09:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-03T09-22-42-195248Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-03 08:30:58 | [klsoft/yii3-cms-site-bootstrap5](https://www.nuget.org/packages/klsoft%2Fyii3-cms-site-bootstrap5) | 1.0.0 |  | The package provides a website built using the Bootstrap 5 framework and manage… |
| 2026-12-03 08:40:00 | [coldtrick/editoria11y](https://www.nuget.org/packages/coldtrick%2Feditoria11y) | v1.0 |  | Editoria11y implementation for Elgg |
| 2026-12-03 08:40:50 | [eugene-erg/http-provider-icu-i18n-translator](https://www.nuget.org/packages/eugene-erg%2Fhttp-provider-icu-i18n-translator) | 1.0.0 |  | What the HTTP translation providers of eugene-erg/icu-i18n-translator share: a… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
