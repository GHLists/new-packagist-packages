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

## Latest list — 2026-12-29 22:20 UTC

New packages created between 2026-12-29 21:19 UTC and 2026-12-29 22:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-29T22-20-38-458386Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-29 21:31:04 | [nevue/craft-nevue](https://www.nuget.org/packages/nevue%2Fcraft-nevue) | 1.0.0 | Nevue | Nevue web analytics for Craft CMS. See which post, ad, search or AI assistant b… |
| 2026-12-29 21:33:38 | [stage/plugin](https://www.nuget.org/packages/stage%2Fplugin) | v2.0.0 | Salvador Baqués | Plugin management and loading utilities for Stage. |
| 2026-12-29 21:44:44 | [infrangible/m2-google-product-feed](https://www.nuget.org/packages/infrangible%2Fm2-google-product-feed) | 1.0.0 | Andreas Knollmann | Writes the products of the shop as product feed for the Google Merchant Center,… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
