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

## Latest list — 2026-12-04 16:20 UTC

New packages created between 2026-12-04 15:21 UTC and 2026-12-04 16:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-04T16-20-31-091765Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-04 15:26:39 | [rumenx/php-langid](https://www.nuget.org/packages/rumenx%2Fphp-langid) | v0.1.0 | Rumen Damyanov | Detect the main language of a text, or return a percentage split when the resul… |
| 2026-12-04 15:42:32 | [elkuku/doctrine-mermaid-bundle](https://www.nuget.org/packages/elkuku%2Fdoctrine-mermaid-bundle) | v1.0.0 | Nikolai Plath | Generate a Mermaid ER diagram from your Doctrine entities, ready for GitHub mar… |
| 2026-12-04 15:47:22 | [klsoft/yii3-cms-admin-bootstrap5](https://www.nuget.org/packages/klsoft%2Fyii3-cms-admin-bootstrap5) | 1.0.0 |  | This package provides the administrative part of the Yii3 CMS, which is built u… |
| 2026-12-04 16:07:08 | [nedarta/yii2-translated-behavior](https://www.nuget.org/packages/nedarta%2Fyii2-translated-behavior) | v1.4.0 | Edgars Karlsons | This extension allows you to quickly and simple enough to add translations for… |
| 2026-12-04 16:10:29 | [cairophp/laravel](https://www.nuget.org/packages/cairophp%2Flaravel) | v0.1.0 |  | Laravel on the Cairo application server |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
