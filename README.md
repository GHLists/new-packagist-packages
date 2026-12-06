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

## Latest list — 2026-12-06 09:19 UTC

New packages created between 2026-12-06 08:21 UTC and 2026-12-06 09:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-06T09-19-52-21223Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-06 08:37:33 | [drago-ex/drago-ui](https://www.nuget.org/packages/drago-ex%2Fdrago-ui) | v1.0.0 | Zdeněk Papučík | Ready-made Latte widgets and components based on Bootstrap. |
| 2026-12-06 08:41:46 | [xsigns/webmodule-domain](https://www.nuget.org/packages/xsigns%2Fwebmodule-domain) | v4.0.4 |  | Domain layer Xsigns Webmodule |
| 2026-12-06 08:41:47 | [xsigns/webmodule-application](https://www.nuget.org/packages/xsigns%2Fwebmodule-application) | v4.0.4 |  | Application layer Xsigns Webmodule |
| 2026-12-06 08:41:47 | [xsigns/webmodule-infrastructure](https://www.nuget.org/packages/xsigns%2Fwebmodule-infrastructure) | v4.0.4 |  | Infrastructure layer Xsigns Webmodule |
| 2026-12-06 08:42:51 | [xsigns/webmodule-core](https://www.nuget.org/packages/xsigns%2Fwebmodule-core) | v4.0.4 |  | Xsigns Webmodule Core |
| 2026-12-06 08:45:40 | [mailcatchr/mailcatchr](https://www.nuget.org/packages/mailcatchr%2Fmailcatchr) | v1.0.0 |  | Client for the mailcatchr API: catchall test inboxes for automated email testin… |
| 2026-12-06 08:50:52 | [watchkeeperhq/craft-watchkeeper](https://www.nuget.org/packages/watchkeeperhq%2Fcraft-watchkeeper) | v1.0.0 | Watchkeeper | Read-only Craft CMS plugin that reports update, licence and health status to Wa… |
| 2026-12-06 09:02:32 | [rumenx/php-assign](https://www.nuget.org/packages/rumenx%2Fphp-assign) | v0.1.0 | Rumen Damyanov | Hungarian, Jonker-Volgenant, auction, and greedy solvers for the assignment pro… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
