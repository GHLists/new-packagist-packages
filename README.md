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

## Latest list — 2026-12-07 01:19 UTC

New packages created between 2026-12-07 00:20 UTC and 2026-12-07 01:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-07T01-19-40-496693Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-07 00:21:05 | [marjuanm/phpexcel-legacy](https://www.nuget.org/packages/marjuanm%2Fphpexcel-legacy) | V0.1.1 | marjuanm; Maarten Balliauw; M… | PHPExcel Legacy - Fork maintained for PHP 8+ compatibility |
| 2026-12-07 00:42:35 | [kariricode/orm](https://www.nuget.org/packages/kariricode%2Form) | v5.0.0 |  | KaririCode ORM — PHP 8.4 Data Mapper: readonly entities, Unit of Work with opti… |
| 2026-12-07 01:02:58 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.82.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |
| 2026-12-07 01:04:24 | [kariricode/normalizer](https://www.nuget.org/packages/kariricode%2Fnormalizer) | v3.2.0 | Walmir Silva | Bidirectional normalization for PHP 8.4: 17 rules that write dates, enums, UUID… |
| 2026-12-07 01:05:10 | [zenithcms/zenith](https://www.nuget.org/packages/zenithcms%2Fzenith) | v0.1.0 | Subhash | Zenith CMS: an open-source content management system built on ZiraPHP, with the… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
