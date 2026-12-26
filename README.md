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

## Latest list — 2026-12-26 16:20 UTC

New packages created between 2026-12-26 15:20 UTC and 2026-12-26 16:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-26T16-20-35-492592Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-26 15:24:56 | [tryhackx/flarum-magnet-link](https://www.nuget.org/packages/tryhackx%2Fflarum-magnet-link) | 2.12.1 | TryHackX | Magnet links for Flarum: a card with the name, size, seeders and clicks, and th… |
| 2026-12-26 15:25:03 | [tryhackx/flarum-advanced-pages](https://www.nuget.org/packages/tryhackx%2Fflarum-advanced-pages) | 2.7.1 | TryHackX | Pages of your own: Markdown, BBCode, plain text, HTML, PHP and redirects, in a… |
| 2026-12-26 15:25:08 | [tryhackx/flarum-cover-studio](https://www.nuget.org/packages/tryhackx%2Fflarum-cover-studio) | v2.4.2 | TryHackX | Profile covers with a position and zoom that anyone can set, kept in the FoF Up… |
| 2026-12-26 15:25:15 | [tryhackx/flarum-homepage-blocks](https://www.nuget.org/packages/tryhackx%2Fflarum-homepage-blocks) | 2.15.1 | TryHackX | Tracker addresses and statistics above the topic list, and a filter bar that fi… |
| 2026-12-26 15:25:22 | [tryhackx/flarum-topic-rating](https://www.nuget.org/packages/tryhackx%2Fflarum-topic-rating) | v2.7.2 | TryHackX | Star ratings for Flarum topics: half stars, a window with the spread of ratings… |
| 2026-12-26 15:25:29 | [tryhackx/flarum-thumb-sliders](https://www.nuget.org/packages/tryhackx%2Fflarum-thumb-sliders) | v2.4.1 | TryHackX | Thumbnails of topics in the Flarum discussion list: a slider of the images from… |
| 2026-12-26 15:26:57 | [malipo-one/php-sdk](https://www.nuget.org/packages/malipo-one%2Fphp-sdk) | v1.1.1 | Malipo One | Official PHP SDK for the Malipo One payments API — mobile money collection, pay… |
| 2026-12-26 15:40:50 | [yb/typesense](https://www.nuget.org/packages/yb%2Ftypesense) | v0.1.0 | Youssef Bibawy | A Typesense PHP client |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
