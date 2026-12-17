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

## Latest list — 2026-12-17 17:22 UTC

New packages created between 2026-12-17 16:19 UTC and 2026-12-17 17:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-17T17-22-04-277524Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-17 16:32:17 | [ovvio/http-client](https://www.nuget.org/packages/ovvio%2Fhttp-client) | v1.0.0 | Nazir Khusnutdinov | Provides powerful methods to fetch HTTP resources synchronously or asynchronous… |
| 2026-12-17 16:43:43 | [easybdit/easybkash](https://www.nuget.org/packages/easybdit%2Feasybkash) | v1.0.1 |  | bKash payment gateway for Laravel: PGW tokenized checkout (Regular Checkout URL… |
| 2026-12-17 17:04:43 | [skeeks/cms-ceramic3d](https://www.nuget.org/packages/skeeks%2Fcms-ceramic3d) | 1.0.0 | Semenov Alexander | Готовые проекты из галереи Ceramic3D на сайте магазина SkeekS CMS: синхронизаци… |
| 2026-12-17 17:07:26 | [helloswish/craft-template-selector](https://www.nuget.org/packages/helloswish%2Fcraft-template-selector) | 6.0.0 | Swish Digital | A fieldtype that allows you to select a template from a dropdown. Compatible wi… |
| 2026-12-17 17:17:25 | [graupl/core](https://www.nuget.org/packages/graupl%2Fcore) | v1.0.0-beta.63 | Nick Milton | The core module of Graupl, providing essential styles and utilities. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
