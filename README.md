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

## Latest list — 2026-12-28 00:19 UTC

New packages created between 2026-12-27 23:20 UTC and 2026-12-28 00:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-28T00-19-29-420893Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-27 23:29:00 | [magepulse/sso-client](https://www.nuget.org/packages/magepulse%2Fsso-client) | v1.0.1 |  | Sign in to a Laravel app with MagePulse Accounts (OpenID Connect). |
| 2026-12-27 23:37:23 | [softavis/laravel-turnstile](https://www.nuget.org/packages/softavis%2Flaravel-turnstile) | 1.0.0 |  | Laravel validation and Blade integration for Cloudflare Turnstile powered by so… |
| 2026-12-27 23:55:07 | [mathcelebrity/sdk](https://www.nuget.org/packages/mathcelebrity%2Fsdk) | v1.2.0 |  | Official MathCelebrity PHP SDK: solve math problems with step-by-step solutions… |
| 2026-12-27 23:57:35 | [nera-static/laravel-content](https://www.nuget.org/packages/nera-static%2Flaravel-content) | v1.0.0 | Michael Becker | Markdown content for Laravel apps, edited in Nera Pro. |
| 2026-12-28 00:03:45 | [tryhackx/flarum-topic-rating](https://www.nuget.org/packages/tryhackx%2Fflarum-topic-rating) | v2.7.6 | TryHackX | Star ratings for Flarum topics: half stars, a window with the spread of ratings… |
| 2026-12-28 00:03:48 | [tryhackx/flarum-homepage-blocks](https://www.nuget.org/packages/tryhackx%2Fflarum-homepage-blocks) | 2.15.5 | TryHackX | Tracker addresses and statistics above the topic list, and a filter bar that fi… |
| 2026-12-28 00:03:51 | [tryhackx/flarum-advanced-pages](https://www.nuget.org/packages/tryhackx%2Fflarum-advanced-pages) | 2.8.3 | TryHackX | Pages of your own: Markdown, BBCode, plain text, HTML, PHP and redirects, in a… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
