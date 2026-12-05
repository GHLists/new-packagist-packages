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

## Latest list — 2026-12-05 16:19 UTC

New packages created between 2026-12-05 15:20 UTC and 2026-12-05 16:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-05T16-19-52-247283Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-05 15:23:08 | [stougeiro/base-contract](https://www.nuget.org/packages/stougeiro%2Fbase-contract) | v0.1.0 | stougeiro | Runtime-agnostic contracts and abstract bases for modular HTTP applications. |
| 2026-12-05 15:39:33 | [shoofai/shoofai](https://www.nuget.org/packages/shoofai%2Fshoofai) | v1.0.0 | Shoof AI | The official PHP client for the Shoof AI API: AI search, answers and recommenda… |
| 2026-12-05 16:13:12 | [tapp/filament-mail-builder](https://www.nuget.org/packages/tapp%2Ffilament-mail-builder) | v0.1.0 | Tapp Network | Filament email template builder with structured blocks, Laravel mail sending, a… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
