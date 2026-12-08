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

## Latest list — 2026-12-08 13:22 UTC

New packages created between 2026-12-08 12:20 UTC and 2026-12-08 13:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-08T13-22-13-036335Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-08 12:32:58 | [nonini/icingaweb2](https://www.nuget.org/packages/nonini%2Ficingaweb2) | v0.12.0 |  | Helpers and glue for Icinga Web 2 |
| 2026-12-08 12:43:46 | [mago-assistant/magento2-vies](https://www.nuget.org/packages/mago-assistant%2Fmagento2-vies) | v1.0.0 |  | Mago Assistant add-on: validate an EU VAT number through VIES |
| 2026-12-08 12:57:54 | [mago-assistant/magento2-kvk](https://www.nuget.org/packages/mago-assistant%2Fmagento2-kvk) | 1.0.0 |  | Mago Assistant skill: industry (SBI), legal form and status of a Dutch company… |
| 2026-12-08 12:59:00 | [awit/slightlycoloredbackend](https://www.nuget.org/packages/awit%2Fslightlycoloredbackend) | v0.8.0 | Andreas Werner | Slightly Colored Backend - Individual accent colors for backend module icons an… |
| 2026-12-08 13:03:26 | [wplekhak/laravel](https://www.nuget.org/packages/wplekhak%2Flaravel) | v1.0.0 | Tech Bato Pvt. Ltd. | Publish WPLekhak articles to any Laravel website: one install command finds you… |
| 2026-12-08 13:15:27 | [survos/slugline](https://www.nuget.org/packages/survos%2Fslugline) | 2.47.8 |  | Annotated Fountain screenplays: parse, write and lint [[key=value]] notes again… |
| 2026-12-08 13:15:29 | [survos/slugline-bundle](https://www.nuget.org/packages/survos%2Fslugline-bundle) | 2.47.8 |  | Symfony UX Twig components that render annotated Fountain scripts (survos/slugl… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
