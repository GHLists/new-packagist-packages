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

## Latest list — 2026-11-28 19:21 UTC

New packages created between 2026-11-28 18:19 UTC and 2026-11-28 19:21 UTC.

[Full CSV](data/new-packagist-packages-2026-11-28T19-21-59-928128Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-28 18:30:34 | [egensolve/calls](https://www.nuget.org/packages/egensolve%2Fcalls) | 0.2.0 |  | Trusted-backend PHP client for Egensolve Calls |
| 2026-11-28 18:37:34 | [infrangible/m2-catalog-filter-advanced](https://www.nuget.org/packages/infrangible%2Fm2-catalog-filter-advanced) | 2.0.0 | Andreas Knollmann | Lets shoppers select several values of one layered navigation filter at once, s… |
| 2026-11-28 18:57:07 | [crom/cli](https://www.nuget.org/packages/crom%2Fcli) | v1.0.1 | Cedric Chetty | Crom CLI — create new Crom sites (like `crom new my-site`). |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
