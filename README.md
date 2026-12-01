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

## Latest list — 2026-12-01 02:19 UTC

New packages created between 2026-12-01 01:22 UTC and 2026-12-01 02:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-01T02-19-27-259751Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-01 01:33:53 | [tinywan/webman-staticphp](https://www.nuget.org/packages/tinywan%2Fwebman-staticphp) | v1.0.0 | Tinywan | StaticPHP 3.0 single-file binary builder and packager plugin for Webman |
| 2026-12-01 01:37:16 | [proqualex/javascript-formatters-core](https://www.nuget.org/packages/proqualex%2Fjavascript-formatters-core) | 0.1.0 |  | Formats JSON as a JavaScript declaration. |
| 2026-12-01 01:37:16 | [proqualex/javascript-formatters-laravel](https://www.nuget.org/packages/proqualex%2Fjavascript-formatters-laravel) | 0.1.0 |  | Laravel middleware that formats successful JSON responses as JavaScript. |
| 2026-12-01 02:05:48 | [juggernautsei/oe-module-telehealth-jse](https://www.nuget.org/packages/juggernautsei%2Foe-module-telehealth-jse) | v1.8.1 | Sherwin Gaddis | OpenEMR 8x8 Jitsi telehealth module with MHDC Stripe paywall, hosted JaaS JWT m… |
| 2026-12-01 02:15:35 | [lucassdoro/filament-flowpilot](https://www.nuget.org/packages/lucassdoro%2Ffilament-flowpilot) | 1.0.0 | Lucas Dóro | Draw flowcharts, org charts and family trees inside Filament forms with the ful… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
