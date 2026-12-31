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

## Latest list — 2026-12-31 16:21 UTC

New packages created between 2026-12-31 15:22 UTC and 2026-12-31 16:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-31T16-21-53-498667Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-31 15:24:05 | [diepxuan/laravel-catalog](https://www.nuget.org/packages/diepxuan%2Flaravel-catalog) | 5.1.9 | Tran Ngoc Duc | Catalog package for DXPanel |
| 2026-12-31 15:28:19 | [appsocom/guard](https://www.nuget.org/packages/appsocom%2Fguard) | v0.1.0 |  | Sends what a PHP or Laravel app sees to Appsocom Guard, which looks for attacks. |
| 2026-12-31 15:38:54 | [baylox/workflow-history-bundle](https://www.nuget.org/packages/baylox%2Fworkflow-history-bundle) | v0.1.0 | Joris (Baylox) | Records every symfony/workflow transition in an append-only, hash-chained histo… |
| 2026-12-31 15:42:42 | [forumwright/planner](https://www.nuget.org/packages/forumwright%2Fplanner) | 0.1.0 | Forumwright | Members say what they’d like to see, others say “I want this, too”, and you say… |
| 2026-12-31 15:53:23 | [ehsanneslami/jalali-calendar](https://www.nuget.org/packages/ehsanneslami%2Fjalali-calendar) | v0.1.0 |  | Official PHP client for the PNLdev Jalali Calendar API |
| 2026-12-31 15:56:31 | [adachsoft/project-metrics-dependencies](https://www.nuget.org/packages/adachsoft%2Fproject-metrics-dependencies) | v0.1.0 | Arkadiusz Adach | PHP dependency metrics for adachsoft/project-metrics: class and module cycles,… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
