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

## Latest list — 2026-12-13 15:20 UTC

New packages created between 2026-12-13 14:21 UTC and 2026-12-13 15:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-13T15-20-51-935034Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-13 14:31:07 | [cookiepass/cookiepass](https://www.nuget.org/packages/cookiepass%2Fcookiepass) | 1.2.4 | Cookiepass | Cookiepass-CookieBannerConsentManager - Free GDPR (DSGVO) cookie banner with ve… |
| 2026-12-13 14:47:32 | [sillytavern/php-sdk](https://www.nuget.org/packages/sillytavern%2Fphp-sdk) | 0.1 | SillyTavern PHP SDK Contribut… | A PHP 8.1+ SDK for the SillyTavern API, with built-in CSRF and session authenti… |
| 2026-12-13 15:06:24 | [tkotosz/personal-hub-flysystem](https://www.nuget.org/packages/tkotosz%2Fpersonal-hub-flysystem) | 0.1.0 |  | A Flysystem adapter for personal-hub's files service: a service's files through… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
