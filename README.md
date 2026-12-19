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

## Latest list — 2026-12-19 21:22 UTC

New packages created between 2026-12-19 20:22 UTC and 2026-12-19 21:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-19T21-22-20-179586Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-19 20:22:53 | [discord-php/reactsh](https://www.nuget.org/packages/discord-php%2Freactsh) | v1.0.0 | David Cole | ReactPHP REPL that runs inside a live event loop, such as a DiscordPHP bot |
| 2026-12-19 20:23:09 | [karelialabs/statamic-pdf-generator](https://www.nuget.org/packages/karelialabs%2Fstatamic-pdf-generator) | v1.0.0 | Karelia Labs | PDFs of Statamic entries and form submissions, without code. Download an entry… |
| 2026-12-19 20:23:46 | [horngun/craft-horn-calc](https://www.nuget.org/packages/horngun%2Fcraft-horn-calc) | 1.0.0 | Horngun | Craft CMS Twig helpers for cordless train horn gun dB attenuation and battery r… |
| 2026-12-19 20:27:44 | [nativia/passerelle](https://www.nuget.org/packages/nativia%2Fpasserelle) | 0.5.2 |  | PHP client for Passerelle, the open source API for mobile money in Africa: MTN… |
| 2026-12-19 20:27:44 | [nativia/passerelle-laravel](https://www.nuget.org/packages/nativia%2Fpasserelle-laravel) | 0.5.2 |  | Passerelle for Laravel: mobile money payments in Africa with a configured clien… |
| 2026-12-19 20:28:15 | [karelialabs/statamic-sso](https://www.nuget.org/packages/karelialabs%2Fstatamic-sso) | v1.0.0 | Karelia Labs | SAML 2.0 single sign-on for the Statamic Control Panel. Sign in with your organ… |
| 2026-12-19 20:37:17 | [pricebee/pricebee-laravel-php](https://www.nuget.org/packages/pricebee%2Fpricebee-laravel-php) | v1.0.2 |  | Laravel integration for the PriceBee Shop API: site search, market prices and w… |
| 2026-12-19 20:50:31 | [pricebee/pricebee-symfony](https://www.nuget.org/packages/pricebee%2Fpricebee-symfony) | v1.0.3 |  | Symfony bundle for the PriceBee Shop API: site search, market prices and webhoo… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
