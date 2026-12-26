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

## Latest list — 2026-12-26 03:22 UTC

New packages created between 2026-12-26 02:23 UTC and 2026-12-26 03:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-26T03-22-51-899268Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-26 02:32:38 | [0builddotdev/u](https://www.nuget.org/packages/0builddotdev%2Fu) | v0.1.0 |  | 0build utility shorthand compiler and web component cls/stl formatter |
| 2026-12-26 02:33:16 | [0builddotdev/ztml](https://www.nuget.org/packages/0builddotdev%2Fztml) | v0.4.0 |  | HTML templates that give the same output in every language |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
