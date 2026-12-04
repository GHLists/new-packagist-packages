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

## Latest list — 2026-12-04 14:20 UTC

New packages created between 2026-12-04 13:19 UTC and 2026-12-04 14:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-04T14-20-11-157529Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-04 13:26:33 | [boldrouter/boldrouter](https://www.nuget.org/packages/boldrouter%2Fboldrouter) | v0.1.0 | GentleBulldozer (GentleDozer… | Official BoldRouter SDK for PHP: one OpenAI-compatible API for 170+ models, wit… |
| 2026-12-04 13:27:37 | [stuttter/wp-comment-humility](https://www.nuget.org/packages/stuttter%2Fwp-comment-humility) | 0.1.2 | John James Jacoby | Move the 'Comments' menu underneath 'Posts' |
| 2026-12-04 13:34:17 | [pereval-dating/pereval-php](https://www.nuget.org/packages/pereval-dating%2Fpereval-php) | v1.0.0 |  | PHP client for the Pereval dating network partner API |
| 2026-12-04 13:38:09 | [pereval-dating/pereval-symfony](https://www.nuget.org/packages/pereval-dating%2Fpereval-symfony) | v1.0.0 |  | Symfony services and webhook integration for the Pereval PHP SDK |
| 2026-12-04 13:41:24 | [ziraphp/security-basic](https://www.nuget.org/packages/ziraphp%2Fsecurity-basic) | v0.1.0 | Subhash | Basic security for ZiraPHP: CSRF protection, password hashing, input sanitising… |
| 2026-12-04 13:44:46 | [klobanov/webman-cycle-orm](https://www.nuget.org/packages/klobanov%2Fwebman-cycle-orm) | v0.1.1 | Lobanov Kirill | Cycle ORM integration for webman: coroutine-safe Database/ORM, versioned migrat… |
| 2026-12-04 13:46:37 | [msstc4php/vo-crypto](https://www.nuget.org/packages/msstc4php%2Fvo-crypto) | v0.1.0 | Maxim Shamaev | Value objects for cryptocurrency wallet addresses: Bitcoin, Litecoin, Bitcoin C… |
| 2026-12-04 13:46:37 | [msstc4php/vo-einvoicing](https://www.nuget.org/packages/msstc4php%2Fvo-einvoicing) | v0.1.0 | Maxim Shamaev | Value objects for e-invoicing identifiers: Peppol participant identifiers, EN 1… |
| 2026-12-04 13:46:37 | [msstc4php/vo-einvoicing-doctrine](https://www.nuget.org/packages/msstc4php%2Fvo-einvoicing-doctrine) | v0.1.0 | Maxim Shamaev | Doctrine ORM and MongoDB ODM types for msstc4php/vo-einvoicing. |
| 2026-12-04 13:49:22 | [zoneless/zoneless-php](https://www.nuget.org/packages/zoneless%2Fzoneless-php) | v0.1.0 |  | PHP library for the Zoneless API |
| 2026-12-04 13:50:14 | [alianet/well-known](https://www.nuget.org/packages/alianet%2Fwell-known) | 0.1.0 | Mariusz Kaczanowski | Offline well-known URI registry, document validation, static publishing and fra… |
| 2026-12-04 13:51:13 | [cylab/php-scim-client](https://www.nuget.org/packages/cylab%2Fphp-scim-client) | 1.1.0 | Thibault Debatty | Client code for SCIM compatible identity providers (like Keycloak) |
| 2026-12-04 13:53:55 | [luany/lphp](https://www.nuget.org/packages/luany%2Flphp) | v0.1.0 | António Ambrósio Ngola | Luany em Português (L4, experimental): PHP com palavras-chave em português (.lp… |
| 2026-12-04 13:55:06 | [pereval-dating/pereval-bundle](https://www.nuget.org/packages/pereval-dating%2Fpereval-bundle) | v1.0.0 |  | Symfony bundle for the Pereval dating network partner API |
| 2026-12-04 13:55:11 | [vampire-energy/ocpp-php](https://www.nuget.org/packages/vampire-energy%2Focpp-php) | v0.1.0 | VampireEnergy; Solution Forest | Typed PHP classes for the OCPP-J messages of OCPP 1.6, 2.0.1 and 2.1, generated… |
| 2026-12-04 13:55:47 | [cmelda/ecomail](https://www.nuget.org/packages/cmelda%2Fecomail) | v1.0 | Jiri Smach | Typed PHP client for the Ecomail API v2 |
| 2026-12-04 14:16:52 | [klsoft/yii3-cms-admin-bootstrap5](https://www.nuget.org/packages/klsoft%2Fyii3-cms-admin-bootstrap5) | 1.0.0 |  | This package provides the administrative part of the Yii3 CMS, which is built u… |
| 2026-12-04 14:18:47 | [hryvinskyi/magento2-delivery-services](https://www.nuget.org/packages/hryvinskyi%2Fmagento2-delivery-services) | 1.0.0 | Volodymyr Hryvinskyi | Delivery-services carrier: a catalogue of delivery services priced and schedule… |
| 2026-12-04 14:19:00 | [hryvinskyi/magento2-delivery-services-admin-ui](https://www.nuget.org/packages/hryvinskyi%2Fmagento2-delivery-services-admin-ui) | 1.0.0 | Volodymyr Hryvinskyi | Admin surface of the delivery-services carrier: the Stores menu, and the grids… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
