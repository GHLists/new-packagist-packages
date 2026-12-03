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

## Latest list — 2026-12-03 04:20 UTC

New packages created between 2026-12-03 03:21 UTC and 2026-12-03 04:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-03T04-20-04-840032Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-03 03:51:34 | [relay-php/relay](https://www.nuget.org/packages/relay-php%2Frelay) | v1.10.0 |  | Framework-agnostic LLM framework for PHP — one AI facade for DeepSeek/Qwen/Clau… |
| 2026-12-03 03:56:00 | [alibabacloud/dataphin-public-20261130](https://www.nuget.org/packages/alibabacloud%2Fdataphin-public-20261130) | 1.0.0 | Alibaba Cloud SDK | Alibaba Cloud dataphin-public (20261130) SDK Library for PHP |
| 2026-12-03 04:06:57 | [travelbrisk/connect-laravel](https://www.nuget.org/packages/travelbrisk%2Fconnect-laravel) | v1.0.0 | TravelBrisk | Laravel client for the TravelBrisk Connect API |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
