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

## Latest list — 2026-12-07 00:20 UTC

New packages created between 2026-12-06 23:21 UTC and 2026-12-07 00:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-07T00-20-36-072182Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-06 23:31:35 | [clouduxe/clouduxe-php](https://www.nuget.org/packages/clouduxe%2Fclouduxe-php) | v1.0.0 |  | The Clouduxe API for PHP: typed models, automatic idempotency keys and retries,… |
| 2026-12-07 00:12:22 | [kevinkaske/pooch](https://www.nuget.org/packages/kevinkaske%2Fpooch) | v1.0.0 | Kevin Kaske | A simple lightweight MVC PHP framework |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
