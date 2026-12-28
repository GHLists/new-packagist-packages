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

## Latest list — 2026-12-28 21:21 UTC

New packages created between 2026-12-28 20:21 UTC and 2026-12-28 21:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-28T21-21-08-214188Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-28 20:32:39 | [forumwright/projects](https://www.nuget.org/packages/forumwright%2Fprojects) | 0.1.0 | Forumwright | What members build, on their profile: a year of work, their projects, languages… |
| 2026-12-28 20:40:08 | [amyla/ip-lookup](https://www.nuget.org/packages/amyla%2Fip-lookup) | v0.1.0 |  | Resolve IPv4 and IPv6 countries offline with your own MMDB or an explicit deplo… |
| 2026-12-28 20:43:32 | [survos/citeproc](https://www.nuget.org/packages/survos%2Fciteproc) | 2.47.54 | Tac Tacelosky | Spec-first CSL 1.0.2 citation processor for PHP 8.4+, built on sabre/xml, with… |
| 2026-12-28 20:45:40 | [dutify/module-landed-cost](https://www.nuget.org/packages/dutify%2Fmodule-landed-cost) | 1.0.0 | Dutify | Dutify duties & import taxes at checkout for Magento Open Source and Adobe Comm… |
| 2026-12-28 20:56:33 | [kramkit/module-ai-commerce-readiness](https://www.nuget.org/packages/kramkit%2Fmodule-ai-commerce-readiness) | v1.0.0-rc.5 |  | Guest offer diagnostics, product discovery checks, AI answer monitoring and con… |
| 2026-12-28 20:56:51 | [kramkit/module-cookie-consent](https://www.nuget.org/packages/kramkit%2Fmodule-cookie-consent) | v1.1.0-rc.2 |  | Self-hosted Magento cookie consent, discovery, browser verification and consent… |
| 2026-12-28 20:57:07 | [kramkit/module-product-labels](https://www.nuget.org/packages/kramkit%2Fmodule-product-labels) | v1.0.0-rc.8 |  | Review, schedule and explain product labels on Magento Open Source |
| 2026-12-28 20:57:22 | [kramkit/module-product-labels-insights](https://www.nuget.org/packages/kramkit%2Fmodule-product-labels-insights) | v1.0.0-rc.8 |  | Consent-aware local measurement and holdouts for Magento Product Labels |
| 2026-12-28 20:57:42 | [kramkit/module-rma](https://www.nuget.org/packages/kramkit%2Fmodule-rma) | v3.0.0-beta.5 |  | Guest and account returns, approval rules, warehouse inspections and settlement… |
| 2026-12-28 21:05:53 | [tryhackx/flarum-cover-studio](https://www.nuget.org/packages/tryhackx%2Fflarum-cover-studio) | v2.4.6 | TryHackX | Profile covers with a position and zoom that anyone can set, kept in the FoF Up… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
