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

## Latest list — 2026-12-10 04:18 UTC

New packages created between 2026-12-10 03:20 UTC and 2026-12-10 04:18 UTC.

[Full CSV](data/new-packagist-packages-2026-12-10T04-18-57-833558Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-10 03:30:28 | [sirmekus/iwu](https://www.nuget.org/packages/sirmekus%2Fiwu) | 1.0.0 | SirMekus (Emmy Boy) | Iwu (Igbo for "law") adds an admin page to your Laravel application for running… |
| 2026-12-10 03:30:44 | [dragivko/bandit-oauth](https://www.nuget.org/packages/dragivko%2Fbandit-oauth) | v0.1.0 |  | Pure OAuth 2.1 rules shared by the Revenue Bandit and Campaign Bandit WordPress… |
| 2026-12-10 04:01:34 | [balancedesk/laravel-balances](https://www.nuget.org/packages/balancedesk%2Flaravel-balances) | v1.0.0 |  | Audited points, store credit and wallet operations for Laravel, built on bavix/… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
