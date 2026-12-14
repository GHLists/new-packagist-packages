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

## Latest list — 2026-12-14 06:20 UTC

New packages created between 2026-12-14 05:21 UTC and 2026-12-14 06:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-14T06-20-47-551856Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-14 05:25:47 | [se7enxweb/exp_typography](https://www.nuget.org/packages/se7enxweb%2Fexp_typography) | 1.0.0 | 7x | Exponential Typography: language-aware curly quotes, apostrophes, primes, en/em… |
| 2026-12-14 05:33:06 | [schachbulle/contao-schachligen-bundle](https://www.nuget.org/packages/schachbulle%2Fcontao-schachligen-bundle) | 0.1.0 | Frank Hoppe | Verwaltet Schach-Mannschaftsmeisterschaften: Wettbewerbe mit beliebig verschach… |
| 2026-12-14 05:36:46 | [se7enxweb/exp_richtext_inject](https://www.nuget.org/packages/se7enxweb%2Fexp_richtext_inject) | 1.0.0 | 7x | Exponential Rich Text Inject: place blocks (newsletter sign-up, related article… |
| 2026-12-14 05:41:13 | [logtakes/logtakes-php](https://www.nuget.org/packages/logtakes%2Flogtakes-php) | v0.1.0 |  | Report standalone PHP exceptions to Logtakes. |
| 2026-12-14 05:45:12 | [diarsa/laravel-go-pdf](https://www.nuget.org/packages/diarsa%2Flaravel-go-pdf) | v0.1.0 |  | Native Go PDF engine and Laravel integration with incremental table rendering |
| 2026-12-14 05:49:53 | [alnaggar/laravel-translatable-model-data-bridge](https://www.nuget.org/packages/alnaggar%2Flaravel-translatable-model-data-bridge) | v1.0.0 | Ahmad Muhammad Rashad | Discover translatable fields in Eloquent data object casts for Laravel Translat… |
| 2026-12-14 05:58:43 | [se7enxweb/exp_announcement_banner](https://www.nuget.org/packages/se7enxweb%2Fexp_announcement_banner) | 1.0.0 | 7x | Exponential Announcement Banner: site-wide notices published as content, schedu… |
| 2026-12-14 06:08:38 | [logtakes/logtakes-laravel](https://www.nuget.org/packages/logtakes%2Flogtakes-laravel) | v0.1.0 |  | Report Laravel exceptions to Logtakes with source locations and privacy-aware c… |
| 2026-12-14 06:09:14 | [se7enxweb/exp_video_facade](https://www.nuget.org/packages/se7enxweb%2Fexp_video_facade) | 1.0.0 | 7x | Exponential Video Facade: click-to-load YouTube and Vimeo videos. A local poste… |
| 2026-12-14 06:11:46 | [adachsoft/model-pricing-tool](https://www.nuget.org/packages/adachsoft%2Fmodel-pricing-tool) | v0.1.0 | Arkadiusz Adach | AI tools for listing model prices and estimating usage costs. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
