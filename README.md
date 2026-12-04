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

## Latest list — 2026-12-04 09:21 UTC

New packages created between 2026-12-04 08:21 UTC and 2026-12-04 09:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-04T09-21-39-619669Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-04 08:37:55 | [relay-php/relay](https://www.nuget.org/packages/relay-php%2Frelay) | v1.17.0 |  | Framework-agnostic LLM framework for PHP — one AI facade for DeepSeek/Qwen/Clau… |
| 2026-12-04 08:38:25 | [ziraphp/templating](https://www.nuget.org/packages/ziraphp%2Ftemplating) | v0.1.0 | Subhash | Twig templating for ZiraPHP: template rendering, HTML responses, route URLs and… |
| 2026-12-04 08:45:44 | [nwnuyhs/flarum-history](https://www.nuget.org/packages/nwnuyhs%2Fflarum-history) | v1.0.0 | X Theme | Browsing history for Flarum 2: every discussion a member opens, newest first, o… |
| 2026-12-04 08:46:00 | [patih/patih](https://www.nuget.org/packages/patih%2Fpatih) | v1.0.0 |  | Framework-agnostic decision support (SPK/MCDM) library for PHP with traceable c… |
| 2026-12-04 08:50:58 | [ktulchu/yii2-webhook-inbox](https://www.nuget.org/packages/ktulchu%2Fyii2-webhook-inbox) | v0.1.0 |  | Transactional webhook inbox for Yii2 and MySQL |
| 2026-12-04 08:58:03 | [ruvelo/wp-security-alerts](https://www.nuget.org/packages/ruvelo%2Fwp-security-alerts) | v1.0.0 | François Bultez | Know when WordPress, a plugin or a theme on your site turns dangerous: daily ch… |
| 2026-12-04 09:16:53 | [small/swoole-workflow](https://www.nuget.org/packages/small%2Fswoole-workflow) | 0.0.1 | Sébastien Kus | BPMN 2.0 workflows with Small ORM and Swoole execution |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
