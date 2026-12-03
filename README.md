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

## Latest list — 2026-12-03 07:21 UTC

New packages created between 2026-12-03 06:20 UTC and 2026-12-03 07:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-03T07-21-52-346597Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-03 06:21:05 | [relay-php/relay](https://www.nuget.org/packages/relay-php%2Frelay) | v1.10.1 |  | Framework-agnostic LLM framework for PHP — one AI facade for DeepSeek/Qwen/Clau… |
| 2026-12-03 06:45:52 | [diarsa/logview](https://www.nuget.org/packages/diarsa%2Flogview) | v1.0.0 | Bayu Diarsa | Fast, memory-safe, zero-build log viewer for Laravel. Reads multi-GB log files… |
| 2026-12-03 07:01:48 | [eugeneerg/telegram-bot-api-client](https://www.nuget.org/packages/eugeneerg%2Ftelegram-bot-api-client) | 0.1.0 |  | Fully typed Telegram Bot API client generated from the official API specificati… |
| 2026-12-03 07:03:59 | [ezitisitis/laravel-plausible-exclude](https://www.nuget.org/packages/ezitisitis%2Flaravel-plausible-exclude) | 2.0.0 | Marks Bogdanovs; Swiftmade OÜ | Adds a page to your Laravel app that excludes your browser from Plausible Analy… |
| 2026-12-03 07:04:29 | [eugene-erg/google-cloud-icu-i18n-translator](https://www.nuget.org/packages/eugene-erg%2Fgoogle-cloud-icu-i18n-translator) | 1.0.0 |  | Google Cloud Translation (Basic with an API key, Advanced with a service accoun… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
