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

## Latest list — 2026-12-12 15:21 UTC

New packages created between 2026-12-12 14:18 UTC and 2026-12-12 15:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-12T15-21-00-623731Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-12 14:37:57 | [firstlightui/widgets](https://www.nuget.org/packages/firstlightui%2Fwidgets) | v1.0.0-beta1 |  | Home Screen and Lock Screen widgets on iOS and home-screen widgets on Android f… |
| 2026-12-12 14:47:37 | [adachsoft/mailbox-hosting-contracts](https://www.nuget.org/packages/adachsoft%2Fmailbox-hosting-contracts) | v0.1.0 | Arkadiusz Adach | Provider-independent contracts and value types for hosted mailbox account manag… |
| 2026-12-12 14:59:55 | [uams-web/aether-schema](https://www.nuget.org/packages/uams-web%2Faether-schema) | v0.1.0 | UAMS Web Services; Josh Daugh… | The shared schema-template engine and its resolvers for UAMS Statamic sites. |
| 2026-12-12 15:07:00 | [adachsoft/mailbox-hosting-contract-tests](https://www.nuget.org/packages/adachsoft%2Fmailbox-hosting-contract-tests) | v0.1.2 | Arkadiusz Adach | Reusable PHPUnit contract tests for mailbox hosting adapters. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
