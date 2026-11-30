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

## Latest list — 2026-11-30 14:20 UTC

New packages created between 2026-11-30 13:19 UTC and 2026-11-30 14:20 UTC.

[Full CSV](data/new-packagist-packages-2026-11-30T14-20-42-036627Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-30 13:23:48 | [butter/atlas](https://www.nuget.org/packages/butter%2Fatlas) | v0.1.0 | Jasper Tey | Unsupported, experimental, pre-1.0 PHP client for API Butter's PDF and Data API… |
| 2026-11-30 13:56:32 | [abdulkadir/seo-manager](https://www.nuget.org/packages/abdulkadir%2Fseo-manager) | 1.0.1 | Abdulkadir Agoliya | All-in-one SEO Manager for Craft CMS 6. Complete metadata management, high-perf… |
| 2026-11-30 14:08:59 | [sleak/support](https://www.nuget.org/packages/sleak%2Fsupport) | v1.0.0 | Adam Alexandersson | Shared utilities for the Sleak theme: attribute, class, and inline-style factor… |
| 2026-11-30 14:09:00 | [sleak/gutenberg](https://www.nuget.org/packages/sleak%2Fgutenberg) | v1.0.0 | Adam Alexandersson | Block discovery, the editor host, and make:block for the Sleak theme. |
| 2026-11-30 14:09:06 | [sleak/query](https://www.nuget.org/packages/sleak%2Fquery) | v1.0.1 | Adam Alexandersson | WordPress post and term entities, query builders, and flat registration discove… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
