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

## Latest list — 2026-12-07 17:20 UTC

New packages created between 2026-12-07 16:20 UTC and 2026-12-07 17:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-07T17-20-16-416047Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-07 16:23:19 | [nguyenthuan2412/ryu-router](https://www.nuget.org/packages/nguyenthuan2412%2Fryu-router) | v1.0.0 | nguyenthuan2412 | The fastest compiled HTTP router for PHP: routes are generated into native PHP… |
| 2026-12-07 16:24:31 | [adachsoft/workflow-step-notification](https://www.nuget.org/packages/adachsoft%2Fworkflow-step-notification) | v0.1.0 | Arkadiusz Adach | A workflow step that dispatches notifications through an application-provided d… |
| 2026-12-07 16:26:41 | [compressor-app/compressor-php](https://www.nuget.org/packages/compressor-app%2Fcompressor-php) | v0.1.0 | Compressor | Official PHP SDK for the Compressor API: compress, convert and resize images, v… |
| 2026-12-07 16:26:50 | [compressor-app/compressor-laravel](https://www.nuget.org/packages/compressor-app%2Fcompressor-laravel) | v0.1.0 | Compressor | Official Laravel package for the Compressor API: compress, convert and resize i… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
