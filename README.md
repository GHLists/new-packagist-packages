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

## Latest list — 2026-12-16 09:19 UTC

New packages created between 2026-12-16 08:20 UTC and 2026-12-16 09:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-16T09-19-37-760258Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-16 08:41:19 | [mercator/wn-securityheaders-plugin](https://www.nuget.org/packages/mercator%2Fwn-securityheaders-plugin) | v00.10.00 | Helmut Kaufmann | HTTP security headers and Content Security Policy for Winter CMS |
| 2026-12-16 08:49:40 | [studiometa/foehn-bergamot](https://www.nuget.org/packages/studiometa%2Ffoehn-bergamot) | 0.15.2 | Studio Meta | Composer plugin and PHP runner for Bergamot, the local translation engine of Fi… |
| 2026-12-16 08:49:41 | [studiometa/foehn-translate](https://www.nuget.org/packages/studiometa%2Ffoehn-translate) | 0.15.2 | Studio Meta | Machine translation for Foehn: the strings of a theme, translated on the server… |
| 2026-12-16 08:54:09 | [salymdev/tanzania-utils](https://www.nuget.org/packages/salymdev%2Ftanzania-utils) | v0.1.0 | Salimu Mbise | Tanzanian helpers for PHP: phone number validation, normalization and network d… |
| 2026-12-16 09:00:26 | [jd1378/laravel-accounting](https://www.nuget.org/packages/jd1378%2Flaravel-accounting) | v1.0.0 |  | Double-entry accounting core for Laravel: append-only journal, idempotent posti… |
| 2026-12-16 09:06:39 | [ekumanov/flarum-ext-header-title](https://www.nuget.org/packages/ekumanov%2Fflarum-ext-header-title) | v1.0.0 | ekumanov | Keeps the discussion title visible in the desktop header as you read. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
