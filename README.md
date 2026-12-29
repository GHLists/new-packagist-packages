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

## Latest list — 2026-12-29 19:21 UTC

New packages created between 2026-12-29 18:19 UTC and 2026-12-29 19:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-29T19-21-36-596826Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-29 18:21:54 | [pdmfc/filament-ai-filters](https://www.nuget.org/packages/pdmfc%2Ffilament-ai-filters) | v1.0.0 | João Mendonça | Filter Filament tables by describing what you are looking for. AI fills in the… |
| 2026-12-29 18:43:05 | [simple-scripts/minimalcommands](https://www.nuget.org/packages/simple-scripts%2Fminimalcommands) | v1.0.0 | Simple Scripts | Show, and optionally allow, only approved Artisan commands. |
| 2026-12-29 18:47:17 | [ufriends/sdk](https://www.nuget.org/packages/ufriends%2Fsdk) | v1.0.0 | Ufriends IT | Official PHP & Laravel SDK for Ufriends Developer API v1 (Nigerian VTU, Cheap D… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
