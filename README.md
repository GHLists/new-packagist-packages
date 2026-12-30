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

## Latest list — 2026-12-30 14:19 UTC

New packages created between 2026-12-30 13:20 UTC and 2026-12-30 14:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-30T14-19-57-586399Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-30 13:27:54 | [diepxuan/laravel-catalog](https://www.nuget.org/packages/diepxuan%2Flaravel-catalog) | 4.6.9 | Tran Ngoc Duc | Catalog package for DXPanel |
| 2026-12-30 13:30:44 | [mel/modular-installer](https://www.nuget.org/packages/mel%2Fmodular-installer) | v1.2.0 | Rommel Ramos | A Laravel package for building modular monolith applications with Artisan comma… |
| 2026-12-30 13:38:23 | [stijnhau/legal-bundle](https://www.nuget.org/packages/stijnhau%2Flegal-bundle) | v0.1.1 |  | Legal pages for Symfony apps: terms, privacy, cookie and refund policies with d… |
| 2026-12-30 13:39:58 | [abdu1hanan/relay](https://www.nuget.org/packages/abdu1hanan%2Frelay) | v1.0.0 |  | Standalone, portable Slack-style internal messaging package for Laravel applica… |
| 2026-12-30 14:16:48 | [infrangible/m2-checkout-agreement](https://www.nuget.org/packages/infrangible%2Fm2-checkout-agreement) | 1.0.0 | Andreas Knollmann | Optional agreements in the checkout, for example for review requests, with the… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
