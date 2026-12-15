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

## Latest list — 2026-12-15 18:22 UTC

New packages created between 2026-12-15 17:19 UTC and 2026-12-15 18:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-15T18-22-25-758009Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-15 17:20:46 | [koolreport/phpstan](https://www.nuget.org/packages/koolreport%2Fphpstan) | v0.1.0 | KoolPHP Inc | PHPStan rules for KoolReport: widget and process options that do not exist |
| 2026-12-15 17:21:05 | [lavrinchukandrii/novaposhta-sdk](https://www.nuget.org/packages/lavrinchukandrii%2Fnovaposhta-sdk) | v1.0.0 | Andrii Lavrinchuk | Small, typed PHP client for the Nova Poshta API: cities, warehouses, waybills a… |
| 2026-12-15 17:21:06 | [lavrinchukandrii/php-mcp-lite](https://www.nuget.org/packages/lavrinchukandrii%2Fphp-mcp-lite) | v1.0.0 | Andrii Lavrinchuk | A tiny Model Context Protocol (MCP) server in plain PHP. No framework, no depen… |
| 2026-12-15 17:22:33 | [jschaedl/bank-account-validation](https://www.nuget.org/packages/jschaedl%2Fbank-account-validation) | v1.0.0 | Jan Schaedlich | Validate German bank account numbers with the Deutsche Bundesbank check-digit m… |
| 2026-12-15 17:24:52 | [adachsoft/automation-event-publish-action](https://www.nuget.org/packages/adachsoft%2Fautomation-event-publish-action) | v0.1.0 | Arkadiusz Adach | Publishes automation events through the AdachSoft event trigger contracts. |
| 2026-12-15 17:30:25 | [ahinest/laravel-spanish](https://www.nuget.org/packages/ahinest%2Flaravel-spanish) | v1.0.0 |  | Traducciones reutilizables en español para Laravel. |
| 2026-12-15 17:34:54 | [milpa/roadrunner](https://www.nuget.org/packages/milpa%2Froadrunner) | v0.1.0 | Rodrigo Vicente - TeamX Agency | Opt-in RoadRunner PSR-7 and PSR-15 persistent worker loop over milpa/request-sc… |
| 2026-12-15 17:35:02 | [milpa/forms](https://www.nuget.org/packages/milpa%2Fforms) | v0.1.0 | Rodrigo Vicente - TeamX Agency | Opt-in web form binding, XSS-escaped HTML rendering, CSRF protection, and local… |
| 2026-12-15 17:38:52 | [lavrinchukandrii/php-tg-starter](https://www.nuget.org/packages/lavrinchukandrii%2Fphp-tg-starter) | v1.0.0 | Andrii Lavrinchuk | Starter template for a Telegram bot in plain PHP: webhook, command router, long… |
| 2026-12-15 17:41:51 | [majid-shafik/filament-password-policy](https://www.nuget.org/packages/majid-shafik%2Ffilament-password-policy) | v1.0.1 | Majid Shafik | A unified, lightweight, and extensible Password Policy management plugin for Fi… |
| 2026-12-15 17:58:25 | [ziplogger/ziplogger](https://www.nuget.org/packages/ziplogger%2Fziplogger) | v0.5.0 | ZipLogger | ZipLogger PHP SDK: core client, Monolog handler and PSR-3 logger. Batching, ret… |
| 2026-12-15 18:19:11 | [kanopi/composer-extract](https://www.nuget.org/packages/kanopi%2Fcomposer-extract) | 1.0.0 | Kanopi Studios | Composer plugin that copies selected files or folders out of installed packages… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
