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

## Latest list — 2026-12-14 14:21 UTC

New packages created between 2026-12-14 13:18 UTC and 2026-12-14 14:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-14T14-21-52-597185Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-14 13:19:30 | [xqkeji/xq-res-rows](https://www.nuget.org/packages/xqkeji%2Fxq-res-rows) | v1.0.1 | xqkeji.cn | 多行选择控件xq-rows的前端js、css资源包：一条隐藏域装下整张表，页面上是只读小表格加弹窗编辑，UI基于Bootstrap5，不依赖Jquery库文件… |
| 2026-12-14 13:22:29 | [moveissimonetti/sped-da](https://www.nuget.org/packages/moveissimonetti%2Fsped-da) | v1.2.0 | Roberto L. Machado; Comunidad… | sped-da contêm as classes para criação dos documentos auxiliares referidos no p… |
| 2026-12-14 13:46:09 | [sendmq/laravel](https://www.nuget.org/packages/sendmq%2Flaravel) | v0.1.0 |  | SendMQ HTTP jobs, webhooks and schedules for Laravel |
| 2026-12-14 13:47:20 | [dream1/efaktura-connector](https://www.nuget.org/packages/dream1%2Fefaktura-connector) | v0.2.2 | DreaM1 | Framework-independent Peppol and SAPI e-invoice connector with an optional Lara… |
| 2026-12-14 13:58:26 | [dmk/mklowlevel](https://www.nuget.org/packages/dmk%2Fmklowlevel) | v14.0.1 | Michael Wagner \| DMK E-BUSINE… | MK Lowlevel - Database maintenance commands for TYPO3 CMS |
| 2026-12-14 14:07:45 | [deviantlab/telegram-error-alert-bundle](https://www.nuget.org/packages/deviantlab%2Ftelegram-error-alert-bundle) | v0.1.1 |  | Symfony bundle that sends critical Monolog errors to Telegram with optional asy… |
| 2026-12-14 14:14:08 | [kernaris/netopia](https://www.nuget.org/packages/kernaris%2Fnetopia) | v0.0.1 | Kernaris | Hosted NETOPIA Payments API v2 integration for PHP. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
