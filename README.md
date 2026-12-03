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

## Latest list — 2026-12-03 17:19 UTC

New packages created between 2026-12-03 16:23 UTC and 2026-12-03 17:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-03T17-19-56-428121Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-03 16:41:43 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.72.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |
| 2026-12-03 17:00:19 | [rubenjisan/jisancommandbuilder](https://www.nuget.org/packages/rubenjisan%2Fjisancommandbuilder) | v0.1.2 | RubenJisan | Libreria para crear comandos con subcomandos de forma rapida |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
