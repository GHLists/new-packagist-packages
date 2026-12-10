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

## Latest list — 2026-12-10 23:20 UTC

New packages created between 2026-12-10 22:20 UTC and 2026-12-10 23:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-10T23-20-39-137818Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-10 22:37:14 | [tkotosz/turnout-pipeline](https://www.nuget.org/packages/tkotosz%2Fturnout-pipeline) | 0.1.0 |  | Typed two-track pipelines for PHP: values on one track, domain errors on the ot… |
| 2026-12-10 22:50:41 | [luigisbox/luigisbox-ai-magento2](https://www.nuget.org/packages/luigisbox%2Fluigisbox-ai-magento2) | 0.1.0 |  | Luigi's Box AI integration for Magento 2: keeps the Luigi's Box catalog in sync… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
