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

## Latest list — 2026-12-04 04:20 UTC

New packages created between 2026-12-04 03:19 UTC and 2026-12-04 04:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-04T04-20-35-937744Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-04 03:31:24 | [phalcon/crest](https://www.nuget.org/packages/phalcon%2Fcrest) | v1.0.0 |  | Command line application for Phalcon |
| 2026-12-04 03:32:23 | [evopixel/socialiteproviders-evopixel](https://www.nuget.org/packages/evopixel%2Fsocialiteproviders-evopixel) | 1.0.0 | EvoPixel | EvoPixel Account OAuth2 provider for Laravel Socialite |
| 2026-12-04 03:32:24 | [evopixel/socialiteproviders-minecraft-evopixel](https://www.nuget.org/packages/evopixel%2Fsocialiteproviders-minecraft-evopixel) | 1.0.0 | EvoPixel | Minecraft EvoPixel OAuth2 provider for Laravel Socialite |
| 2026-12-04 03:48:28 | [uiskz/currency](https://www.nuget.org/packages/uiskz%2Fcurrency) | 1.0.0 | Dmitriy Gritsenko | Functionality and classes related to currency converion |
| 2026-12-04 03:55:58 | [uiskz/ui](https://www.nuget.org/packages/uiskz%2Fui) | 1.0.0 | Dmitriy Gritsenko | Functionality and classes to interact with Core UI |
| 2026-12-04 04:17:07 | [tly-pay/bagisto](https://www.nuget.org/packages/tly-pay%2Fbagisto) | v1.0.1 | TLY Pay | Non-custodial crypto payments for Bagisto 2.4 and 2.5: USDT, USDC, BTC, ETH and… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
