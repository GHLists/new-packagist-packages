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

## Latest list — 2026-12-25 16:21 UTC

New packages created between 2026-12-25 15:19 UTC and 2026-12-25 16:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-25T16-21-03-320294Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-25 15:24:40 | [uams-web/aether-faqs](https://www.nuget.org/packages/uams-web%2Faether-faqs) | v0.1.0 | UAMS Web Services; Josh Daugh… | A global FAQ library for Statamic, with page-level curation. |
| 2026-12-25 15:47:23 | [amjadiqbal/filament-merge-duplicates](https://www.nuget.org/packages/amjadiqbal%2Ffilament-merge-duplicates) | v1.0.0 | Amjad Iqbal | Find and merge duplicate records in Filament 4 and 5: exact and fuzzy matching,… |
| 2026-12-25 15:54:00 | [halogen/halogen](https://www.nuget.org/packages/halogen%2Fhalogen) | v0.7.0 |  | Open-source admin panels for Laravel. |
| 2026-12-25 15:57:55 | [9hz-xyz/flarum-9hz-xyz](https://www.nuget.org/packages/9hz-xyz%2Fflarum-9hz-xyz) | v1.0.1 |  | 9号站内容流扩展，提供首页信息流、发帖增强和讨论体验优化。 |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
