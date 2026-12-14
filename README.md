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

## Latest list — 2026-12-14 12:20 UTC

New packages created between 2026-12-14 11:23 UTC and 2026-12-14 12:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-14T12-20-57-661404Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-14 11:24:23 | [adachsoft/mailbox-tool](https://www.nuget.org/packages/adachsoft%2Fmailbox-tool) | v0.1.0 | Arkadiusz Adach | A PHP library for exposing mailbox operations through AI tool calls. |
| 2026-12-14 11:35:04 | [silarhi/time-bundle](https://www.nuget.org/packages/silarhi%2Ftime-bundle) | v0.1.0 | Guillaume Sainthillier | Time zones for Symfony apps: UTC for storage and machines, one app zone for the… |
| 2026-12-14 11:59:45 | [violet88/silverstripe-elastica](https://www.nuget.org/packages/violet88%2Fsilverstripe-elastica) | v6.0.0 |  | Module for Silverstripe to use Elastic Search |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
