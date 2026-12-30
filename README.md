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

## Latest list — 2026-12-30 10:18 UTC

New packages created between 2026-12-30 09:22 UTC and 2026-12-30 10:18 UTC.

[Full CSV](data/new-packagist-packages-2026-12-30T10-18-53-869883Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-30 09:26:13 | [diepxuan/laravel-catalog](https://www.nuget.org/packages/diepxuan%2Flaravel-catalog) | 4.5.9 | Tran Ngoc Duc | Catalog package for DXPanel |
| 2026-12-30 09:33:41 | [automatio/automatio_research](https://www.nuget.org/packages/automatio%2Fautomatio_research) | v1.0.0 | Automatio | Research the company behind a sender, look something up while you write, and pu… |
| 2026-12-30 09:48:07 | [trecenode/filament-drilldown-menu](https://www.nuget.org/packages/trecenode%2Ffilament-drilldown-menu) | 1.0.0 | 13Node | Drill-down sidebar navigation for Filament: open a section and see only its ite… |
| 2026-12-30 09:57:29 | [automatio/neos-automatio](https://www.nuget.org/packages/automatio%2Fneos-automatio) | v1.0.0 | Automatio | A research module for the Neos backend: ask a question, draft or check a text,… |
| 2026-12-30 10:00:43 | [omniphp/query-builder](https://www.nuget.org/packages/omniphp%2Fquery-builder) | v1.0.0 |  | Standalone PDO query builder for SQLite, MySQL and PostgreSQL |
| 2026-12-30 10:10:44 | [kiltau/history](https://www.nuget.org/packages/kiltau%2Fhistory) | v1.0.0 | Dmitrij Kiltau | Backend module that shows who changed what on the live site |
| 2026-12-30 10:16:00 | [mirror-and-mountain/meros-shop](https://www.nuget.org/packages/mirror-and-mountain%2Fmeros-shop) | v1.0.0-beta.1 | tmw-mm | Commerce for Meros-powered WordPress sites. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
