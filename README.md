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

## Latest list — 2026-12-10 05:19 UTC

New packages created between 2026-12-10 04:18 UTC and 2026-12-10 05:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-10T05-19-46-991425Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-10 04:32:14 | [kusikusicms/api](https://www.nuget.org/packages/kusikusicms%2Fapi) | v13.4.0 |  | Versioned JSON API for KusikusiCMS: token and SPA auth, entities, capabilities… |
| 2026-12-10 04:38:47 | [newgeode/detectagent](https://www.nuget.org/packages/newgeode%2Fdetectagent) | 1.0.0 | New Geode | User-Agent detection package for Laravel to detect OS, bots, clients, browsers,… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
