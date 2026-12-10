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

## Latest list — 2026-12-10 16:19 UTC

New packages created between 2026-12-10 15:22 UTC and 2026-12-10 16:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-10T16-19-21-357231Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-10 15:23:45 | [tkotosz/container](https://www.nuget.org/packages/tkotosz%2Fcontainer) | 0.1.0 |  | A small PSR-11 dependency injection container for PHP: autowiring, a get() PHPS… |
| 2026-12-10 15:38:23 | [adachsoft/event-ledger-contracts](https://www.nuget.org/packages/adachsoft%2Fevent-ledger-contracts) | v0.1.1 | Arkadiusz Adach | Framework-independent event ledger contracts, value objects, and shared adapter… |
| 2026-12-10 15:53:37 | [adachsoft/event-ledger](https://www.nuget.org/packages/adachsoft%2Fevent-ledger) | v0.1.0 | Arkadiusz Adach | In-memory event ledger with canonical SHA-256 hashing and hash-chain verificati… |
| 2026-12-10 16:04:02 | [bitandblack/idml-creator-upgrade](https://www.nuget.org/packages/bitandblack%2Fidml-creator-upgrade) | 0.0.0 |  | Rector migration rules for Bit&Black IDML-Creator |
| 2026-12-10 16:12:50 | [several/laravel-utm](https://www.nuget.org/packages/several%2Flaravel-utm) | v1.0.0 | Several | Capture UTM parameters and ad click IDs (gclid, fbclid, msclkid...) on first an… |
| 2026-12-10 16:13:03 | [agnai/php-sdk](https://www.nuget.org/packages/agnai%2Fphp-sdk) | 0.1 |  | PHP SDK for Agnai 1.0.548 REST API and OpenAI-compatible endpoints |
| 2026-12-10 16:13:10 | [imamx95/bip](https://www.nuget.org/packages/imamx95%2Fbip) | v0.1.0 | Imam MAASSOU | Toasts, alertes et dialogues animés par ressorts pour Symfony UX |
| 2026-12-10 16:14:07 | [langsyncer/laravel](https://www.nuget.org/packages/langsyncer%2Flaravel) | v2.0.0 | Headwires | Laravel translations managed in LangSyncer: sync, live updates and a code scann… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
