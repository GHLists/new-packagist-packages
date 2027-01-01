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

## Latest list — 2027-01-01 00:19 UTC

New packages created between 2026-12-31 23:19 UTC and 2027-01-01 00:19 UTC.

[Full CSV](data/new-packagist-packages-2027-01-01T00-19-16-712032Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-31 23:34:05 | [caotcha/caotcha](https://www.nuget.org/packages/caotcha%2Fcaotcha) | v1.1.0 |  | Caotcha bot protection for PHP: draw the widget, check tokens and verify webhoo… |
| 2026-12-31 23:34:05 | [caotcha/laravel](https://www.nuget.org/packages/caotcha%2Flaravel) | v1.1.0 |  | Caotcha bot protection for Laravel: a Blade component, a validation rule and we… |
| 2026-12-31 23:42:39 | [thefrosty/wp-stop-comment-spam](https://www.nuget.org/packages/thefrosty%2Fwp-stop-comment-spam) | 1.0.0 | Austin Passy | Stops comment spam without a CAPTCHA or an outside service: a signed token that… |
| 2026-12-31 23:43:00 | [xpaye/xpaye-php](https://www.nuget.org/packages/xpaye%2Fxpaye-php) | v1.0.0 |  | Bibliothèque officielle PHP pour l'API Xpaye (paiements Mobile Money, cartes, t… |
| 2026-12-31 23:50:25 | [semitexa/essential](https://www.nuget.org/packages/semitexa%2Fessential) | 2026.12.31.2212 |  | Semitexa Essential - the light project skeleton for small sites: PHP, SQLite an… |
| 2027-01-01 00:08:19 | [diepxuan/laravel-catalog](https://www.nuget.org/packages/diepxuan%2Flaravel-catalog) | 5.5.7 | Tran Ngoc Duc | Catalog package for DXPanel |
| 2027-01-01 00:14:51 | [adachsoft/workflow-inline](https://www.nuget.org/packages/adachsoft%2Fworkflow-inline) | v0.1.0 | AdachSoft | In-memory workflows over tools already authorized for the current agent and pro… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
