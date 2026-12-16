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

## Latest list — 2026-12-16 19:19 UTC

New packages created between 2026-12-16 18:20 UTC and 2026-12-16 19:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-16T19-19-17-543542Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-16 18:23:03 | [gouveatech/money](https://www.nuget.org/packages/gouveatech%2Fmoney) | v0.1.0 | Angelo Gouvêa | A lightweight, precise and framework-agnostic PHP money library for immutable m… |
| 2026-12-16 18:31:20 | [gouveatech/brazil](https://www.nuget.org/packages/gouveatech%2Fbrazil) | v0.2.0 | Angelo Gouvêa | PHP library for validating, normalizing and formatting Brazilian data: CPF, num… |
| 2026-12-16 18:40:02 | [granam/mautic-polish-vocative-bundle](https://www.nuget.org/packages/granam%2Fmautic-polish-vocative-bundle) | 5.0.0 |  | Mautic 5, 6 and 7 plugin converting a first name to its Polish vocative, e.g. i… |
| 2026-12-16 18:40:18 | [kariricode/notification](https://www.nuget.org/packages/kariricode%2Fnotification) | v1.0.0 | Walmir Silva | Notifications for KaririCode: one notification to a recipient over the channels… |
| 2026-12-16 18:49:52 | [hachther/mesomb-codeigniter](https://www.nuget.org/packages/hachther%2Fmesomb-codeigniter) | 1.0.0 |  | Plugin pour intégrer la gateway de paiement Mesomb dans CodeIgniter |
| 2026-12-16 18:51:45 | [adiljant/fastphp](https://www.nuget.org/packages/adiljant%2Ffastphp) | 2.6.0 | adiljan | FastPHP 2.x - 轻量、零依赖、多入口的 PHP 框架（数据库分层 / 关联查询 / 模型特性 / Request-Response-Validat… |
| 2026-12-16 18:52:58 | [irvandindaprakoso/chuck-norris-jokes](https://www.nuget.org/packages/irvandindaprakoso%2Fchuck-norris-jokes) | 1.0.2 | Irvan Dinda Prakoso | Create random Chuck Norris Jokes |
| 2026-12-16 19:17:38 | [blitz-php/vollmacht](https://www.nuget.org/packages/blitz-php%2Fvollmacht) | 1.0.0 | Dimitri Sitchet Tomkeu | Serveur OAuth2 officiel de BlitzPHP |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
