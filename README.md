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

## Latest list — 2026-12-18 23:22 UTC

New packages created between 2026-12-18 22:20 UTC and 2026-12-18 23:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-18T23-22-21-457753Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-18 22:46:58 | [hstywn/php-resi](https://www.nuget.org/packages/hstywn%2Fphp-resi) | v1.0.0 |  | Track Indonesian parcel deliveries through cekresi.com. |
| 2026-12-18 22:48:41 | [eaafixpack/storefront-accessibility-consent-checker](https://www.nuget.org/packages/eaafixpack%2Fstorefront-accessibility-consent-checker) | v1.0.0 | Alexey Pavlov | WordPress plugin to check public storefront pages for WCAG 2.2 AA accessibility… |
| 2026-12-18 22:58:54 | [gistplatform/gist-api](https://www.nuget.org/packages/gistplatform%2Fgist-api) | v1.0.0 |  | Official PHP client for the Gist public API |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
