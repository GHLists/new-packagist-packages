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

## Latest list — 2026-12-27 16:22 UTC

New packages created between 2026-12-27 15:20 UTC and 2026-12-27 16:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-27T16-22-35-517971Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-27 15:30:32 | [adachsoft/document-extraction](https://www.nuget.org/packages/adachsoft%2Fdocument-extraction) | v0.1.0 | Arkadiusz Adach | Reads document pages with an AI model into data defined by a JSON Schema and re… |
| 2026-12-27 15:36:58 | [snapapp/filament-image-annotation](https://www.nuget.org/packages/snapapp%2Ffilament-image-annotation) | v1.0.0 | SnapApp | Image annotation field for Filament: people draw arrows, boxes, text and number… |
| 2026-12-27 15:37:00 | [tryhackx/flarum-cover-studio](https://www.nuget.org/packages/tryhackx%2Fflarum-cover-studio) | v2.4.3 | TryHackX | Profile covers with a position and zoom that anyone can set, kept in the FoF Up… |
| 2026-12-27 15:37:07 | [tryhackx/flarum-homepage-blocks](https://www.nuget.org/packages/tryhackx%2Fflarum-homepage-blocks) | 2.15.2 | TryHackX | Tracker addresses and statistics above the topic list, and a filter bar that fi… |
| 2026-12-27 15:37:12 | [tryhackx/flarum-topic-rating](https://www.nuget.org/packages/tryhackx%2Fflarum-topic-rating) | v2.7.3 | TryHackX | Star ratings for Flarum topics: half stars, a window with the spread of ratings… |
| 2026-12-27 15:39:30 | [validemail/client](https://www.nuget.org/packages/validemail%2Fclient) | v0.1.0 | ValidEmail | Official PHP client for the ValidEmail email verification API |
| 2026-12-27 15:57:40 | [meetadmiral/kirby-google-ads-conversions](https://www.nuget.org/packages/meetadmiral%2Fkirby-google-ads-conversions) | 1.0.0 | MeetAdmiral | Remembers which Google ad brought a form lead, and gives Google Ads a file of t… |
| 2026-12-27 16:02:24 | [adachsoft/project-validator-architecture](https://www.nuget.org/packages/adachsoft%2Fproject-validator-architecture) | v0.1.0 | Arkadiusz Adach | Project validator that checks the architecture of PHP libraries: directory layo… |
| 2026-12-27 16:02:32 | [tryhackx/flarum-advanced-pages](https://www.nuget.org/packages/tryhackx%2Fflarum-advanced-pages) | 2.8.0 | TryHackX | Pages of your own: Markdown, BBCode, plain text, HTML, PHP and redirects, in a… |
| 2026-12-27 16:09:16 | [genie/laravel-ui](https://www.nuget.org/packages/genie%2Flaravel-ui) | v1.0.0 |  | Reusable Blade UI components and frontend assets for Laravel applications. |
| 2026-12-27 16:11:39 | [skriptdigital/module-mailskript](https://www.nuget.org/packages/skriptdigital%2Fmodule-mailskript) | v1.0.0 |  | MailSkript: REST endpoint that writes newsletter opt-outs (unsubscribe link, bo… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
