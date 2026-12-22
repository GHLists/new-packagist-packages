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

## Latest list — 2026-12-22 12:22 UTC

New packages created between 2026-12-22 11:19 UTC and 2026-12-22 12:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-22T12-22-35-077035Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-22 11:21:11 | [realtimeregister/realtimeregister](https://www.nuget.org/packages/realtimeregister%2Frealtimeregister) | v0.1.1 | Realtime Register BV | PHP client for the Realtime Register API: domains, DNS, SSL certificates, conta… |
| 2026-12-22 11:23:23 | [tiparna/configs](https://www.nuget.org/packages/tiparna%2Fconfigs) | v2.0.0 | Tiparna contributors | Shared tooling that lets WordPress projects be checked, scoped and released the… |
| 2026-12-22 11:37:02 | [wenprise/wpzhiku-license-client](https://www.nuget.org/packages/wenprise%2Fwpzhiku-license-client) | v1.0.0 | Amos Lee | Reusable WordPress license activation, one-time domain trial, and PUC update-au… |
| 2026-12-22 11:55:18 | [webgriffe/sylius-fixtures-plugin](https://www.nuget.org/packages/webgriffe%2Fsylius-fixtures-plugin) | v1.0.0 | Webgriffe SRL | Sylius fixtures with fixed prices, per locale translations, stock, shipping cat… |
| 2026-12-22 12:02:11 | [samir-gamal/whatsapp-platform](https://www.nuget.org/packages/samir-gamal%2Fwhatsapp-platform) | v1.0.0 | Samir Gamal | منصة إرسال رسائل واتساب لمشاريع لارافل: جلسات وحملات ومحادثات وأدوار، تركب تحت… |
| 2026-12-22 12:05:50 | [morpheusadam/elanak](https://www.nuget.org/packages/morpheusadam%2Felanak) | v1.0.0 | Morpheus | allinone sms sender |
| 2026-12-22 12:09:16 | [skrynya/laravel-translations](https://www.nuget.org/packages/skrynya%2Flaravel-translations) | 2026.12.1 |  | Database-backed localized Eloquent attributes and plural forms. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
