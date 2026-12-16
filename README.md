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

## Latest list — 2026-12-16 20:22 UTC

New packages created between 2026-12-16 19:19 UTC and 2026-12-16 20:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-16T20-22-05-002548Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-16 19:33:40 | [trademinator/profit](https://www.nuget.org/packages/trademinator%2Fprofit) | v0.1.0-alpha1 |  | Strict LIFO accounting contract for Trademinator profit calculations. |
| 2026-12-16 19:37:33 | [aetherframe/php](https://www.nuget.org/packages/aetherframe%2Fphp) | 1.0.0 |  | create aetherframe embeds from php through a PSR-18 http client. |
| 2026-12-16 19:54:38 | [adachsoft/codegen-api-model](https://www.nuget.org/packages/adachsoft%2Fcodegen-api-model) | v0.1.0 | Arkadiusz Adach | Reads and validates API model definitions for code generation. |
| 2026-12-16 20:03:04 | [octoleo/joomchecker](https://www.nuget.org/packages/octoleo%2Fjoomchecker) | v1.0.0 |  | Check Joomla extensions and installation packages with JED and JCB rules in PHP… |
| 2026-12-16 20:07:21 | [fabricemud/laravel-starter-kit](https://www.nuget.org/packages/fabricemud%2Flaravel-starter-kit) | 1.0.0 |  | The skeleton application for the Laravel framework. |
| 2026-12-16 20:11:12 | [orchid/orchid](https://www.nuget.org/packages/orchid%2Forchid) | v1 | tabuna |  |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
