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

## Latest list — 2026-12-26 12:23 UTC

New packages created between 2026-12-26 11:20 UTC and 2026-12-26 12:23 UTC.

[Full CSV](data/new-packagist-packages-2026-12-26T12-23-03-621376Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-26 11:29:34 | [gouveatech/profiler](https://www.nuget.org/packages/gouveatech%2Fprofiler) | v0.1.0 | Angelo Gouvea | Local-only PHP profiler for boot and request timing, routes, container, SQL que… |
| 2026-12-26 11:31:57 | [zuvosign/zuvosign-php](https://www.nuget.org/packages/zuvosign%2Fzuvosign-php) | v0.1.0 | ZuvoSign | The official PHP client for the ZuvoSign e-signature API: send documents for si… |
| 2026-12-26 11:35:41 | [hrabosh/a2ui-bundle](https://www.nuget.org/packages/hrabosh%2Fa2ui-bundle) | v0.1.0 |  | Render a constrained A2UI 1.0 surface with Symfony services and Twig. |
| 2026-12-26 11:39:08 | [joelpaginasweb/omephy](https://www.nuget.org/packages/joelpaginasweb%2Fomephy) | v0.2.0 |  | Omephy — A Hypermedia-first UI framework for building SPAs with PHP, Datastar,… |
| 2026-12-26 11:42:54 | [hrabosh/a2ui-ux](https://www.nuget.org/packages/hrabosh%2Fa2ui-ux) | v0.1.0 |  | Reusable A2UI dashboard catalog, Twig Component and Stimulus controller for Sym… |
| 2026-12-26 11:58:30 | [datahihi1/tiny-env](https://www.nuget.org/packages/datahihi1%2Ftiny-env) | v1.0.0 | datahihi1 | A simple environment variable loader for PHP applications |
| 2026-12-26 12:11:40 | [levii22/yii2-phone-input](https://www.nuget.org/packages/levii22%2Fyii2-phone-input) | v1.0.1 | Borales (Alexandr Bordun); Le… | Yii2 International telephone numbers - Asset Bundle, Behavior, Validator, Widget |
| 2026-12-26 12:12:02 | [tryhackx/flarum-thumb-sliders](https://www.nuget.org/packages/tryhackx%2Fflarum-thumb-sliders) | v2.4.0 | TryHackX | Thumbnails of topics in the Flarum discussion list: a slider of the images from… |
| 2026-12-26 12:12:12 | [webdoka/webdoka-modern](https://www.nuget.org/packages/webdoka%2Fwebdoka-modern) | v2.0.1-beta | Webdoka | Beta skin and plugin for Roundcube 1.6.22: colored labels, address search, cont… |
| 2026-12-26 12:12:14 | [tryhackx/flarum-topic-rating](https://www.nuget.org/packages/tryhackx%2Fflarum-topic-rating) | v2.7.1 | TryHackX | Star ratings for Flarum topics: half stars, a window with the spread of ratings… |
| 2026-12-26 12:12:42 | [tryhackx/flarum-advanced-pages](https://www.nuget.org/packages/tryhackx%2Fflarum-advanced-pages) | 2.7.0 | TryHackX | Pages of your own: Markdown, BBCode, plain text, HTML, PHP and redirects, in a… |
| 2026-12-26 12:12:51 | [tryhackx/flarum-homepage-blocks](https://www.nuget.org/packages/tryhackx%2Fflarum-homepage-blocks) | 2.15.0 | TryHackX | Tracker addresses and statistics above the topic list, and a filter bar that fi… |
| 2026-12-26 12:13:02 | [tryhackx/flarum-cover-studio](https://www.nuget.org/packages/tryhackx%2Fflarum-cover-studio) | v2.4.1 | TryHackX | Profile covers with a position and zoom that anyone can set, kept in the FoF Up… |
| 2026-12-26 12:19:39 | [adachsoft/file-browser](https://www.nuget.org/packages/adachsoft%2Ffile-browser) | v0.1.0 | Arkadiusz Adach | Read-only directory listing and file preview for any source implementing the ad… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
