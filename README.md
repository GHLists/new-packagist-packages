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

## Latest list — 2026-12-24 18:19 UTC

New packages created between 2026-12-24 17:22 UTC and 2026-12-24 18:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-24T18-19-43-500117Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-24 17:30:51 | [leafs/seev](https://www.nuget.org/packages/leafs%2Fseev) | v5.0 | Michael Darko | Seev integration for Leaf Billing |
| 2026-12-24 17:34:11 | [uams-web/aether-sso](https://www.nuget.org/packages/uams-web%2Faether-sso) | v0.1.0 | UAMS Web Services; Josh Daugh… | Single sign-on for Statamic, with just-in-time user registration for the Contro… |
| 2026-12-24 17:34:51 | [forumwright/badges](https://www.nuget.org/packages/forumwright%2Fbadges) | 1.0.0 | Forumwright | Badges people earn or are given, with a page of their own and a place on each p… |
| 2026-12-24 17:39:51 | [slpxxv/cosmos-cms](https://www.nuget.org/packages/slpxxv%2Fcosmos-cms) | 0.1.1 |  | CMS pages and blocks for Cosmos. |
| 2026-12-24 17:48:21 | [sait/rtc](https://www.nuget.org/packages/sait%2Frtc) | v0.1.0 | Helal Uddin | Realtime voice calls, video calls and chat for any PHP website, with a server w… |
| 2026-12-24 17:51:47 | [facturisimo/facturisimo-php](https://www.nuget.org/packages/facturisimo%2Ffacturisimo-php) | v0.1.0 |  | Clientul PHP oficial pentru API-ul Facturisimo: facturi, PDF, încasări, stornar… |
| 2026-12-24 17:58:31 | [tgpaycrypto/merchant-api](https://www.nuget.org/packages/tgpaycrypto%2Fmerchant-api) | v0.1.0 | TgPay Crypto | PHP client for the TgPay Crypto Merchant API: crypto invoices, payouts, checks,… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
