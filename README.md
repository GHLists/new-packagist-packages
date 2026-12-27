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

## Latest list — 2026-12-27 22:22 UTC

New packages created between 2026-12-27 21:20 UTC and 2026-12-27 22:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-27T22-22-58-574923Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-27 21:35:23 | [hudhaifas/silverstripe-mcp](https://www.nuget.org/packages/hudhaifas%2Fsilverstripe-mcp) | 6.1 | Hudhaifa Shatnawi | An MCP server for SilverStripe: expose your site's tools to ChatGPT, Claude and… |
| 2026-12-27 21:44:05 | [druidvav/auth-bundle](https://www.nuget.org/packages/druidvav%2Fauth-bundle) | v0.1.0 |  | Shared Symfony account authentication and transactional email |
| 2026-12-27 21:53:29 | [vardumper/ibexa-migration-bundle](https://www.nuget.org/packages/vardumper%2Fibexa-migration-bundle) | 4.0.0 | Douglas Hammond; Gaetano Giun… | Migration bundle for Ibexa 6 (renamed Cohesivo), intended for the open-source e… |
| 2026-12-27 22:03:47 | [websyspro/phptypes](https://www.nuget.org/packages/websyspro%2Fphptypes) | v1.0.0 | websyspro | PHP with TypeScript-style types, compiled to plain PHP. Typed variables, typed… |
| 2026-12-27 22:04:06 | [birchseek/contao-birchseek](https://www.nuget.org/packages/birchseek%2Fcontao-birchseek) | 1.0.0 | BirchSeek | Saves articles from BirchSeek as Contao news, with images, SEO fields and struc… |
| 2026-12-27 22:04:36 | [birchseek/kirby-birchseek](https://www.nuget.org/packages/birchseek%2Fkirby-birchseek) | 1.0.0 | BirchSeek | Saves articles from BirchSeek as Kirby pages, with images, tags, SEO fields and… |
| 2026-12-27 22:08:03 | [tryhackx/flarum-topic-rating](https://www.nuget.org/packages/tryhackx%2Fflarum-topic-rating) | v2.7.5 | TryHackX | Star ratings for Flarum topics: half stars, a window with the spread of ratings… |
| 2026-12-27 22:08:05 | [tryhackx/flarum-advanced-pages](https://www.nuget.org/packages/tryhackx%2Fflarum-advanced-pages) | 2.8.2 | TryHackX | Pages of your own: Markdown, BBCode, plain text, HTML, PHP and redirects, in a… |
| 2026-12-27 22:08:08 | [tryhackx/flarum-homepage-blocks](https://www.nuget.org/packages/tryhackx%2Fflarum-homepage-blocks) | 2.15.4 | TryHackX | Tracker addresses and statistics above the topic list, and a filter bar that fi… |
| 2026-12-27 22:12:50 | [acencyril/rewind-bundle](https://www.nuget.org/packages/acencyril%2Frewind-bundle) | v0.1.0 | Cyril Delage | An undo button for AI agents in Symfony: records what each tool call changed in… |
| 2026-12-27 22:14:18 | [cluys/ivy-dav](https://www.nuget.org/packages/cluys%2Fivy-dav) | v0.0.1-alpha | Joep Dooper | Card- and CalDAV plugin for ivy CMS |
| 2026-12-27 22:21:21 | [eber110/social-kit](https://www.nuget.org/packages/eber110%2Fsocial-kit) | v0.1.0 | Eber Sánchez Cornejo | Librería PHP 8.1+ agnóstica de framework y compatible con estándares PSR para i… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
