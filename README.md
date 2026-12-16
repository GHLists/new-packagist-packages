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

## Latest list — 2026-12-16 04:21 UTC

New packages created between 2026-12-16 03:21 UTC and 2026-12-16 04:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-16T04-21-46-540296Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-16 03:50:44 | [se7enxweb/exponential-graphql](https://www.nuget.org/packages/se7enxweb%2Fexponential-graphql) | 1.0.0 | Exponential Foundation and 7x | Brings the GraphQL library of Exponential's headless API (webonyx/graphql-php 1… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
