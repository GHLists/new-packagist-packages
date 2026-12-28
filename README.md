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

## Latest list — 2026-12-28 15:21 UTC

New packages created between 2026-12-28 14:22 UTC and 2026-12-28 15:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-28T15-21-53-399443Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-28 14:25:02 | [quodlex/lexlegis](https://www.nuget.org/packages/quodlex%2Flexlegis) | v1.0.0 | Mystery Digital Limited | Search for call sequences that break the rules of your application. |
| 2026-12-28 15:02:33 | [thefrosty/wp-disable-users](https://www.nuget.org/packages/thefrosty%2Fwp-disable-users) | 1.0.0 | Austin Passy | Disable WordPress accounts without deleting them: no logins, sessions, applicat… |
| 2026-12-28 15:02:41 | [sec/co-create-element](https://www.nuget.org/packages/sec%2Fco-create-element) | 1.0.3 | Stefan Eik Christiansen | Minimal CMS markup and a Twig content element. |
| 2026-12-28 15:10:06 | [gllhub/portfolio](https://www.nuget.org/packages/gllhub%2Fportfolio) | v1.0.0 |  | Content types for a personal portfolio on gllHub: project, idea, article, page,… |
| 2026-12-28 15:10:09 | [gllhub/medium](https://www.nuget.org/packages/gllhub%2Fmedium) | v1.0.0 |  | Brings a Medium author's articles into gllHub, from their RSS feed. |
| 2026-12-28 15:10:13 | [gllhub/json-resume](https://www.nuget.org/packages/gllhub%2Fjson-resume) | v1.0.0 |  | Brings a CV into gllHub from a JSON Resume file. |
| 2026-12-28 15:11:23 | [tryhackx/flarum-advanced-pages](https://www.nuget.org/packages/tryhackx%2Fflarum-advanced-pages) | 2.8.4 | TryHackX | Pages of your own: Markdown, BBCode, plain text, HTML, PHP and redirects, in a… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
