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

## Latest list — 2026-12-13 10:20 UTC

New packages created between 2026-12-13 09:20 UTC and 2026-12-13 10:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-13T10-20-04-31279Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-13 09:24:14 | [qahnaarln/laravel-contract-lens](https://www.nuget.org/packages/qahnaarln%2Flaravel-contract-lens) | v1.0.0 |  | Static Laravel contracts with HTTP test verification |
| 2026-12-13 09:56:37 | [alkinbg/novora-user-center-bundle](https://www.nuget.org/packages/alkinbg%2Fnovora-user-center-bundle) | v1.0.0 | ChatGPT (OpenAI); Alkin | A configurable user administration center for existing Symfony applications. |
| 2026-12-13 09:58:31 | [opensend/laravel](https://www.nuget.org/packages/opensend%2Flaravel) | v1.0.0 | OpenSend | OpenSend for Laravel: send your application's mail through OpenSend, call the A… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
