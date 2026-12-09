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

## Latest list — 2026-12-09 11:19 UTC

New packages created between 2026-12-09 10:21 UTC and 2026-12-09 11:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-09T11-19-19-836208Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-09 10:22:42 | [mateuszmesek-magento2/module-avoid-rename-table](https://www.nuget.org/packages/mateuszmesek-magento2%2Fmodule-avoid-rename-table) | 1.0.0-RC1 |  | Decides which index tables are transferred instead of renamed by the avoid-rena… |
| 2026-12-09 10:28:04 | [ktulchu/alfabank-payment](https://www.nuget.org/packages/ktulchu%2Falfabank-payment) | v0.1.0 |  | Framework-independent Alfa-Bank acquiring REST client |
| 2026-12-09 10:30:33 | [haerriz/module-agentic-commerce](https://www.nuget.org/packages/haerriz%2Fmodule-agentic-commerce) | v5.0.1 |  | Agentic storefront platform for Magento Open Source and Adobe Commerce: governe… |
| 2026-12-09 10:46:35 | [adachsoft/web-traffic-symfony-bundle](https://www.nuget.org/packages/adachsoft%2Fweb-traffic-symfony-bundle) | v0.1.0 | Arkadiusz Adach | Symfony bundle for collecting and managing API and browser traffic analytics. |
| 2026-12-09 10:52:46 | [alexanderpoellmann/shipping-contracts](https://www.nuget.org/packages/alexanderpoellmann%2Fshipping-contracts) | v0.1.0 | Alexander Manfred Poellmann | Small carrier-neutral shipping contracts and value objects for PHP applications. |
| 2026-12-09 11:00:17 | [vivace-project/admin-lock-bundle](https://www.nuget.org/packages/vivace-project%2Fadmin-lock-bundle) | v1.0.0 | Vivace contributors | Locks records in the Vivace admin while someone is editing them |
| 2026-12-09 11:01:08 | [variflow/craft-builder](https://www.nuget.org/packages/variflow%2Fcraft-builder) | 1.0.0 | Bison Digital | A page builder for Craft: sections, layouts and components your editors compose… |
| 2026-12-09 11:01:08 | [variflow/craft-tokens](https://www.nuget.org/packages/variflow%2Fcraft-tokens) | 1.0.0 | Bison Digital | W3C design tokens in Craft: hashed CSS builds with rollback, and Twig functions… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
