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

## Latest list — 2026-12-18 10:19 UTC

New packages created between 2026-12-18 09:21 UTC and 2026-12-18 10:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-18T10-19-08-478543Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-18 09:25:42 | [robin6750/laravel-conductor](https://www.nuget.org/packages/robin6750%2Flaravel-conductor) | v1.1.0 |  | Profile-based Laravel Redis queue routing, ordered jobs and a worker dashboard |
| 2026-12-18 09:28:39 | [iconify-set/biskit](https://www.nuget.org/packages/iconify-set%2Fbiskit) | 2.2.571 |  | Biskit from Iconify: a PHP enum of every icon name, plus the set's Iconify JSON… |
| 2026-12-18 09:37:46 | [iconify-set/nodo](https://www.nuget.org/packages/iconify-set%2Fnodo) | 2.2.571 |  | Nodo Icons from Iconify: a PHP enum of every icon name, plus the set's Iconify… |
| 2026-12-18 09:39:00 | [iconify-set/pikaicons](https://www.nuget.org/packages/iconify-set%2Fpikaicons) | 2.2.571 |  | Pikaicons from Iconify: a PHP enum of every icon name, plus the set's Iconify J… |
| 2026-12-18 09:56:06 | [sooquna/sdk](https://www.nuget.org/packages/sooquna%2Fsdk) | v0.1.0 |  | Build Sooquna apps in PHP: the Admin API (GraphQL and REST), install, webhooks,… |
| 2026-12-18 10:17:59 | [humaninitiative/yii2-graph-mailer](https://www.nuget.org/packages/humaninitiative%2Fyii2-graph-mailer) | v1.0.0 | Muhamad Arifin | A Yii2 component to send emails using Microsoft Graph Mailer. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
