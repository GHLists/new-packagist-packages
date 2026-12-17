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

## Latest list — 2026-12-17 00:19 UTC

New packages created between 2026-12-16 23:22 UTC and 2026-12-17 00:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-17T00-19-16-745382Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-16 23:47:06 | [kariricode/query-filter](https://www.nuget.org/packages/kariricode%2Fquery-filter) | v1.0.0 | Walmir Silva | Filtering, sorting and paging for REST APIs on KaririCode: a policy of allowed… |
| 2026-12-16 23:55:32 | [opensuitemod/suitemod-filament-guidance](https://www.nuget.org/packages/opensuitemod%2Fsuitemod-filament-guidance) | v1.0.0 |  | Contextual help, guided tours, checklists and release notes for Filament panels. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
