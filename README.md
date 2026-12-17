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

## Latest list — 2026-12-17 07:22 UTC

New packages created between 2026-12-17 06:21 UTC and 2026-12-17 07:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-17T07-22-34-075607Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-17 06:25:48 | [psr-components/http-message](https://www.nuget.org/packages/psr-components%2Fhttp-message) | 0.3.0 |  | A fast, strictly validated PSR-7 implementation for PHP 8.5, with immutable mes… |
| 2026-12-17 07:11:14 | [psr-components/http-factory](https://www.nuget.org/packages/psr-components%2Fhttp-factory) | 0.3.0 |  | PSR-17 HTTP factories for PHP 8.5, building psr-components/http-message objects. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
