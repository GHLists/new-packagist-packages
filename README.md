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

## Latest list — 2026-12-28 19:22 UTC

New packages created between 2026-12-28 18:19 UTC and 2026-12-28 19:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-28T19-22-45-197286Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-28 18:19:18 | [voidhash/voidhash-php](https://www.nuget.org/packages/voidhash%2Fvoidhash-php) | v0.6.0 |  | Official PHP SDK for the Voidhash API. |
| 2026-12-28 18:45:51 | [rewuu/contao-feedback-form](https://www.nuget.org/packages/rewuu%2Fcontao-feedback-form) | v1.0.0 | Rewuu | Rewuu Feedback Forms — Contao 5 content element that renders a link to a feedba… |
| 2026-12-28 18:50:51 | [stinger-soft/twig-extensions](https://www.nuget.org/packages/stinger-soft%2Ftwig-extensions) | 1.0.0 | Florian Meyer | Common filters, functions and test to enhance Twig |
| 2026-12-28 18:53:36 | [stinger-soft/twig-extensions-bundle](https://www.nuget.org/packages/stinger-soft%2Ftwig-extensions-bundle) | 1.0.0 | Florian Meyer | Symfony Bundle to include the StingerSoft Twig Extensions |
| 2026-12-28 19:03:04 | [bulkseedsint/seedpacket-calc](https://www.nuget.org/packages/bulkseedsint%2Fseedpacket-calc) | v0.1.0 | BulkSeedsInternational | Seed packet fill and trade unit calculator for home-garden seed repacking, reta… |
| 2026-12-28 19:20:16 | [shiplico/shiplico-sdk-php](https://www.nuget.org/packages/shiplico%2Fshiplico-sdk-php) | v0.1.0 | Shiplico | PHP library for the Shiplico API |
| 2026-12-28 19:20:36 | [crosswind/wordpress](https://www.nuget.org/packages/crosswind%2Fwordpress) | v0.1.0 |  | WordPress adapter for Crosswind content-compiled CSS. Raw parse_blocks() is the… |
| 2026-12-28 19:21:13 | [shiplico/shiplico-symfony](https://www.nuget.org/packages/shiplico%2Fshiplico-symfony) | v0.1.0 | Shiplico | Symfony bundle for the Shiplico API and its webhooks |
| 2026-12-28 19:21:20 | [shiplico/shiplico-laravel](https://www.nuget.org/packages/shiplico%2Fshiplico-laravel) | v0.1.0 | Shiplico | Laravel package for the Shiplico API and its webhooks |
| 2026-12-28 19:22:00 | [shiplico/shiplico-magento](https://www.nuget.org/packages/shiplico%2Fshiplico-magento) | v0.1.0 |  | Magento 2 module that shows the carriers of Shiplico at the checkout, sends the… |
| 2026-12-28 19:22:27 | [shiplico/shiplico-sylius](https://www.nuget.org/packages/shiplico%2Fshiplico-sylius) | v0.1.0 |  | Sylius plugin that shows the carriers of Shiplico at the checkout, sends the or… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
