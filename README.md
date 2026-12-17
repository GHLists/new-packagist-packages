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

## Latest list — 2026-12-17 21:20 UTC

New packages created between 2026-12-17 20:21 UTC and 2026-12-17 21:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-17T21-20-20-676527Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-17 20:24:58 | [purmali/extension-inspector](https://www.nuget.org/packages/purmali%2Fextension-inspector) | v0.0.1 |  | Reads a Purmali extension package statically and reports what it adds, without… |
| 2026-12-17 20:25:12 | [grigorevroman/test](https://www.nuget.org/packages/grigorevroman%2Ftest) | v1.0.0 |  | Тест |
| 2026-12-17 20:27:53 | [fof/pinned-posts](https://www.nuget.org/packages/fof%2Fpinned-posts) | 1.0.1 | IanM | Pin posts to the top of a discussion, right below the first post |
| 2026-12-17 20:27:57 | [adachsoft/plugin-installer-symfony-bundle](https://www.nuget.org/packages/adachsoft%2Fplugin-installer-symfony-bundle) | v0.1.0 | Arkadiusz Adach | Symfony bundle integrating adachsoft/plugin-installer: HTTP API for plugin pack… |
| 2026-12-17 20:33:51 | [clancats/sediment-monolog](https://www.nuget.org/packages/clancats%2Fsediment-monolog) | v0.1.0 |  | Monolog 2 and 3 for the sediment log server: a batched, gzipped, retried and de… |
| 2026-12-17 20:35:41 | [alnaggar/laravel-scoped-translations](https://www.nuget.org/packages/alnaggar%2Flaravel-scoped-translations) | v1.0.0 | Ahmad Muhammad Rashad | Organize Laravel translations by class and generate language files for individu… |
| 2026-12-17 20:47:44 | [mage2expert/hyva-compat-ajax-search](https://www.nuget.org/packages/mage2expert%2Fhyva-compat-ajax-search) | 1.0.0 | Magento Expert | Hyvä Theme compatibility module for Mage2Expert Ajax Search Autocomplete (mage2… |
| 2026-12-17 20:58:58 | [vimatech/laravel-comments](https://www.nuget.org/packages/vimatech%2Flaravel-comments) | v1.0.0 | Adel Zemzemi | Comments and internal notes on any Eloquent model. Internal by default, optiona… |
| 2026-12-17 21:02:27 | [jurisens/sdk-php](https://www.nuget.org/packages/jurisens%2Fsdk-php) | v0.2.35 |  | Typed REST client for French law |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
