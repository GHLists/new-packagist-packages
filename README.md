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

## Latest list — 2026-12-07 14:20 UTC

New packages created between 2026-12-07 13:19 UTC and 2026-12-07 14:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-07T14-20-55-651147Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-07 13:34:07 | [nn-framework/nn-framework](https://www.nuget.org/packages/nn-framework%2Fnn-framework) | v1.0.0 |  | Lightweight neural network framework for PHP |
| 2026-12-07 13:49:43 | [klsoft/yii3-cms-site-bootstrap5](https://www.nuget.org/packages/klsoft%2Fyii3-cms-site-bootstrap5) | 1.0.0 |  | The package provides a website built using the Bootstrap 5 framework and manage… |
| 2026-12-07 14:12:26 | [stockwerk2/craft-site-inventory](https://www.nuget.org/packages/stockwerk2%2Fcraft-site-inventory) | 1.0.0 | Stockwerk2 | Craft CMS 3, 4 and 5: registers the site with a receiving service, proves its d… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
