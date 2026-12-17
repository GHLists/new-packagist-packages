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

## Latest list — 2026-12-17 13:21 UTC

New packages created between 2026-12-17 12:21 UTC and 2026-12-17 13:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-17T13-21-11-887565Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-17 12:21:19 | [adachsoft/codegen-symfony-auth](https://www.nuget.org/packages/adachsoft%2Fcodegen-symfony-auth) | v0.1.0 | Arkadiusz Adach | A codegen-core source that generates the access-control configuration of a Symf… |
| 2026-12-17 12:22:37 | [petlium/sdk](https://www.nuget.org/packages/petlium%2Fsdk) | v0.1.0 |  | PHP client for the Petlium reference API |
| 2026-12-17 12:22:52 | [webpatser/fledge-elasticsearch](https://www.nuget.org/packages/webpatser%2Ffledge-elasticsearch) | v0.1.1 | Christoph Kempen | Fiber-async Elasticsearch client, Laravel database driver and Eloquent integrat… |
| 2026-12-17 12:23:21 | [blitz-php/lotse](https://www.nuget.org/packages/blitz-php%2Flotse) | 0.1.0 | Dimitri Sitchet Tomkeu | Boîte à outils de développement agentique (serveur MCP, guidelines & skills IA)… |
| 2026-12-17 12:27:51 | [embergsoft/redaktionshelfer](https://www.nuget.org/packages/embergsoft%2Fredaktionshelfer) | 0.1.1 | EMBERGSOFT | Redaktionshelfer - writes texts and pictures from a prompt or an e-mail. The AI… |
| 2026-12-17 12:42:37 | [itinerisltd/acf-navigation-menu-field](https://www.nuget.org/packages/itinerisltd%2Facf-navigation-menu-field) | 0.1.0 | Itineris Limited; Lee Hanbury… | Advanced Custom Fields field type for selecting a navigation menu. |
| 2026-12-17 13:13:40 | [mhinspeya/module-plugin-monitor](https://www.nuget.org/packages/mhinspeya%2Fmodule-plugin-monitor) | 1.0.0 | MHinspeya | Central Magento 2 Admin monitoring solution for tracking MHinspeya plugin insta… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
