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

## Latest list — 2026-12-14 18:19 UTC

New packages created between 2026-12-14 17:20 UTC and 2026-12-14 18:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-14T18-19-34-831315Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-14 17:32:00 | [klsoft/yii3-doctrine-app](https://www.nuget.org/packages/klsoft%2Fyii3-doctrine-app) | 1.0.0 |  | A Yii3 web application template that uses the Doctrine ORM |
| 2026-12-14 18:08:47 | [ceresaconsultoria/sdk-php-melhorenvio](https://www.nuget.org/packages/ceresaconsultoria%2Fsdk-php-melhorenvio) | v1.0.0 | Vinícius Tessmann; Weslley | SDK PHP das Apis da Melhor Envio |
| 2026-12-14 18:09:14 | [yagnang-vyas/laravel-query-budget](https://www.nuget.org/packages/yagnang-vyas%2Flaravel-query-budget) | v0.1.0 | Yagnang Vyas | Query budgets for Laravel: assert query counts, duplicates and N+1 patterns in… |
| 2026-12-14 18:15:12 | [shish/phpstan-psr16-cache-key](https://www.nuget.org/packages/shish%2Fphpstan-psr16-cache-key) | v0.0.0 | Shish | PHPStan rules which check that PSR-16 cache keys are valid |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
