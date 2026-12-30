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

## Latest list — 2026-12-30 01:23 UTC

New packages created between 2026-12-30 00:20 UTC and 2026-12-30 01:23 UTC.

[Full CSV](data/new-packagist-packages-2026-12-30T01-23-25-316168Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-30 00:21:39 | [infrangible/m2-order-cleanup](https://www.nuget.org/packages/infrangible%2Fm2-order-cleanup) | 1.0.0 | Andreas Knollmann | Anonymizes or deletes old orders after a set time, for data protection. |
| 2026-12-30 00:27:45 | [jaggx/docx-processor](https://www.nuget.org/packages/jaggx%2Fdocx-processor) | v0.1.0 |  | Create Word documents from templates in PHP by filling in placeholders. |
| 2026-12-30 00:36:11 | [sunnysideup/composer-audit-alert](https://www.nuget.org/packages/sunnysideup%2Fcomposer-audit-alert) | 1.1.0 | Nicolaas Thiemen Francken | Checks installed Composer packages for known vulnerabilities and alerts you on… |
| 2026-12-30 00:40:11 | [diepxuan/laravel-catalog](https://www.nuget.org/packages/diepxuan%2Flaravel-catalog) | 4.3.7 | Tran Ngoc Duc | Catalog package for DXPanel |
| 2026-12-30 00:44:51 | [monkeyscloud/monkeyslegion-rector](https://www.nuget.org/packages/monkeyscloud%2Fmonkeyslegion-rector) | 1.0.0 |  | Opt-in Rector migrations for MonkeysLegion 2.x applications |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
