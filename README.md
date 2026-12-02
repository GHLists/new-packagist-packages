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

## Latest list — 2026-12-02 15:20 UTC

New packages created between 2026-12-02 14:23 UTC and 2026-12-02 15:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-02T15-20-28-447874Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-02 14:26:09 | [mendesalexandre/tiff-kit-laravel](https://www.nuget.org/packages/mendesalexandre%2Ftiff-kit-laravel) | v0.1.0 |  | Laravel wrapper for the tiffkit CLI: convert multi-page TIFF to PNG or PDF/A wi… |
| 2026-12-02 14:32:52 | [persislabs/persis-times](https://www.nuget.org/packages/persislabs%2Fpersis-times) | v0.1.0 | Abu Sabda: Dewan Hisab dan Ru… | Library hisab PERSIS TIMES untuk PHP: waktu salat, arah kiblat, kalender Hijria… |
| 2026-12-02 14:33:06 | [klsoft/yii3-doctrine-app](https://www.nuget.org/packages/klsoft%2Fyii3-doctrine-app) | 1.0.0 |  | A Yii3 web application template that uses the Doctrine ORM |
| 2026-12-02 14:34:24 | [del001/magento2-core](https://www.nuget.org/packages/del001%2Fmagento2-core) | 1.0.0 |  | Shared administration navigation and branding for Del001 Magento 2 extensions |
| 2026-12-02 14:46:19 | [apimediaru/profanity](https://www.nuget.org/packages/apimediaru%2Fprofanity) | v0.1.0 |  | Russian text profanity filter with extensible word, phrase, wildcard and regex… |
| 2026-12-02 14:54:59 | [pushinbr/pam-telegram](https://www.nuget.org/packages/pushinbr%2Fpam-telegram) | v0.1.1 |  | Telegram Bot API framework for PHP: middleware, commands, sessions, wizard scen… |
| 2026-12-02 14:58:56 | [klsoft/yii3-cms-entities](https://www.nuget.org/packages/klsoft%2Fyii3-cms-entities) | 1.0.0 |  | The package provides the entities required for creating websites managed by Yii… |
| 2026-12-02 15:06:57 | [authxi/laravel](https://www.nuget.org/packages/authxi%2Flaravel) | v0.1.0 |  | Sign in to Laravel apps through authxi (OpenID Connect): a Socialite driver, lo… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
