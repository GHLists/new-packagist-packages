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

## Latest list — 2026-12-10 11:21 UTC

New packages created between 2026-12-10 10:19 UTC and 2026-12-10 11:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-10T11-21-44-829113Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-10 10:29:04 | [wispr/admin](https://www.nuget.org/packages/wispr%2Fadmin) | v0.1.0-alpha |  | A small, server-rendered admin panel: list, create, edit and delete rows, with… |
| 2026-12-10 10:29:07 | [wispr/auth](https://www.nuget.org/packages/wispr%2Fauth) | v0.1.0-alpha |  | Login, logout, optional sign-up, password reset and magic links: the screens, o… |
| 2026-12-10 10:29:09 | [wispr/oauth](https://www.nuget.org/packages/wispr%2Foauth) | v0.1.0-alpha |  | Sign in with GitHub or Google: authorisation code, PKCE, state, and account lin… |
| 2026-12-10 10:38:53 | [ui-awesome/svg-sanitizer](https://www.nuget.org/packages/ui-awesome%2Fsvg-sanitizer) | 0.1.0 | Wilmer Arambula | Sanitize static SVG icons for inline rendering with a bounded, namespace-aware… |
| 2026-12-10 10:51:55 | [elasticemail/elasticemail-inbox-php](https://www.nuget.org/packages/elasticemail%2Felasticemail-inbox-php) | 1.0.0 | Elastic Email | Official PHP SDK for the Elastic Email Inbox API: read and send conversations,… |
| 2026-12-10 11:04:03 | [traineratwot/laravel-signoz](https://www.nuget.org/packages/traineratwot%2Flaravel-signoz) | 1.0.1 |  | OpenTelemetry logs, metrics, traces, and exception reporting for Laravel and Si… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
