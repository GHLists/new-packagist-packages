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

## Latest list — 2026-12-31 00:19 UTC

New packages created between 2026-12-30 23:20 UTC and 2026-12-31 00:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-31T00-19-14-504291Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-30 23:28:00 | [jdias95/laravel-asana](https://www.nuget.org/packages/jdias95%2Flaravel-asana) | v0.1.0 | Joshua Dias | A typed Laravel SDK for the Asana API, with webhooks, event feeds, file uploads… |
| 2026-12-30 23:33:02 | [polar/wp-hardening](https://www.nuget.org/packages/polar%2Fwp-hardening) | v0.1.0 | Victor Guerrero | A WordPress must-use plugin that closes the usual ways of listing users and gue… |
| 2026-12-31 00:03:54 | [survos/baku-bundle](https://www.nuget.org/packages/survos%2Fbaku-bundle) | 2.47.62 |  | Symfony integration for Baku, the warm headless Blender: survos_baku.yaml, outp… |
| 2026-12-31 00:03:55 | [survos/baku-contracts](https://www.nuget.org/packages/survos%2Fbaku-contracts) | 2.47.62 |  | Framework-free DTOs for Baku's session protocol: scene deltas, objects, cameras… |
| 2026-12-31 00:03:57 | [survos/baku](https://www.nuget.org/packages/survos%2Fbaku) | 2.47.62 |  | PHP client for Baku, the warm headless Blender: commands, live scene watching,… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
