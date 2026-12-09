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

## Latest list — 2026-12-09 02:19 UTC

New packages created between 2026-12-09 01:21 UTC and 2026-12-09 02:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-09T02-19-10-226003Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-09 01:23:30 | [componenta/mail-phpmailer](https://www.nuget.org/packages/componenta%2Fmail-phpmailer) | v1.0.0 |  | PHPMailer SMTP submission adapter for Componenta Mail. |
| 2026-12-09 01:25:41 | [componenta/scheduler](https://www.nuget.org/packages/componenta%2Fscheduler) | v1.0.0 |  | Independent scheduling, missed-run policies and atomic occurrence staging for P… |
| 2026-12-09 01:33:11 | [qisen/path-filter](https://www.nuget.org/packages/qisen%2Fpath-filter) | 0.0.1 | 琦森 | 按路径模式对嵌套数组做脱敏删除、整体替换与命中查询，规则编译成树后复用，耗时不随规则条数增长。 |
| 2026-12-09 01:43:20 | [shoplygg/shoply-php](https://www.nuget.org/packages/shoplygg%2Fshoply-php) | v0.12.12 |  | Shoply's API from your own server: every route as a method, safe retries, pages… |
| 2026-12-09 01:44:15 | [smindel/rag](https://www.nuget.org/packages/smindel%2Frag) | 1.0.0 | Andreas Piening | Generic modular Retrieval-Augmented Generation (AI) client for PHP |
| 2026-12-09 02:11:34 | [agencelex/entra-identity](https://www.nuget.org/packages/agencelex%2Fentra-identity) | v2.0.0 | Agence Lex | Lex Identity & Access for Microsoft Entra ID - Beyond SSO. Microsoft Entra ID (… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
