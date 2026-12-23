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

## Latest list — 2026-12-23 13:21 UTC

New packages created between 2026-12-23 12:21 UTC and 2026-12-23 13:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-23T13-21-20-539293Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-23 12:24:46 | [stijnhau/security-headers-bundle](https://www.nuget.org/packages/stijnhau%2Fsecurity-headers-bundle) | v0.1.0 |  | One set of security headers for Symfony apps: a strict, nonce-based Content-Sec… |
| 2026-12-23 12:29:13 | [abather/filament-panel-customizer](https://www.nuget.org/packages/abather%2Ffilament-panel-customizer) | v1.0.1 | Mohammed Sadiq | Let users customize their Filament panel (language, navigation, theme, tables a… |
| 2026-12-23 12:53:04 | [mfmukut/banglish-detector](https://www.nuget.org/packages/mfmukut%2Fbanglish-detector) | v0.1.0 |  | Offline rule-based detection of Bengali script, romanized Bangla and English-li… |
| 2026-12-23 12:53:04 | [mfmukut/laravel-bd-toolkit](https://www.nuget.org/packages/mfmukut%2Flaravel-bd-toolkit) | v0.1.0 |  | Bangladesh mobile formats, digits, districts and Laravel validation closures. |
| 2026-12-23 12:59:54 | [tla-php/tla](https://www.nuget.org/packages/tla-php%2Ftla) | v0.1.0 |  | Finds race conditions and broken invariants in PHP applications by running them… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
