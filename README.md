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

## Latest list — 2026-12-16 05:21 UTC

New packages created between 2026-12-16 04:21 UTC and 2026-12-16 05:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-16T05-21-21-570755Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-16 04:22:35 | [noxem/noxem](https://www.nuget.org/packages/noxem%2Fnoxem) | v0.1.0 |  | Rastreamento de erros da Noxem para PHP e Laravel |
| 2026-12-16 05:16:57 | [freeframework/core-service-kernel](https://www.nuget.org/packages/freeframework%2Fcore-service-kernel) | v1.0.01 | Aleksey Anikeev | The main framework configuration and time data management service with support… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
